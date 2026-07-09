# 12 — Erros HTTP

## 🎯 O mapa mental

Status HTTP é a **primeira pista do debug**. Decore a regra geral:

- **4xx** = o problema está em **quem chamou** (request errado, sem permissão, recurso não existe)
- **5xx** = o problema está em **quem foi chamado** (bug, dependência fora, timeout)

E a pergunta de BFF: *"esse status foi gerado por MIM ou eu estou REPASSANDO um erro do MS?"* — o log responde.

## 📋 Guia de cada erro (causa → como investigar → como resolver)

### 400 — Bad Request
- **Significa:** request malformado — JSON inválido, campo obrigatório faltando, tipo errado, header ausente.
- **Investigue:** o body do erro do Spring diz o campo. Compare o JSON enviado com o Request esperado.
- **Clássicos:** vírgula sobrando no JSON; `"valor": "abc"` num campo numérico; falta de `@RequestHeader` obrigatório; data em formato errado.
- **BFF:** se o **MS** te devolve 400, o bug é **seu** (seu ClientRequest está errado) → conserte o client; não repasse 400 pro app como se fosse culpa dele.

### 401 — Unauthorized
- **Significa:** não autenticado (token ausente, inválido ou expirado).
- **Investigue:** decodifique o JWT (campo `exp`). O request chegou a aparecer no log do BFF? Se não, o gateway barrou.
- **Pegadinha:** 401 numa chamada **interna** Feign = seu interceptor não propagou o token → é bug de config (500 para o app), não "usuário deslogado". [Cap. 11](11-Autenticacao.md).

### 403 — Forbidden
- **Significa:** autenticado, mas **sem permissão** para esta operação/recurso.
- **Investigue:** scopes/claims do token vs o exigido; regras de perfil no MS.
- **Não confunda:** 401 = "quem é você?"; 403 = "sei quem você é, e não pode".

### 404 — Not Found
- **Duas naturezas — descubra qual é:**
  1. **Rota não existe** (path errado, gateway mal roteado, client Feign com URL errada) → problema técnico.
  2. **Recurso não existe** ("conta c-999 não encontrada") → resposta de negócio legítima.
- **Investigue:** copie a URL exata do log e chame no Insomnia. Confira prefixos (`/bff`, `/v1`) — o erro de rota nº 1 é prefixo duplicado ou faltando.

### 409 — Conflict
- **Significa:** o estado atual do recurso conflita com a operação. Ex: duas atualizações simultâneas (lock otimista do MS falhou), criar algo que já existe, idempotency-key reusada com payload diferente.
- **Resolva:** normalmente é "reler o estado e tentar de novo" — decisão de UX junto com o mobile.

### 422 — Unprocessable Entity
- **Significa:** request **sintaticamente válido**, mas viola **regra de negócio**: saldo insuficiente, chave PIX inexistente, cliente menor de idade.
- **Diferença do 400:** 400 = formato errado; 422 = formato certo, regra violada.
- **BFF:** o MS devolve 422 com um código de negócio → você **traduz** para o envelope de erro do app com mensagem amigável. Nunca converta 422 em 500.

### 500 — Internal Server Error
- **Significa:** exceção não tratada. Bug.
- **Investigue:** stack trace no log pelo correlation-id. A PRIMEIRA linha "sua" (pacote da empresa) no stack trace é onde olhar. Foi no BFF ou o MS que devolveu 500 (aí o stack trace está no log DELE)?
- **Regra:** 500 **sempre** merece investigação. Não existe "500 esperado".

### 503 — Service Unavailable
- **Significa:** serviço fora/sobrecarregado — deploy em andamento, pod caindo, circuit breaker aberto.
- **Investigue:** health check do MS; painel de infra; aconteceu deploy agora?
- **BFF:** dependência opcional? Degrade ([cap. 04](04-Service.md)). Essencial? Devolva erro claro e monitore.

### Timeout (geralmente vira 504 ou FeignException)
- **connect timeout** = nem conectou (serviço fora, DNS/URL errada)
- **read timeout** = conectou, resposta não veio a tempo (MS lento: query pesada, sobrecarga)
- **Investigue:** o tempo no log (bateu exatamente no valor configurado? é timeout). O MS está lento pra todos ou só pra essa operação?
- ⚠️ **Timeout em escrita é traiçoeiro:** o PIX pode ter SIDO efetuado e a resposta se perdeu. Por isso idempotency-key existe. Nunca "só tente de novo" uma escrita sem idempotência.

