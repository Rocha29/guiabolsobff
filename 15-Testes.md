# 15 — Testes

## 🎯 Sua vantagem injusta

Você vem de QA: já pensa em cenários, bordas e contratos antes de todo mundo. A diferença agora é que o teste deixa de ser *validação depois* e vira *ferramenta de design durante*. Dev que testa bem escreve código mais desacoplado — porque código difícil de testar é código mal desenhado.

## 🗺️ A pirâmide no BFF

```mermaid
flowchart TD
    E[🔺 E2E / Insomnia / mobile<br/>poucos, caros, lentos] --> I[🔷 Integração<br/>Controller com MockMvc + Client com WireMock]
    I --> U[🟩 Unitários<br/>Service e Mapper — muitos, rápidos, baratos]
```

| Tipo | Testa o quê | Ferramentas | Mocka o quê |
|---|---|---|---|
| Unitário | Service, Mapper | JUnit 5 + Mockito | Clients Feign |
| Integração (web) | Controller: rota, validação, status, JSON | `@WebMvcTest` + MockMvc | Service |
| Integração (client) | FeignClient: serialização, timeout, erro | WireMock | O MS (servidor fake) |
| Contrato | O MS ainda responde o que eu espero? | Pact / testes de contrato | — |

## 💻 Unitário de Service (o pão com manteiga)

```java
@ExtendWith(MockitoExtension.class)
class HomeServiceTest {

    @Mock ClientesClient clientesClient;          // (1)
    @Mock ContasClient contasClient;
    @Spy  HomeMapper mapper = new HomeMapper();   // (2)
    @InjectMocks HomeService service;             // (3)

    @Test
    void deveMontarHomeComTodosOsDados() {
        when(clientesClient.buscarCliente("c-1")).thenReturn(clienteDTO("ROBSON ROCHA"));  // (4)
        when(contasClient.obterSaldo("c-1")).thenReturn(saldoDTO("1234.56"));
        when(contasClient.obterExtrato("c-1", 3)).thenReturn(List.of(lancamento()));

        HomeResponse response = service.montarHome("c-1");                                  // (5)

        assertEquals("Robson", response.primeiroNome());                                    // (6)
        assertEquals(new BigDecimal("1234.56"), response.saldo());
        assertEquals(1, response.lancamentos().size());
    }

    @Test
    void deveDegradarHomeQuandoExtratoFalhar() {                                            // (7)
        when(clientesClient.buscarCliente("c-1")).thenReturn(clienteDTO("ROBSON"));
        when(contasClient.obterSaldo("c-1")).thenReturn(saldoDTO("100.00"));
        when(contasClient.obterExtrato("c-1", 3)).thenThrow(new DependenciaIndisponivelException("contas"));

        HomeResponse response = service.montarHome("c-1");

        assertTrue(response.lancamentos().isEmpty());   // degradou, não explodiu
    }

    @Test
    void devePropagarErroQuandoSaldoFalhar() {                                              // (8)
        when(clientesClient.buscarCliente("c-1")).thenReturn(clienteDTO("ROBSON"));
        when(contasClient.obterSaldo("c-1")).thenThrow(new DependenciaIndisponivelException("contas"));

        assertThrows(DependenciaIndisponivelException.class, () -> service.montarHome("c-1"));
    }
}
```

1. `@Mock` — client falso: sem HTTP, sem MS. Você define o comportamento.
2. `@Spy` no mapper real — quero testar o Service COM a transformação verdadeira (mockar o mapper testaria só encanamento).
3. `@InjectMocks` — constrói o Service injetando os mocks acima.
4. `when(...).thenReturn(...)` — o "dado que" do seu Gherkin de QA. Arrange.
5. Act.
6. Assert — repare: valida a **transformação** (`ROBSON ROCHA` → `Robson`), não só "não deu erro".
7. **O teste que separa dev de digitador de código:** o comportamento de degradação (decisão do [cap. 04](04-Service.md)) está garantido por teste. Se alguém "simplificar" o try/catch, este teste quebra.
8. E o inverso: dependência ESSENCIAL deve propagar. As duas decisões, ambas testadas.

