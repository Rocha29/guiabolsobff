# 20 — Glossário

> Os termos que você vai ouvir na daily, no PR e no incidente — traduzidos.

## Arquitetura

| Termo | Tradução |
|---|---|
| **BFF (Backend For Frontend)** | Backend feito sob medida para UM front (ex: mobile). Orquestra MS e traduz dados para a tela |
| **Gateway / Caronte** | Porta de entrada da rede: valida token, roteia, aplica rate limit |
| **Microsserviço (MS)** | Serviço pequeno, dono de UM domínio (clientes, contas...) e do SEU banco |
| **Domínio** | Área de negócio com regras próprias (Contas, Cartões, PIX) |
| **Orquestração** | Coordenar chamadas a vários serviços para compor um resultado |
| **Agregação** | Juntar dados de várias fontes em uma resposta só |
| **Downstream / Upstream** | Serviços que EU chamo / serviços que ME chamam |
| **Monólito** | O oposto de microsserviços: tudo numa aplicação só |
| **Sidecar / Service mesh** | Infra de rede entre serviços (mTLS, retry, observabilidade) fora do seu código |

## Comunicação e contratos

| Termo | Tradução |
|---|---|
| **Contrato** | O formato acordado de request/response de uma API |
| **Payload** | O corpo (body) da mensagem |
| **DTO** | Objeto burro que só carrega dados entre fronteiras |
| **Serialização / Desserialização** | Objeto → JSON / JSON → objeto (quem faz é o Jackson) |
| **Idempotência** | Chamar N vezes = mesmo efeito de 1 vez. Vital em pagamento |
| **Retrocompatível** | Mudança que não quebra quem já usa (só adicionar, nunca remover) |
| **Versionamento (/v1, /v2)** | Manter contratos antigos vivos enquanto os novos nascem |
| **Contract-first** | Desenhar o contrato ANTES de codar, junto com quem consome |
| **Breaking change** | Mudança que quebra os consumidores |
| **Mock / Stub** | Implementação falsa para teste (Mockito, WireMock) |

## Resiliência e performance

| Termo | Tradução |
|---|---|
| **Timeout (connect/read)** | Tempo máximo para conectar / para receber resposta |
| **Retry** | Tentar de novo. Seguro só em operação idempotente |
| **Circuit breaker** | "Disjuntor": após N falhas, para de chamar o serviço doente por um tempo (Resilience4j) |
| **Fallback** | Plano B quando a chamada falha (valor padrão, cache, lista vazia) |
| **Degradação graciosa** | Entregar a experiência parcial em vez de erro total |
| **Rate limit / Throttling** | Limitar requisições por período |
| **Latência** | Tempo de resposta. **p99** = o tempo abaixo do qual ficam 99% das requisições |
| **SLA / SLO** | Compromisso/objetivo de disponibilidade e desempenho |
| **Efeito cascata** | Um serviço lento esgota threads de quem o chama e derruba a cadeia |
| **Backpressure** | Mecanismos para não aceitar mais carga do que se consegue processar |

## Segurança

| Termo | Tradução |
|---|---|
| **Autenticação vs Autorização** | Quem é você (401) vs o que pode fazer (403) |
| **JWT** | Token assinado com claims (sub, exp). Legível por qualquer um — nunca põe segredo dentro |
| **OAuth2 / OpenID Connect** | Protocolos padrão de autorização/autenticação por trás do login |
| **Claims / Scopes** | Informações/permissões dentro do token |
| **Refresh token** | Token de longa duração que renova o access token sem novo login |
| **IDOR** | Acessar recurso alheio trocando um id no request. Prevenção: identidade só do token |
| **mTLS** | TLS mútuo: cliente e servidor se autenticam por certificado (comum entre serviços internos) |
| **Vault / Secret manager** | Onde vivem os segredos (nunca no código/repo) |
| **LGPD / PII** | Lei de proteção de dados / dados pessoais. Motivo de mascarar CPF em log |

## Operação e observabilidade

| Termo | Tradução |
|---|---|
| **Correlation-id / Trace-id** | Identificador que carimba todos os logs de uma requisição em todos os serviços |
| **MDC** | Contexto do SLF4J que anexa ids a todos os logs da thread |
| **Observabilidade** | Logs + métricas + traces: enxergar o sistema por fora |
| **APM** | Ferramenta de monitoramento de performance (Dynatrace, Datadog, New Relic) |
| **Health check** | Endpoint que diz se o serviço está vivo/pronto (actuator/health) |
| **Rollback** | Voltar a versão anterior após deploy problemático |
| **Feature flag / toggle** | Ligar/desligar funcionalidade sem deploy |
| **Canary / Blue-green** | Estratégias de deploy gradual/seguro |
| **Pod / réplica** | Instância do serviço rodando no Kubernetes |
| **Postmortem** | Análise sem culpados após incidente: o que houve, por que, como prevenir |

## Processo e time

| Termo | Tradução |
|---|---|
| **História / Épico** | Unidade de trabalho / conjunto de histórias |
| **Critério de aceite** | Condições objetivas para a história estar pronta |
| **Refinamento** | Cerimônia de entender e fatiar histórias antes da sprint |
| **DoR / DoD** | Definition of Ready (pode entrar na sprint) / Done (pode sair) |
| **PR / MR** | Pull/Merge Request — pedido de revisão para integrar código |
| **Pipeline / CI/CD** | Esteira automática: build, testes, deploy |
| **Débito técnico** | Atalho consciente que cobra juros depois |
| **Spike** | História de investigação (aprender/provar algo, não entregar feature) |
| **SDD (Spec Driven Development)** | Desenvolvimento guiado por especificação, com IA gerando código a partir dela |

## Java/Spring que caem na conversa

| Termo | Tradução |
|---|---|
| **Bean** | Objeto gerenciado pelo Spring (criado e injetado por ele) |
| **Injeção de dependência** | O Spring entrega os objetos de que sua classe precisa (via construtor) |
| **Annotation** | `@Alguma` — metadado que o framework lê para configurar comportamento |
| **Jackson** | Biblioteca que converte JSON ↔ objeto |
| **Lombok** | Gera getters/construtores/log em compile-time (`@Data`, `@Slf4j`...) |
| **Actuator** | Endpoints de gestão do Spring Boot (health, metrics, info) |
| **Classpath** | O conjunto de código/bibliotecas visível para a JVM |
| **GC (Garbage Collector)** | Coleta de memória da JVM. "Pausa de GC" = suspeito clássico de lentidão |
| **Thread pool** | Conjunto reutilizável de threads. Esgotou = requisições enfileiram/caem |
| **Virtual Threads** | Threads leves (Java 21+) que mudam o jogo de concorrência para I/O |
