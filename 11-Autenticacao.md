# 11 — Autenticação

## 🎯 O que é

- **Autenticação** = provar quem você é (login → token)
- **Autorização** = o que você pode fazer (esse token pode consultar ESSA conta?)

Errar a diferença = errar o status: falha de autenticação é **401**; falha de autorização é **403**.

## 🗺️ O fluxo de login (exemplo real)

```mermaid
sequenceDiagram
    autonumber
    participant App as 📱 App
    participant GW as 🚪 Gateway
    participant AUTH as 🔐 Servidor de Autenticação
    participant BFF as 🎯 BFF
    participant MS as ⚙️ MS

    App->>AUTH: POST /login (cpf + senha + device)
    AUTH-->>App: 200 {access_token (JWT, expira em min), refresh_token}
    App->>GW: GET /bff/v1/home — Authorization: Bearer <access_token>
    GW->>GW: valida assinatura + expiração do JWT
    GW->>BFF: repassa com x-customer-id extraído do token
    BFF->>MS: chamada interna (propaga Authorization/identidade)
    Note over App,AUTH: access_token expirou? App usa refresh_token<br/>para obter um novo SEM pedir senha de novo
```

## 🧠 O que é um JWT (o token que você vê no dia a dia)

Um JWT (`eyJhbGciOi...`) tem 3 partes separadas por ponto: `header.payload.assinatura`.

- **Header:** algoritmo de assinatura (ex: RS256)
- **Payload (claims):** `sub` (id do usuário), `exp` (expiração), `iat` (emissão), scopes/perfis
- **Assinatura:** garante que ninguém alterou o payload. Quem valida usa a chave pública do servidor de auth.

Coisas que todo dev de BFF precisa saber:

1. **O payload é apenas codificado em Base64, NÃO criptografado.** Qualquer um que tiver o token lê o conteúdo (cole em jwt.io em dev — *nunca token de produção em site externo!*). Portanto: **nada sensível dentro do token**.
2. **Expiração curta é proposital** (minutos). Token vazado vale pouco tempo. O `refresh_token` (vida longa, guardado com segurança no device) renova o acesso.
3. **Quem valida token é o gateway** (e opcionalmente os MS revalidam — "zero trust"). O BFF normalmente **não** valida assinatura: ele confia no gateway e usa os headers derivados.

## 💻 O que o BFF faz na prática

1. **Recebe** requisições já autenticadas (gateway barrou os 401 óbvios)
2. **Usa** a identidade dos headers (`x-customer-id`) — nunca de input do usuário ([cap. 10](10-Headers.md))
3. **Propaga** o `Authorization` para os MS que exigem token (interceptor Feign)
4. **Traduz** falhas de auth das chamadas internas:

```java
// no ErrorDecoder / handler:
// MS respondeu 401 à chamada interna → problema de INFRA/config (token não propagado?)
//   → logue como ERRO e devolva 500 ao app (não é culpa do usuário!)
// MS respondeu 403 → o usuário autenticou mas não pode ESSA operação
//   → devolva 403 com mensagem amigável
```

Esse detalhe derruba muita gente: **401 vindo de um MS interno raramente significa "usuário não logado"** — significa que a SUA chamada interna está mal configurada.

## 🔍 Debugando problemas de autenticação

| Sintoma | Suspeito | Como confirmar |
|---|---|---|
| 401 direto pro app, request nem aparece no log do BFF | Token expirado/inválido → gateway barrou | Decodifique o JWT e olhe o `exp`; tente renovar o login |
| 401 na chamada Feign | Interceptor não propaga `Authorization` | `loggerLevel: full` em dev, confira o header enviado |
| 403 | Usuário sem permissão/scope para a operação | Olhe os scopes/claims no token vs o exigido pelo MS |
| Funciona no Insomnia, falha no app | Insomnia com token "gordo" de dev com todos os scopes | Compare os dois tokens decodificados |

## 👨‍💻 Como cada nível pensa

**Júnior:** "Peguei um token válido no Insomnia e a chamada funcionou."

**Pleno:** "Sei diferenciar 401 de 403 e sei que 401 interno é bug de config, não de usuário. Sei decodificar um JWT e conferir claims/expiração. Nunca logo token."

**Sênior:** "Qual o raio de dano de um token vazado (expiração, escopo, revogação)? Os MS confiam cegamente na rede interna ou revalidam (zero trust)? O fluxo de refresh está correto no app — ou vamos deslogar o usuário a cada 5 minutos e gerar avalanche de login no pico?"

## 🤖 Validando código de IA

- [ ] A IA logou o token ou o colocou em mensagem de erro? 🔴
- [ ] Implementou validação de senha/token "na mão" no BFF? 🔴 (auth é do servidor de autenticação/gateway — nunca reinvente cripto)
- [ ] Devolveu 401 quando o certo era 403 (ou vice-versa)?
- [ ] Colocou credencial/secret hardcoded no código ou no yml commitado? 🔴 (secrets vêm de vault/variável de ambiente)

## ✅ Checklist

- [ ] Sei explicar 401 vs 403 e o caso especial do 401 interno
- [ ] Sei decodificar um JWT e apontar `sub`, `exp` e scopes
- [ ] Nenhum secret no repositório; nenhum token em log
