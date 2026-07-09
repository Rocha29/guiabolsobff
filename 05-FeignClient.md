# 05 — FeignClient

## 🎯 O que é

O FeignClient é um **cliente HTTP declarativo**: você escreve uma **interface** Java descrevendo a API do microsserviço, e o Spring Cloud OpenFeign gera a implementação HTTP em tempo de execução.

Sem Feign (RestTemplate/WebClient manual): você monta URL, headers, serializa, trata status... Com Feign: você declara o contrato e chama como se fosse um método local.

## 🗺️ Onde ele vive

```mermaid
flowchart LR
    SV[Service] --> FC[🎯 FeignClient<br/>interface declarativa] -- HTTP --> MS[Microsserviço]
    FC -.-> ED[ErrorDecoder<br/>traduz erros]
    FC -.-> IN[RequestInterceptor<br/>propaga headers]
```

## 💻 Exemplo real: client do MS de Contas

```java
@FeignClient(
    name = "contas-client",                          // (1)
    url = "${clients.contas.url}",                   // (2)
    configuration = ContasClientConfig.class         // (3)
)
public interface ContasClient {

    @GetMapping("/contas/{customerId}/saldo")        // (4)
    SaldoClientDTO obterSaldo(@PathVariable String customerId);

    @GetMapping("/contas/{customerId}/extrato")
    List<LancamentoClientDTO> obterExtrato(
            @PathVariable String customerId,
            @RequestParam("limit") int limite);      // (5)

    @PostMapping("/contas/{customerId}/pix")
    PixClientDTO efetuarPix(
            @PathVariable String customerId,
            @RequestHeader("x-idempotency-key") String idempotencyKey,  // (6)
            @RequestBody PixClientRequest request);
}
```

**Linha por linha:**

1. `name` — identificador do client (aparece em logs e métricas). Um client **por microsserviço**.
2. `url` vinda do `application.yml` — **nunca** hardcoded, porque muda por ambiente (dev/hml/prod).
3. Configuração específica: timeouts, ErrorDecoder, interceptors (abaixo).
4. As anotações são as mesmas do Controller, mas com sentido **invertido**: no Controller elas *recebem*; no Feign elas *enviam*. O path aqui é o path **do MS**, não o do BFF.
5. `@RequestParam("limit")` — o nome entre aspas é o que vai na URL (`?limit=3`). O nome do parâmetro Java é só local. Divergência aqui = MS recebe param vazio = bug silencioso clássico.
6. Headers específicos da operação vão como parâmetro. Headers de TODAS as chamadas (correlation-id, authorization) vão no interceptor — não repita em todo método.

### application.yml

```yaml
clients:
  contas:
    url: https://ms-contas.internal.empresa.com   # sobrescrito por ambiente

feign:
  client:
    config:
      contas-client:              # bate com o "name" do @FeignClient
        connectTimeout: 2000      # 2s para ABRIR a conexão
        readTimeout: 5000         # 5s para o MS RESPONDER
        loggerLevel: basic        # method, URL, status e tempo
```

- **connectTimeout** — quanto espero para estabelecer a conexão TCP. Se estoura: o MS provavelmente está **fora do ar** ou a rede/DNS está errada.
- **readTimeout** — quanto espero pela resposta depois de conectado. Se estoura: o MS está **lento** (query pesada, GC, sobrecarga).
- Sem configurar, o padrão pode ser alto demais — e requisição pendurada segura thread do BFF. **Sempre configure timeout.**

### Propagando headers (RequestInterceptor)

```java
public class HeaderPropagationInterceptor implements RequestInterceptor {
    @Override
    public void apply(RequestTemplate template) {
        var attrs = (ServletRequestAttributes) RequestContextHolder.getRequestAttributes();
        if (attrs != null) {
            HttpServletRequest req = attrs.getRequest();
            template.header("x-correlation-id", req.getHeader("x-correlation-id"));
            template.header("Authorization", req.getHeader("Authorization"));
        }
    }
}
```

Sem isso, o rastreamento morre no BFF (o MS gera outro correlation-id) e chamadas autenticadas falham com 401. É um dos bugs mais comuns em client novo.

### Traduzindo erros (ErrorDecoder)

```java
public class ContasErrorDecoder implements ErrorDecoder {
    @Override
    public Exception decode(String methodKey, Response response) {
        return switch (response.status()) {
            case 404 -> new ContaNaoEncontradaException();
            case 422 -> new RegraDeNegocioException(extrairMensagem(response));
            case 503 -> new DependenciaIndisponivelException("contas");
            default -> new ContasClientException(response.status());
        };
    }
}
```

Sem ErrorDecoder, tudo vira `FeignException` genérica e seu handler devolve 500 pro app — mesmo quando o problema era "conta não encontrada" (que deveria ser 404). Veja [12 - Erros HTTP](12-Erros-HTTP.md).

## 🔍 Problemas comuns e como debugar

| Sintoma | Causa provável | Como confirmar |
|---|---|---|
| `FeignException$NotFound` | Path errado no client OU recurso não existe no MS | Copie a URL do log e chame no Insomnia |
| Campo `null` no DTO | Nome do campo diferente do JSON do MS | Chame o MS no Insomnia e compare o JSON com o ClientDTO |
| `Connection refused` | URL errada no yml / MS fora | `curl` na URL do ambiente |
| `Read timed out` | MS lento | Veja o tempo no log; aumente timeout só se fizer sentido |
| 401 na chamada interna | Interceptor não propagou o Authorization | Ative `loggerLevel: full` em dev e olhe os headers enviados |

**Truque de debug:** `loggerLevel: full` (SÓ em dev!) mostra request e response completos da chamada Feign. É o "Insomnia embutido".

## 👨‍💻 Como cada nível pensa

**Júnior:** "Declarei a interface igual ao endpoint do MS e funcionou."

**Pleno:** "Configurei timeouts explícitos, ErrorDecoder para traduzir 404/422, e o interceptor de headers. Antes de codar, chamei o MS no Insomnia para copiar o contrato real (não confio na doc desatualizada)."

**Sênior:** "Esse MS aguenta meu volume? Retry aqui é seguro (GET sim, POST de PIX **jamais** sem idempotência)? Preciso de circuit breaker para não derrubar o BFF quando esse MS degradar? O contrato tem teste de contrato me protegendo de mudança silenciosa?"

## 🤖 Validando FeignClient gerado por IA

- [ ] URL vem do yml (não hardcoded)? 
- [ ] O path/campos batem com o MS **real**? (A IA inventa contratos com nomes plausíveis! Valide no Insomnia ou no Swagger do MS) 🔴
- [ ] Timeout configurado?
- [ ] Headers obrigatórios propagados?
- [ ] Retry em operação de escrita? 🔴 (risco de duplicar transação)

## ✅ Checklist antes de subir

- [ ] Contrato validado contra o MS real (Insomnia/Swagger)
- [ ] Timeouts definidos no yml de todos os ambientes
- [ ] ErrorDecoder mapeando os status que o MS documenta
- [ ] Teste com WireMock/MockWebServer cobrindo sucesso + 404 + 500 + timeout
