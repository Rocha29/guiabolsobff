# 13 — Debug

## 🎯 O que é

Debugar é **formular e testar hipóteses** sobre onde o comportamento diverge do esperado. A ferramenta (breakpoint) é o meio; o método é o que separa 4 horas perdidas de 15 minutos certeiros.

## 🧭 O método (antes de abrir o IntelliJ)

1. **Reproduza.** Bug que não reproduz não se debuga. Monte a chamada no Insomnia com os mesmos dados.
2. **Leia o erro de verdade.** Status + mensagem + stack trace. 50% dos bugs se resolvem lendo com atenção a primeira linha "sua" do stack trace.
3. **Delimite a camada.** Use a tabela do [cap. 02](02-Fluxo-da-Requisicao.md): 400 antes do seu código? FeignException depois dele?
4. **Divida ao meio (bisect).** Chame direto o MS no Insomnia: o erro está nele ou no BFF? Isolou a metade → repita dentro dela.
5. **Só então**, breakpoint no lugar certo.

## 🔴 Onde colocar breakpoints (BFF)

```mermaid
flowchart TD
    B1[🔴 1ª linha do Controller<br/>“a requisição chegou? com quais dados?”] --> B2[🔴 1ª linha do Service<br/>“passou da validação?”]
    B2 --> B3[🔴 linha APÓS cada chamada de client<br/>“o que o MS devolveu DE VERDADE?”]
    B3 --> B4[🔴 dentro do Mapper<br/>“a transformação está certa?”]
    B4 --> B5[🔴 no ExceptionHandler<br/>“que exceção real chegou aqui?”]
```

O breakpoint mais valioso do BFF é o **nº 3**: inspecionar o ClientDTO recém-retornado responde na hora se o problema veio de fora (campo null? valor errado?) ou nasce dali pra frente.

## ⌨️ IntelliJ — o essencial que você vai usar todo dia

| Ação | Atalho (Win/Linux) | Quando usar |
|---|---|---|
| Rodar em debug | `Shift+F9` | Sempre que investigar |
| **Step Over** — próxima linha | `F8` | Andar pelo método atual |
| **Step Into** — entrar no método | `F7` | "O que acontece DENTRO dessa chamada?" (ex: entrar no mapper) |
| **Step Out** — sair do método | `Shift+F8` | Entrou fundo demais |
| **Resume** — até o próximo breakpoint | `F9` | Pular trechos que não interessam |
| **Evaluate Expression** | `Alt+F8` | Executar código no contexto pausado: `dto.saldo()`, `lista.size()`, até chamadas |
| Breakpoint condicional | clique direito no breakpoint | Só parar quando `customerId.equals("c-123")` — essencial em loop/tráfego |

**Ferramentas de ouro:**

- **Call Stack (painel Debugger):** mostra **quem chamou quem** até chegar aqui. Clique em cada frame para ver as variáveis daquele nível. É a resposta literal para "como esse valor chegou aqui?".
- **Watches:** fixe expressões (`response.getStatus()`) para acompanhar a cada passo.
- **Find Usages (`Alt+F7`):** fora do debug — "quem chama esse método?" / "de onde vem esse campo?".
- **`Ctrl+Alt+H` (Call Hierarchy):** árvore completa de quem chama o método. Perfeito para entender código desconhecido (ou gerado por IA).

## 🔍 Receitas prontas

### "Como descobrir onde o erro aconteceu?"
Stack trace, de cima para baixo, procure a primeira linha com o pacote da empresa (`com.suaempresa...`). Essa é a SUA linha. O que está acima é consequência; abaixo, o caminho até lá.

### "Como descobrir quem chamou quem?"
Pausado no breakpoint → painel **Call Stack**. Sem debug: `Ctrl+Alt+H` no método.

### "Como acompanhar uma requisição do início ao fim?"
Breakpoints 1→5 acima + `F8`/`F7`. Em produção (sem debug!): correlation-id nos logs — [cap. 14](14-Logs.md).

### "Como descobrir de onde veio um campo?"
1. No Response, ache quem seta o campo (Mapper) — `Ctrl+B` (ir para declaração) e `Alt+F7`.
2. No Mapper, veja de qual ClientDTO ele vem.
3. No ClientDTO, veja qual client o retorna → qual MS → (se precisar) a Entity/coluna no repositório do MS.
   Cadeia completa: **coluna do banco → Entity → DTO do MS → ClientDTO → Mapper → Response → tela**.

### "O campo chega null e não sei por quê"
1. Breakpoint após a chamada do client. Null já aí?
2. **Sim** → chame o MS no Insomnia. O JSON tem o campo? Tem → **nome divergente no seu ClientDTO** (bug silencioso nº 1). Não tem → problema no MS/banco.
3. **Não** (chegou preenchido) → o null nasce no seu Mapper/Service. `F7` neles.

### Debug remoto / em container
A JVM aceita debug remoto com a flag `-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=*:5005`. No IntelliJ: Run → Edit Configurations → **Remote JVM Debug** → host/porta. Útil para debugar o BFF rodando em Docker local. (Em produção, jamais — lá é log e métrica.)

## 👨‍💻 Como cada nível pensa

**Júnior:** breakpoint na primeira linha e `F8` até algo explodir. Funciona, mas é lento.

**Pleno:** formula hipótese primeiro ("aposto que o MS devolve null nesse campo"), põe UM breakpoint no lugar que confirma ou refuta, usa breakpoint condicional e Evaluate Expression.

**Sênior:** metade dos "debugs" nem abre a IDE — resolve com leitura de log + correlation-id + Insomnia. Sabe que em produção não há breakpoint, então garante ANTES que os logs contam a história completa. Depois do fix, pergunta: "que teste faltou para esse bug existir?" — e escreve o teste.

## 🤖 Debug de código gerado por IA

Código de IA falha de formas específicas — procure primeiro:

- **Contrato inventado:** nomes de campos/paths plausíveis mas errados → breakpoint pós-client e compare com o JSON real.
- **Mundo perfeito:** sem tratamento de null/vazio → teste os casos de borda que a IA "esqueceu".
- **Cópia de padrão alheio:** header/config de outro projeto → compare com um fluxo existente que funciona.
- Use `Ctrl+Alt+H` para verificar se o código gerado está realmente conectado ao fluxo (IA às vezes gera método que ninguém chama).

## ✅ Checklist de debug

- [ ] Reproduzi o erro de forma determinística
- [ ] Li o stack trace até a primeira linha do nosso pacote
- [ ] Isolei a camada (BFF vs MS) via Insomnia
- [ ] Hipótese formulada ANTES do breakpoint
- [ ] Causa raiz identificada (não só contornada)
- [ ] Teste escrito para o bug nunca voltar