## 💻 Teste de Controller (`@WebMvcTest`)

```java
@WebMvcTest(ExtratoController.class)
class ExtratoControllerTest {

    @Autowired MockMvc mockMvc;
    @MockBean ExtratoService service;

    @Test
    void deveRetornar400QuandoDiasAcimaDoLimite() throws Exception {
        mockMvc.perform(get("/v1/contas/extrato")
                .header("x-customer-id", "c-1")
                .param("dias", "120"))                    // @Max(90)
            .andExpect(status().isBadRequest());          // valida a VALIDAÇÃO
    }

    @Test
    void deveRetornarExtratoNoContratoEsperado() throws Exception {
        when(service.buscarExtrato("c-1", 30)).thenReturn(extratoResponse());

        mockMvc.perform(get("/v1/contas/extrato").header("x-customer-id", "c-1"))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.dias[0].lancamentos[0].valor").value("152.90"));  // contrato JSON!
    }
}
```

`jsonPath` valida o **JSON serializado de verdade** — pega erro de nome de campo, formatação de data e tipo que teste unitário do Service não pega.

## 💻 Teste do FeignClient (WireMock)

```java
// WireMock sobe um servidor HTTP fake que finge ser o MS:
stubFor(get(urlEqualTo("/contas/c-1/saldo"))
    .willReturn(okJson("{\"saldoDisponivel\": 1234.56, \"saldoBloqueado\": 0.0}")));

SaldoClientDTO dto = contasClient.obterSaldo("c-1");
assertEquals(new BigDecimal("1234.56"), dto.saldoDisponivel());

// E o cenário que ninguém testa até doer:
stubFor(get(urlEqualTo("/contas/c-1/saldo"))
    .willReturn(aResponse().withFixedDelay(6000)));      // > readTimeout de 5s
// → verifique que estoura a exceção esperada e que o ErrorDecoder traduz certo
```

Isso testa a **desserialização real** (nome de campo divergente aparece AQUI, não em produção) e o comportamento de timeout/erro.

## 🧠 O que priorizar (seu faro de QA aplicado)

Cobertura de 100% é métrica de vaidade. Priorize por risco:

1. **Mapper** — bordas: null, vazio, enum desconhecido (bugs silenciosos)
2. **Service** — decisões de orquestração: degradação, propagação, paralelismo
3. **Controller** — validações e contrato JSON
4. **Client** — desserialização, erro, timeout
5. **Fluxos de dinheiro** (PIX, transferência) — tudo acima em dobro + idempotência

## 👨‍💻 Como cada nível pensa

**Júnior:** testa o caminho feliz depois que o código pronto.

**Pleno:** escreve os cenários de erro e borda ANTES ou junto do código; usa o teste para desenhar (se está difícil mockar, o design está ruim); valida contrato JSON no teste de Controller.

**Sênior:** pensa em estratégia: onde testes de contrato evitam quebra silenciosa entre BFF e MS? Quais testes rodam no pipeline e bloqueiam merge? O tempo da suíte está saudável? Teste flaky é tratado como bug P1.

## 🤖 Testes e IA — dupla verificação

- IA escreve teste que **espelha o código** (inclusive o bug). Escreva você o cenário de negócio; deixe a IA escrever o boilerplate.
- Peça: *"gere os testes de borda: null, lista vazia, enum desconhecido, timeout, 404, 422"* — e confira se as asserções validam **valores**, não só `assertNotNull`.
- Teste gerado por IA que passa de primeira em código gerado por IA **não prova nada** — mude um valor esperado e veja se falha (teste que não falha nunca não testa nada).

## ✅ Checklist antes do PR

- [ ] Caminho feliz + pelo menos: 1 erro de validação, 1 falha de dependência, 1 borda de mapper
- [ ] Asserções em valores concretos (não só "não explodiu")
- [ ] Decisões de degradação/propagação cobertas
- [ ] Suíte roda verde local e no pipeline
