# 10 — Headers

## 🎯 O que é

Headers são os **metadados** da requisição HTTP: quem está chamando, com que credencial, de qual canal, com qual identificador de rastreio. No BFF, headers são um assunto central porque o BFF fica **no meio** — ele recebe headers do gateway e precisa **propagar** os certos para os microsserviços.

## 🗺️ O fluxo dos headers

```mermaid
flowchart LR
    APP[📱 App<br/>Authorization<br/>x-app-version<br/>x-device-id] --> GW[🚪 Gateway<br/>valida token<br/>injeta x-customer-id<br/>injeta/propaga x-correlation-id]
    GW --> BFF[🎯 BFF<br/>usa e PROPAGA]
    BFF --> MS[⚙️ MS<br/>confia nos headers internos]
```

## 📋 Os headers do dia a dia

| Header | Quem cria | Para que serve | Se faltar... |
|---|---|---|---|
| `Authorization: Bearer <jwt>` | App (após login) | Autenticação | 401 no gateway |
| `x-customer-id` | Gateway (extraído do token) | Identifica o cliente sem re-parsear o token em cada serviço | BFF não sabe de quem é a requisição |
| `x-correlation-id` | Gateway (ou app) | **Rastrear a requisição em todos os serviços** | Debug em produção vira caça ao tesouro |
| `x-idempotency-key` | App | Evitar duplicidade em POST financeiro (PIX, transferência) | Retry pode duplicar transação 💸 |
| `x-app-version` / `x-channel` | App | Feature toggle por versão/canal, analytics | Decisões por versão impossíveis |
| `Content-Type: application/json` | Quem envia body | Diz o formato do body | 415 |
| `Accept-Language` | App | Internacionalização de mensagens | Mensagens no idioma default |

⚠️ **Segurança fundamental:** `x-customer-id` é injetado pelo **gateway a partir do token validado**. O BFF **nunca** deve aceitar um `customer-id` vindo do body ou de query param para identificar o dono da requisição — senão qualquer cliente consulta o saldo de outro trocando o parâmetro (**IDOR**, uma das vulnerabilidades mais comuns e graves em APIs). Seu olho de QA: teste sempre "e se eu passar o id de OUTRO cliente?"

## 💻 Recebendo e propagando

**Recebendo no Controller:**

```java
@GetMapping("/saldo")
public ResponseEntity<SaldoResponse> saldo(
        @RequestHeader("x-customer-id") String customerId) {   // obrigatório: falta = 400
    ...
}
```

**Propagando para o MS (RequestInterceptor do Feign)** — código completo no [capítulo 05](05-FeignClient.md). A regra:

- **Propague:** `x-correlation-id`, `Authorization` (se os MS validam token), `x-customer-id`, `Accept-Language`.
- **Não propague cegamente tudo:** headers de infraestrutura do hop anterior (`Host`, `Content-Length`) são recalculados por chamada; repassá-los causa erros estranhos.

## 🔍 Como debugar problemas de header

1. **No Insomnia:** reproduza a chamada com os headers exatos. Remova um por vez para descobrir qual é o obrigatório que está faltando/errado.
2. **400 "Missing request header":** o nome no `@RequestHeader` bate com o que o gateway envia? (case-insensitive no HTTP, mas o *nome* precisa ser o mesmo).
3. **401 só na chamada interna:** interceptor não está propagando `Authorization` → ative `loggerLevel: full` em dev e olhe o que o Feign realmente enviou.
4. **Rastreio quebrado (correlation-id diferente no MS):** o interceptor não propagou e o MS gerou um novo.

## 👨‍💻 Como cada nível pensa

**Júnior:** "Adicionei o header que o erro pedia e funcionou."

**Pleno:** "Sei quais headers o gateway injeta, quais o app manda e quais eu preciso propagar. O interceptor cuida da propagação em um lugar só. Identidade do cliente só via header do gateway, nunca via body."

**Sênior:** "Headers são contrato e superfície de segurança. O que acontece se alguém chamar o BFF por dentro da rede pulando o gateway — eu confio em headers forjáveis? Correlation-id está em 100% dos logs? Idempotency-key tem TTL definido no MS?"

## 🤖 Validando código de IA

- [ ] A IA aceitou `customerId` por query/body para identificar o dono? 🔴 IDOR!
- [ ] Inventou nome de header diferente do padrão do time? (compare com controllers existentes)
- [ ] Esqueceu a propagação no Feign? 🔴
- [ ] Logou header sensível (`Authorization`)? 🔴 token em log é incidente de segurança

## ✅ Checklist

- [ ] Sei de cor os headers padrão do meu time e quem cria cada um
- [ ] Identidade do cliente vem SEMPRE do gateway/token
- [ ] Propagação centralizada no interceptor
- [ ] Nenhum header sensível em log
