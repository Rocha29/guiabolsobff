# 03 — Controller

## 🎯 O que é

O Controller é a **porta de entrada HTTP** do BFF. Ele:

1. Declara a rota (`GET /v1/contas/saldo`)
2. Recebe e valida a entrada (headers, path, query, body)
3. Delega para o Service
4. Devolve a resposta com o status certo

**O que o Controller NÃO faz:** regra de negócio, chamada a Feign, mapeamento de dados, try/catch gigante. Controller magro, sempre.

## 🗺️ Onde ele vive no fluxo

```mermaid
flowchart LR
    GW[Gateway] --> CT[🎯 Controller<br/>rota + validação] --> SV[Service] --> FC[FeignClient] --> MS[Microsserviço]
```

## 💻 Exemplo real: buscar extrato

**História:** *"Como cliente, quero ver meu extrato dos últimos N dias para acompanhar meus gastos."*

```java
@RestController                                     // (1)
@RequestMapping("/v1/contas")                       // (2)
@RequiredArgsConstructor                            // (3)
public class ExtratoController {

    private final ExtratoService extratoService;    // (4)

    @GetMapping("/extrato")                         // (5)
    public ResponseEntity<ExtratoResponse> buscarExtrato(
            @RequestHeader("x-customer-id") String customerId,      // (6)
            @RequestParam(defaultValue = "30") @Max(90) int dias    // (7)
    ) {
        ExtratoResponse response = extratoService.buscarExtrato(customerId, dias); // (8)
        return ResponseEntity.ok(response);          // (9)
    }
}
```

**Linha por linha:**

1. `@RestController` = `@Controller` + `@ResponseBody`. Diz ao Spring: "esta classe recebe HTTP e o retorno dos métodos vira JSON no body".
2. `@RequestMapping("/v1/contas")` — prefixo de todas as rotas da classe. O `v1` é versionamento: quando o contrato mudar de forma incompatível, nasce o `/v2` sem quebrar apps antigos na loja.
3. `@RequiredArgsConstructor` (Lombok) — gera um construtor com todos os campos `final`. É assim que fazemos **injeção de dependência por construtor** (a forma recomendada — facilita teste e evita dependência nula).
4. O Service é `final` e injetado. O Controller **não sabe** como o extrato é buscado, só sabe quem sabe.
5. `@GetMapping("/extrato")` — rota final: `GET /v1/contas/extrato`. GET porque é leitura (idempotente, cacheável).
6. `@RequestHeader` — pega o header injetado pelo Gateway. Se o header não vier, o Spring devolve **400** automaticamente.
7. `@RequestParam` com `defaultValue` e `@Max(90)` — validação declarativa. Se vier `dias=120`, o Spring devolve 400 **antes** de tocar no seu código. (Precisa de `@Validated` na classe para validar params.)
8. Uma linha: delega. Se você sente vontade de escrever `if` aqui, a vontade está no lugar errado — leve para o Service (orquestração) ou para o MS (regra de negócio).
9. `ResponseEntity.ok(...)` = status 200 + body. Para criação seria `ResponseEntity.status(HttpStatus.CREATED)` (201).

### E o POST? Exemplo: efetuar PIX

```java
@PostMapping("/pix")
public ResponseEntity<PixResponse> efetuarPix(
        @RequestHeader("x-customer-id") String customerId,
        @RequestHeader("x-idempotency-key") String idempotencyKey,  // (A)
        @Valid @RequestBody PixRequest request                       // (B)
) {
    PixResponse response = pixService.efetuar(customerId, idempotencyKey, request);
    return ResponseEntity.status(HttpStatus.CREATED).body(response); // (C)
}
```

- **(A)** Operação financeira exige **idempotência**: se o app reenviar (rede móvel caiu na volta), o mesmo key impede PIX duplicado. Quem garante é o MS, mas o BFF **propaga** o header.
- **(B)** `@Valid` dispara as validações do `PixRequest` (`@NotNull`, `@Positive`...). Falhou → 400 automático com detalhes.
- **(C)** 201 Created para recursos criados.

```java
public record PixRequest(
    @NotBlank String chaveDestino,
    @NotNull @Positive BigDecimal valor,   // dinheiro é SEMPRE BigDecimal, nunca double!
    @Size(max = 140) String mensagem
) {}
```

## 🔍 Como identificar problemas

- **400 sem chegar no breakpoint do Controller** → validação do Spring barrou antes (olhe o body do erro: qual campo?).
- **404** → rota errada. Confira: prefixo da classe + método + o path que o Gateway roteia. Erro clássico: gateway manda `/bff/v1/...` e o Controller espera `/v1/...` (ou vice-versa).
- **405 Method Not Allowed** → rota existe mas com outro verbo (fez POST numa rota GET).
- **415** → faltou `Content-Type: application/json` na chamada.

## 👨‍💻 Como cada nível pensa

**Júnior:** "Criei a rota, recebi o request, chamei o service, retornei 200. Testei no Insomnia e funcionou."

**Pleno:** "Validei entrada com Bean Validation em vez de `if` manual. Escolhi o verbo e o status corretos. Documentei com OpenAPI. Garanti que erro de validação devolve mensagem útil pro app."

**Sênior:** "Esse endpoint é idempotente? Precisa de idempotency-key? O contrato está versionado — o que acontece com o app v1 na loja quando eu mudar isso? Esse endpoint agrega dados demais (payload de 500KB em rede móvel)? Rate limit é no gateway, mas o payload é responsabilidade minha."

## 🤖 Validando Controller gerado por IA

- [ ] Controller magro? (sem lógica, sem Feign, sem try/catch de negócio)
- [ ] `@Valid` no body e constraints no Request?
- [ ] Verbo HTTP correto? (GET leitura, POST criação, PUT/PATCH atualização, DELETE remoção)
- [ ] Status de retorno correto? (200/201/204)
- [ ] Rota versionada (`/v1`)?
- [ ] Headers obrigatórios do time declarados? (customer-id, correlation-id...)
- [ ] IA inventou header/param que o Gateway não envia? (compare com um controller existente do projeto!)

## ✅ Checklist antes do commit

- [ ] Rota testada no Insomnia (caminho feliz + 1 caso de erro)
- [ ] Validações disparam 400 com mensagem clara
- [ ] Nenhuma regra de negócio no Controller
- [ ] Teste do Controller escrito ([15 - Testes](15-Testes.md))
