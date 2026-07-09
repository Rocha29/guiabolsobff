# 14 — Logs

## 🎯 O que é

Em produção **não existe breakpoint**. O log é o seu debugger de produção — mas só se você escrever os logs certos **antes** do incidente acontecer.

Regra mental: *"Se esse fluxo quebrar às 3h da manhã, o log que estou escrevendo agora me permite entender o que houve sem redeployar?"*

## 📊 Níveis de log — quando usar cada um

| Nível | Quando | Exemplo |
|---|---|---|
| `ERROR` | Falha que exige ação/investigação. **Todo ERROR deveria poder gerar alerta** | MS essencial fora; exceção não mapeada; 401 interno |
| `WARN` | Anormal, mas contornado | "Extrato indisponível, degradando Home"; retry que funcionou |
| `INFO` | Marcos do fluxo de negócio | "PIX iniciado", "PIX concluído em 230ms" |
| `DEBUG` | Detalhe técnico para investigação | payloads (mascarados!), decisões internas. **Desligado em prod**, ligável por config |

⚠️ Anti-padrões: logar tudo como ERROR (alerta vira ruído e ninguém mais olha) e logar 4xx de negócio como ERROR (saldo insuficiente não é incidente).

## 💻 Como escrever um log útil

```java
// ❌ Inútil: sem contexto, sem id, concatenação
log.info("Buscando saldo");
log.error("Erro: " + e.getMessage());          // e o stack trace? e quem era?

// ✅ Útil: contexto + placeholders + exceção completa
log.info("Buscando saldo. customerId={}", customerId);
log.warn("Extrato indisponível, degradando Home. customerId={}", customerId, ex);
log.error("Falha ao efetuar PIX. customerId={} idempotencyKey={}", customerId, key, ex);
```

- **Placeholders `{}`** em vez de concatenação (performance + legibilidade).
- **A exceção vai como ÚLTIMO argumento** (sem `{}`) → o SLF4J imprime o stack trace completo. `e.getMessage()` sozinho joga fora a informação mais valiosa.
- **Sempre um identificador** (customerId, idempotencyKey) — log sem id não permite correlacionar com a reclamação do cliente.

## 🔗 Correlation-id e MDC — rastreando a requisição inteira

O **MDC** (Mapped Diagnostic Context) anexa valores a TODOS os logs da thread da requisição:

```java
// Num filtro/interceptor, no início da requisição:
MDC.put("correlationId", request.getHeader("x-correlation-id"));
MDC.put("customerId", request.getHeader("x-customer-id"));
try {
    chain.doFilter(request, response);
} finally {
    MDC.clear();   // SEMPRE limpar — threads são reusadas (pool)!
}
```

Com o pattern do Logback incluindo `%X{correlationId}`, **todo** log da requisição sai carimbado — e no agregador (Kibana/Grafana/Splunk) você busca pelo correlation-id e vê a história completa, inclusive nos logs dos MS (se o interceptor Feign propagou o header — [cap. 05](05-FeignClient.md)).

⚠️ Com `CompletableFuture`/threads paralelas, o MDC **não passa sozinho** para a outra thread — o time normalmente tem um decorator/taskExecutor que copia o contexto. Se seus logs paralelos saem sem correlation-id, é isso.

## 🚫 O que NUNCA logar

**LGPD + segurança. Isso derruba auditoria e gera incidente:**

- ❌ Senha, token (`Authorization`), chave de API, secret
- ❌ CPF completo, número de cartão, CVV, dados de conta completos
- ❌ Payloads inteiros sem máscara (`log.info("request={}", request)` — o `toString()` do request pode conter tudo acima!)

✅ Mascare: `cpf=***456789**`, `cartao=**** **** **** 1234`. Muitos times têm utilitário de máscara — use-o. E cuidado com `@ToString` do Lombok em objetos com dado sensível (exclua campos com `@ToString.Exclude`).

## 🔍 Lendo logs num incidente (roteiro)

1. Pegue o **correlation-id** (do report do app, do envelope de erro, do gateway).
2. Busque no agregador: filtre por `correlationId`.
3. Leia em ordem temporal: onde a história para ou muda de tom (INFO → ERROR)?
4. Ache o primeiro ERROR/WARN — os seguintes costumam ser consequência.
5. Sem correlation-id? Filtre por endpoint + janela de tempo + status. (E proponha melhorar o log depois!)

## 👨‍💻 Como cada nível pensa

**Júnior:** loga para si mesmo, durante o desenvolvimento ("entrou aqui", "valor=X") e esquece os logs de dev no código.

**Pleno:** loga para o colega de plantão: marcos de negócio em INFO, degradações em WARN com contexto, exceções completas em ERROR, tudo carimbado com correlation-id, nada sensível.

**Sênior:** trata log como produto: custo de armazenamento, log estruturado (JSON) para busca eficiente, padrões de log viram lib do time, e ERROR tem taxa monitorada com alerta. Revisa logs no code review com o mesmo rigor que revisa lógica.

## 🤖 Validando logs em código de IA

- [ ] `e.printStackTrace()` ou `System.out.println`? 🔴 troque por SLF4J
- [ ] Logou objeto inteiro com dado sensível? 🔴
- [ ] `log.error("Erro: " + e.getMessage())` sem a exceção como argumento? 🟡 perde o stack trace
- [ ] Log de negócio importante (PIX efetuado) simplesmente não existe? A IA não sabe o que é importante para SEU negócio — você sabe.

## ✅ Checklist antes do PR

- [ ] Fluxo principal tem INFO de início/fim com ids
- [ ] Toda degradação tem WARN; toda falha real tem ERROR com exceção completa
- [ ] Nenhum dado sensível (rode os testes e LEIA o console!)
- [ ] Correlation-id presente em todos os logs (inclusive threads paralelas)
- [ ] Logs de "debug pessoal" removidos
