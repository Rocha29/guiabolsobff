# 22 — ⚡ Guia de Bolso

> Consulta ultrarrápida no meio do expediente. Cada bloco = uma situação real. Detalhes nos capítulos linkados.

---

## 📥 "Chegou uma história. O que faço primeiro?"

1. Leio história + critérios + **vejo a tela**
2. Mapeio: cada campo da tela vem de qual MS?
3. Chamo os MS no **Insomnia** e salvo os JSONs reais
4. Monto a tabela de cenários de erro
5. Desenho Response e valido com o mobile
6. Só então codifico (de fora pra dentro: Client → Response → Mapper → Service → Controller)

→ [16 - Checklist de História](16-Checklist-de-Historia.md)

---

## 🔨 "Preciso criar um endpoint"

- Verbo: GET lê, POST cria, PUT/PATCH atualiza, DELETE remove
- Rota versionada: `/v1/...`
- `@Valid` no body; constraints no Request; headers obrigatórios com `@RequestHeader`
- Controller magro: valida → delega pro Service → retorna
- Escrita financeira? **idempotency-key**

→ [03 - Controller](03-Controller.md)

---

## 🔌 "Preciso consumir uma API (MS novo)"

1. Chamo o MS no Insomnia → **JSON real em mãos**
2. Interface `@FeignClient` com `url` no yml
3. ClientDTO espelhando o JSON (nomes idênticos! senão = null silencioso)
4. **Timeouts no yml** (connect ~2s, read ~5s)
5. ErrorDecoder para 404/422/503
6. Confirmo que o interceptor propaga correlation-id + Authorization
7. Teste com WireMock: sucesso, 404, 500, timeout

→ [05 - FeignClient](05-FeignClient.md)

---

## 💥 "Recebi um erro 500"

1. Correlation-id → busco nos logs
2. Stack trace: primeira linha do **nosso pacote** = onde olhar
3. Foi o BFF ou repassei erro do MS? (o log da FeignException mostra o status/corpo do MS)
4. Reproduzo no Insomnia: direto no BFF; depois direto no MS → isolei a camada
5. NPE? Provável campo null vindo do MS → nome divergente no ClientDTO?

→ [12 - Erros HTTP](12-Erros-HTTP.md) · [13 - Debug](13-Debug.md)

---

## 🧭 "Qual status é qual?" (cola)

| Status | Leitura instantânea |
|---|---|
| 400 | request malformado (culpa de quem chamou) |
| 401 | não autenticado (token). Interno = config sua! |
| 403 | autenticado, sem permissão |
| 404 | rota errada OU recurso inexistente — descubra qual |
| 409 | conflito de estado (concorrência, duplicidade) |
| 422 | formato ok, **regra de negócio** violada |
| 500 | bug — sempre investigar |
| 503 | serviço fora/deploy/circuit breaker |
| timeout | connect = fora do ar; read = lento |

---

## 🤷 "Não sei onde colocar a regra"

Pergunte: **"se surgir um canal Web amanhã, essa regra teria que ser duplicada?"**

- Sim → **Microsserviço** (regra de domínio)
- Não, é coisa da tela/experiência → **BFF Service** (orquestração/degradação) ou **Mapper** (transformação/formato)
- É validação de formato do request → **Bean Validation no Request**

→ [04 - Service](04-Service.md)

---

## 📦 "Qual objeto devo criar?"

| Preciso de... | Crio | Contrato de quem |
|---|---|---|
| Receber dados do app | `XRequest` | meu |
| Devolver dados pro app | `XResponse` | meu (desenhado pela TELA) |
| Enviar dados pro MS | `XClientRequest` | do MS |
| Receber dados do MS | `XClientDTO` | do MS (espelho do JSON real) |
| Converter entre eles | `XMapper` | — |

Nunca reutilize ClientDTO como Response. Dinheiro = `BigDecimal`. Opcional = wrapper.

→ [06 - DTO](06-DTO.md) · [07 - Response](07-Response.md)

---

## 🔎 "Como descobrir de onde veio um campo?"

`Response` → quem seta? (**Mapper**, `Ctrl+B`/`Alt+F7`) → veio de qual **ClientDTO**? → qual **client** retorna? → qual **MS**? → (se precisar) Entity/coluna no repo do MS.

Cadeia: **coluna → Entity → DTO do MS → ClientDTO → Mapper → Response → tela**

→ [13 - Debug](13-Debug.md)

---

## 🕳️ "Campo chegando null no app"

1. Breakpoint após a chamada do client: null já veio?
2. Veio null → Insomnia no MS: o JSON tem o campo? Tem → **nome divergente no ClientDTO** (bug nº 1). Não tem → problema no MS
3. Não veio null → nasceu no seu Mapper/Service → `F7` neles

---

## 🤖 "Como revisar código feito pela IA?" (versão 60 segundos)

1. **Contrato existe?** paths/campos vs MS real
2. **Null/falha tratados?** (IA assume mundo perfeito)
3. **Regra no lugar certo?** (teste do canal web)
4. **Padrão do projeto?** compare com fluxo existente
5. **Código morto?** `Ctrl+Alt+H`
6. **pom.xml:** dependência surpresa?
7. **Segurança:** IDOR, token em log, secret hardcoded
8. **Consigo explicar cada linha?** Não → estude antes de aprovar

→ [17 - Code Review](17-Checklist-de-Code-Review.md) · [21 - IA](21-Como-trabalhar-com-IA-sem-depender-dela.md)

---

## 🧪 "O que testar, no mínimo?"

- Mapper: null, vazio, enum desconhecido
- Service: degradação E propagação (as duas decisões)
- Controller: validação (400) + contrato JSON (`jsonPath`)
- Client: WireMock com 200, 404, 500, timeout
- Asserção de **valores**, nunca só `assertNotNull`

→ [15 - Testes](15-Testes.md)

---

## 🚀 "Vou subir. Checklist relâmpago"

- [ ] Suíte verde (toda, não só a minha)
- [ ] Insomnia: feliz + erros
- [ ] Timeouts no yml de **todos** os ambientes
- [ ] Sem dado sensível em log; sem secret no repo
- [ ] Contrato retrocompatível (só adições)
- [ ] Mobile avisado; homolog testado
- [ ] Sei fazer rollback

---

## 🆘 "Produção quebrou e estou no plantão"

1. Respira. Pega **correlation-id** de um caso real
2. Logs: primeiro ERROR da cadeia (o resto é consequência)
3. Começou quando? **Teve deploy?** (causa nº 1) → rollback é resposta válida
4. É geral ou um MS específico? (health checks / painel)
5. Mitiga primeiro (rollback, flag off, degradação), causa raiz depois
6. Anota tudo para o postmortem

---

## 🧠 Mantras

- **O BFF orquestra e traduz. Regra de negócio é do MS.**
- **Contrato real > contrato imaginado.** (Insomnia antes de codar)
- **Todo campo do MS pode vir null.** O Mapper não confia em ninguém.
- **Dinheiro é BigDecimal. Sempre.**
- **Retry sem idempotência duplica PIX.**
- **Log sem correlation-id é diário sem data.**
- **A IA gera. Eu decido.**