### JSON inválido / Erro de serialização
- **Na entrada (400):** JSON do app malformado ou tipo incompatível (`HttpMessageNotReadableException`).
- **Na saída/Feign:** o MS mandou um JSON que não bate com seu ClientDTO (tipo diferente, estrutura mudou). Compare o JSON real (Insomnia) com o DTO.
- **Silencioso:** campo com nome diferente **não dá erro** — vira `null`. O pior tipo de bug. [Cap. 06](06-DTO.md).

### NullPointerException
- **Significa:** você usou algo que era null. O stack trace diz **a linha exata**.
- **No BFF, as origens clássicas:** campo null vindo do MS (nome divergente no DTO!), mapper sem null-safety, `Optional.get()` sem verificar, `equals` na ordem errada (`dto.tipo().equals("X")` → use `"X".equals(dto.tipo())`).
- **Prevenção:** programação defensiva no Mapper + testes de borda.

### FeignException
- **Significa:** a chamada ao MS falhou (qualquer status de erro ou problema de conexão).
- **Leia a mensagem:** ela traz `status`, método e (com log adequado) o body do MS — que geralmente diz exatamente o que houve.
- **Trate com ErrorDecoder** ([cap. 05](05-FeignClient.md)) para virar exceção de domínio em vez de estourar 500 genérico.

## 💻 O tratador global: @RestControllerAdvice

Um lugar único que converte exceções em respostas padronizadas:

```java
@RestControllerAdvice
@Slf4j
public class GlobalExceptionHandler {

    @ExceptionHandler(ContaNaoEncontradaException.class)
    public ResponseEntity<ErroResponse> handleNotFound(ContaNaoEncontradaException ex) {
        return ResponseEntity.status(404)
            .body(new ErroResponse("CONTA_NAO_ENCONTRADA", "Conta não localizada", correlationId()));
    }

    @ExceptionHandler(RegraDeNegocioException.class)      // veio de um 422 do MS
    public ResponseEntity<ErroResponse> handleNegocio(RegraDeNegocioException ex) {
        return ResponseEntity.unprocessableEntity()
            .body(new ErroResponse(ex.getCodigo(), ex.getMensagemAmigavel(), correlationId()));
    }

    @ExceptionHandler(Exception.class)                    // rede de segurança
    public ResponseEntity<ErroResponse> handleGeneric(Exception ex) {
        log.error("Erro não mapeado", ex);                // loga TUDO internamente...
        return ResponseEntity.internalServerError()
            .body(new ErroResponse("ERRO_INTERNO", "Tente novamente", correlationId()));
            // ...mas NUNCA expõe stack trace/detalhe interno pro app
    }
}
```

## 👨‍💻 Como cada nível pensa

**Júnior:** "Deu 500. Vou olhar o log." (Correto! É o primeiro passo mesmo.)

**Pleno:** "O status me diz a camada provável. Reproduzo isolando: direto no BFF, direto no MS. Erros de negócio (422) viram mensagens amigáveis; erros técnicos viram 500 logado com correlation-id."

**Sênior:** "Quais erros são frequentes em produção (métricas por status/endpoint)? O 422 de 'saldo insuficiente' subiu 40% — isso é bug ou comportamento? Nosso envelope de erro permite o app decidir UX sem parse de string? Alertas disparam em 5xx, não em 4xx de negócio?"

## 🤖 Validando tratamento de erro gerado por IA

- [ ] `catch (Exception e) {}` vazio ou só `e.printStackTrace()`? 🔴 engolir exceção é proibido
- [ ] Converteu erro de negócio (422) em 500? 🟡 UX ruim e alerta falso
- [ ] Expôs stack trace/mensagem interna no Response? 🔴
- [ ] Handler cobre as exceções que os SEUS clients lançam, ou só as do tutorial?

## ✅ Checklist quando aparecer um erro

- [ ] Peguei o status + correlation-id
- [ ] Identifiquei a camada (gerado pelo BFF ou repassado do MS?)
- [ ] Reproduzi isolando a camada no Insomnia
- [ ] Causa raiz encontrada (não só o sintoma)
- [ ] Se era cenário legítimo de negócio: mapeado no handler com mensagem amigável
