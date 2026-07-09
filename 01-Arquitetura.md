# 01 — Arquitetura

## 🎯 O que é

A arquitetura do sistema é o **mapa de responsabilidades**: quem faz o quê, quem fala com quem, e — tão importante quanto — quem **não** fala com quem.

```mermaid
flowchart TD
    A[📱 Front Mobile<br/><i>telas, UX, estado local</i>] --> B[🚪 Gateway / Caronte<br/><i>segurança, roteamento, rate limit</i>]
    B --> C[🎯 BFF<br/><i>orquestração e tradução para o mobile</i>]
    C --> D[⚙️ MS Clientes]
    C --> E[⚙️ MS Contas]
    C --> F[⚙️ MS Cartões]
    D --> G[(Banco)]
    E --> H[(Banco)]
    F --> I[(Banco)]
```

### Responsabilidade de cada camada

| Camada | Responsabilidade | O que NÃO faz |
|---|---|---|
| **Front Mobile** | Renderizar telas, capturar input, guardar estado de UI | Regra de negócio, montar dados complexos |
| **Gateway (Caronte)** | Autenticação de borda, roteamento, throttling, TLS | Regra de negócio, transformação de dados |
| **BFF** | Orquestrar chamadas aos MS, agregar respostas, traduzir para o formato que a TELA precisa | Acessar banco diretamente, guardar estado, regra de negócio de domínio |
| **Microsserviço** | Regra de negócio do domínio (cliente, conta, cartão...), persistência | Saber que existe um app mobile, formatar dados para tela |
| **Banco** | Persistir dados do domínio do SEU microsserviço | Ser compartilhado entre microsserviços |

## 🤔 Por que o BFF existe?

Sem BFF, o app mobile teria que:

1. Chamar 4 microsserviços para montar 1 tela (4 round-trips em rede móvel = tela lenta)
2. Conhecer o contrato de cada MS (qualquer mudança no MS quebra o app — e app na loja demora dias para atualizar!)
3. Fazer agregação e filtragem no device (bateria, dados móveis, processamento)

**Exemplo real — tela "Home" do banco:**

A tela Home mostra: nome do cliente + saldo + últimos 3 lançamentos + fatura do cartão.

```mermaid
sequenceDiagram
    participant App as 📱 App
    participant BFF as 🎯 BFF
    participant MSC as ⚙️ MS Clientes
    participant MSA as ⚙️ MS Contas
    participant MSK as ⚙️ MS Cartões

    App->>BFF: GET /v1/home (1 única chamada!)
    par chamadas em paralelo
        BFF->>MSC: GET /clientes/{id}
        BFF->>MSA: GET /contas/{id}/saldo
        BFF->>MSA: GET /contas/{id}/extrato?limit=3
        BFF->>MSK: GET /cartoes/{id}/fatura-atual
    end
    BFF->>App: HomeResponse (tudo agregado, só o que a tela usa)
```

O app faz **1 chamada**. O BFF faz 4 — mas em rede interna do datacenter (milissegundos) e, se bem feito, **em paralelo**.

## 🧠 O que acontece por trás

- O Gateway valida o token e injeta headers (ex: `x-customer-id`) antes de rotear pro BFF.
- O BFF **não tem banco próprio** (no máximo cache, tipo Redis). Se você vir um `@Entity` com JPA num BFF, desconfie — veja o [capítulo 09](09-Entity.md).
- Cada microsserviço é dono do seu banco. O MS de Contas **nunca** lê a tabela do MS de Clientes. Se precisa do dado, chama a API do outro MS.

## 🔍 Como identificar problemas de arquitetura

Sinais de que algo está no lugar errado:

- ❌ **Regra de negócio no BFF**: `if (saldo < valor) throw SaldoInsuficienteException` no Service do BFF. Isso é regra do domínio Contas → pertence ao MS.
- ❌ **BFF acessando banco de MS**: um `JdbcTemplate` apontando pro banco de Clientes dentro do BFF.
- ❌ **Formatação de tela no MS**: o MS de Contas devolvendo `"saldoFormatado": "R$ 1.234,56"`. Formatação é do BFF (ou do front).
- ❌ **Front chamando MS direto**: o app com URL de microsserviço hardcoded.

## 👨‍💻 Como cada nível pensa

**Júnior:** "Preciso do saldo. Vou ver qual endpoint do BFF devolve saldo e chamar ele."
Foca em *fazer funcionar*. Segue o fluxo existente.

**Pleno:** "Essa tela precisa de saldo + extrato. Já existe um endpoint que agrega isso? Se não, crio um novo no BFF que chama os dois MS em paralelo. A regra de 'saldo insuficiente' fica no MS, eu só repasso o erro traduzido."
Foca em *colocar cada coisa no seu lugar* e em performance.

**Sênior:** "Se eu criar esse endpoint agregado, quem mais vai usar? A tela web tem outro BFF? Esse dado pode ser cacheado? O que acontece se o MS de Cartões estiver fora — a Home inteira quebra ou degrada graciosamente (mostra a Home sem a fatura)? Qual o SLA de cada dependência?"
Foca em *resiliência, evolução e impacto sistêmico*.

## 🤖 Validando arquitetura em código gerado por IA

Quando a IA gerar código, pergunte:

1. Ela colocou regra de negócio de domínio no BFF? (vermelho 🔴)
2. Ela criou acesso a banco no BFF? (vermelho 🔴)
3. Ela fez as chamadas aos MS em série quando podiam ser paralelas? (amarelo 🟡 — funciona, mas é lento)
4. O Response dela expõe campos internos do MS que a tela não usa? (amarelo 🟡 — vaza contrato)
5. Ela tratou o cenário do MS fora do ar? (se não, pergunte: "e se o MS de Cartões retornar 503?")

## ✅ Checklist do capítulo

- [ ] Sei desenhar o fluxo Front → Gateway → BFF → MS → Banco de cabeça
- [ ] Sei dizer qual camada é dona de: regra de negócio / agregação / formatação / persistência
- [ ] Sei explicar por que o app faz 1 chamada e o BFF faz N
- [ ] Consigo identificar código "fora do lugar" num PR
