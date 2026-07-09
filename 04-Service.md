# 04 — Service

## 🎯 O que é

O Service é o **cérebro do BFF**. Mas atenção: cérebro de **orquestração**, não de negócio.

No BFF, o Service:

1. **Orquestra** — decide quais microsserviços chamar e em que ordem (ou em paralelo)
2. **Agrega** — junta respostas de vários MS em um objeto só
3. **Traduz** — converte DTOs dos MS em Responses para o app (via Mapper)
4. **Trata falhas** — decide o que fazer quando um MS falha (propagar? degradar? valor padrão?)

O que ele **não** faz: regra de negócio de domínio ("saldo suficiente?", "cliente pode ter cartão?"). Isso é do MS.

## 🗺️ Onde ele vive

```mermaid
flowchart LR
    CT[Controller] --> SV[🎯 Service<br/>orquestra + agrega + traduz] --> FC1[FeignClient Contas]
    SV --> FC2[FeignClient Clientes]
    SV --> MP[Mapper]
```

## 💻 Exemplo real: tela Home (agregação)

**História:** *"A tela Home mostra o nome do cliente, saldo e últimos 3 lançamentos."*

```java
@Service                                                    // (1)
@RequiredArgsConstructor
@Slf4j                                                      // (2)
public class HomeService {

    private final ClientesClient clientesClient;            // (3)
    private final ContasClient contasClient;
    private final HomeMapper mapper;

    public HomeResponse montarHome(String customerId) {

        var clienteFuture = CompletableFuture.supplyAsync(  // (4)
                () -> clientesClient.buscarCliente(customerId));
        var saldoFuture = CompletableFuture.supplyAsync(
                () -> contasClient.obterSaldo(customerId));
        var extratoFuture = CompletableFuture.supplyAsync(
                () -> contasClient.obterExtrato(customerId, 3));

        ClienteClientDTO cliente = clienteFuture.join();    // (5)
        SaldoClientDTO saldo = saldoFuture.join();

        List<LancamentoClientDTO> extrato;
        try {
            extrato = extratoFuture.join();
        } catch (Exception e) {                             // (6)
            log.warn("Extrato indisponível para home, degradando. customerId={}", customerId, e);
            extrato = List.of();                            // degradação graciosa
        }

        return mapper.toHomeResponse(cliente, saldo, extrato);  // (7)
    }
}
```

**Linha por linha:**

1. `@Service` — registra a classe como bean do Spring. Semanticamente: "aqui mora lógica de aplicação".
2. `@Slf4j` — Lombok gera o `log`. Service é onde mais se loga (decisões, degradações, tempos).
3. Injeta os **clients** (interfaces Feign) e o **Mapper**. O Service não sabe HTTP, não sabe URL — só sabe "quem me dá o dado".
4. `CompletableFuture.supplyAsync` — dispara as 3 chamadas **em paralelo**. Em série seriam ~300ms (100+100+100); em paralelo, ~100ms. Em BFF, paralelismo é a otimização nº 1. (Em projetos mais novos você verá `@Async`, WebClient reativo ou Virtual Threads — o conceito é o mesmo.)
5. `join()` espera o resultado. Cliente e saldo são **essenciais**: se falharem, a exceção sobe e vira erro para o app.
6. Extrato é **opcional** para a tela: se o MS de extrato estiver fora, a Home ainda funciona sem os lançamentos. Isso é **degradação graciosa** — decisão clássica de BFF. Note o `log.warn` com contexto.
7. Mapper monta o Response final. O Service **não** monta JSON na mão.

## 🧠 Decisão-chave: onde colocar cada lógica?

| Lógica | Onde mora | Por quê |
|---|---|---|
| "Saldo é suficiente para o PIX?" | MS de Contas | Regra de domínio — vale para qualquer canal |
| "A tela Home mostra extrato vazio se o MS cair" | BFF Service | Decisão de experiência da tela |
| "Formatar data como dd/MM/yyyy" | BFF Mapper (ou front) | Apresentação |
| "Cliente menor de idade não pode PIX" | MS | Regra de negócio |
| "Chamar saldo e extrato em paralelo" | BFF Service | Orquestração |
| "Se vier `null` do MS, mandar lista vazia pro app" | BFF Mapper | Contrato defensivo pro mobile |

**Teste rápido:** *"Se amanhã surgir um canal Web, essa regra precisaria ser duplicada?"* Se sim → ela pertence ao MS, não ao BFF.

## 👨‍💻 Como cada nível pensa

**Júnior:** "Chamo o client, pego o DTO, converto pro Response, retorno." Chamadas em série, sem tratamento de falha parcial.

**Pleno:** "Quais chamadas são independentes? Paralelo nelas. Quais dados são essenciais vs opcionais pra tela? Degrado os opcionais. Logo as decisões com customerId e correlation-id."

**Sênior:** "Qual o timeout de cada chamada e qual o pior caso somado? Esse endpoint aguenta o pico das 12h? Cache faz sentido (saldo não, nome do cliente sim)? Se o MS de Clientes ficar lento, minhas threads esgotam e derrubam o BFF inteiro (efeito cascata)? Preciso de circuit breaker (Resilience4j)?"

## 🔍 Como debugar

- Breakpoint **na primeira linha do método** do Service: o request chegou até aqui? Então Controller e validação estão OK.
- Breakpoint **depois de cada `join()`/chamada de client**: inspecione o DTO retornado. Campo `null` inesperado? O problema é o MS ou o contrato do seu ClientDTO (nome de campo diferente = Jackson ignora e deixa null!).
- `Step Into` (F7 no IntelliJ) no mapper para ver a tradução acontecendo.

## 🤖 Validando Service gerado por IA

- [ ] Chamadas independentes estão em paralelo? (IA adora fazer tudo em série)
- [ ] Ela inventou regra de negócio que pertence ao MS? 🔴
- [ ] Falha parcial tratada conforme a história? (a IA não sabe o que é essencial pra tela — **você** sabe)
- [ ] Tem `try/catch` engolindo exceção sem logar? 🔴 clássico de IA
- [ ] `.join()` sem timeout / sem tratamento pode travar thread? 🟡
- [ ] Logs com contexto (ids) e sem dados sensíveis?

## ✅ Checklist antes do PR

- [ ] Nenhuma regra de domínio no Service (teste do "canal Web")
- [ ] Chamadas paralelas onde possível
- [ ] Falha de cada dependência pensada: propaga ou degrada?
- [ ] Teste unitário mockando os clients ([15 - Testes](15-Testes.md))
