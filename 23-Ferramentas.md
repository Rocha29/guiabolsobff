# 23 — 🧰 Ferramentas do Dia a Dia

> A caixa de ferramentas do dev BFF. Não precisa instalar tudo hoje — comece pelo bloco "essenciais" e vá adicionando conforme a dor aparecer.

---

## 🥇 As essenciais (instale na primeira semana)

| Ferramenta | Para quê | Dica de ouro |
|---|---|---|
| **IntelliJ IDEA** | IDE principal Java/Spring | A Community já resolve; a Ultimate tem suporte Spring nativo (vale pedir licença à empresa) |
| **Insomnia** | Testar APIs (BFF e MS) | Crie **um workspace por projeto** e **environments** (local/dev/homolog) com variáveis `{{ baseUrl }}`, `{{ token }}` |
| **Docker Desktop** | Subir MS/banco localmente | `docker compose up -d` e você tem o ambiente inteiro sem instalar nada na máquina |
| **Git** | Versionamento | Configure `git config --global pull.rebase true` e agradeça depois |
| **draw.io** (diagrams.net) | Diagramas de arquitetura e fluxo | Desenhe **antes** de codar histórias complexas; salve o `.drawio` dentro do próprio repo (`/docs`) |

---

## 🧠 Plugins do IntelliJ

### Produtividade direta

| Plugin | O que faz | Por que vale |
|---|---|---|
| **Lombok** | Suporte às anotações Lombok | Obrigatório se o projeto usa `@Getter`, `@Builder` etc. |
| **SonarLint** | Análise estática em tempo real | Aponta bug/code smell **enquanto você digita** — é um code reviewer de bolso |
| **Rainbow Brackets** | Colore pares de chaves/parênteses | Salva a vida em lambdas e streams aninhados |
| **Key Promoter X** | Mostra o atalho toda vez que você usa o mouse | Melhor professor de atalhos que existe |
| **String Manipulation** | Converte camelCase ↔ snake_case, ordena, escapa | Perfeito para converter nomes de campos JSON ↔ Java |
| **.env files / EnvFile** | Variáveis de ambiente no Run Configuration | Rode local com secrets fora do código |

### Específicos do nosso mundo (Spring/API)

| Plugin | O que faz |
|---|---|
| **JPA Buddy** | Gera/valida Entities, enxerga o mapeamento do banco |
| **MapStruct Support** | Navegação e autocomplete em mappers MapStruct |
| **Mermaid** | Renderiza os diagramas deste guia direto no editor |
| **Diff / JSON tools (ex.: Json Parser)** | Formatar/validar JSON sem sair da IDE |
| **GitToolBox** | Mostra autor/idade de cada linha inline + status do branch |

### Testes e qualidade

| Plugin | O que faz |
|---|---|
| **JUnit / coverage nativo** | Rode com Coverage e veja linhas não testadas pintadas de vermelho |
| **Randomness** | Gera CPF-like, UUID, datas aleatórias para massa de teste |

---

## 💙 Extensões do VS Code

> Mesmo com IntelliJ como IDE principal, o VS Code brilha para: Markdown (este guia!), YAML, scripts, e leitura rápida de repositórios.

| Extensão | Para quê |
|---|---|
| **Extension Pack for Java** (Microsoft) | Se quiser rodar Java no VS Code: language server, debugger, Maven |
| **Spring Boot Extension Pack** | Suporte a Spring Boot: dashboard, properties com autocomplete |
| **REST Client** | Chama APIs a partir de arquivos `.http` versionados no repo — a coleção vira código revisável! |
| **Thunder Client** | Alternativa ao Insomnia dentro do VS Code |
| **YAML** (Red Hat) | Valida `application.yml` e docker-compose (indentação errada = bug clássico) |
| **Markdown All in One** + **Markdown Preview Mermaid Support** | Escrever/ler este guia com preview dos diagramas |
| **GitLens** | Blame linha a linha, histórico de arquivo — "quem e por que mudou isso?" |
| **Docker** (Microsoft) | Gerenciar containers/imagens sem decorar comandos |
| **Error Lens** | Erros inline na própria linha, impossíveis de ignorar |
| **Todo Tree** | Junta todos os `// TODO` do projeto num painel |
| **EditorConfig** | Respeita o padrão de formatação do time automaticamente |

---

## 🌐 APIs e contratos

| Ferramenta | Para quê |
|---|---|
| **Insomnia** | Nosso padrão para requests manuais |
| **Postman** | Alternativa; comum em times de QA — você provavelmente já domina |
| **Swagger UI / Springdoc** | Documentação viva dos endpoints (`/swagger-ui.html`) — pergunte se os MS expõem |
| **Editor OpenAPI (editor.swagger.io)** | Ler/escrever contratos `openapi.yml` |
| **WireMock** | Simular MS em testes e localmente (MS fora do ar? Mocka e segue o baile) |
| **jwt.io** | Decodificar tokens JWT na hora do debug de 401/403 (⚠️ nunca cole token de **produção** em site externo) |
| **JSONPath / jsonpath.com** | Testar expressões `$.dados.saldo` antes de usar no teste |

---

## 📊 Diagramas e documentação

| Ferramenta | Quando usar |
|---|---|
| **draw.io / diagrams.net** | Arquitetura, fluxos complexos, apresentações — tem app desktop e plugin pro VS Code (`.drawio.png` é editável E renderiza no GitHub!) |
| **Mermaid** | Diagramas como código dentro do Markdown — renderiza nativo no GitHub; ideal para docs que vivem no repo |
| **Excalidraw** | Rascunho rápido com cara de quadro branco; ótimo para pensar junto em call |
| **mermaid.live** | Editor online para testar Mermaid antes de commitar |

**Regra prática:** diagrama que precisa viver junto do código → Mermaid no `.md`. Diagrama grande de arquitetura para reunião → draw.io.

---

## 🖥️ Terminal e utilitários

| Ferramenta | Para quê |
|---|---|
| **curl** | Requests rápidos no terminal; é o que você vai ver em runbooks |
| **jq** | Formatar/filtrar JSON no terminal: `curl ... \| jq '.dados.saldo'` |
| **HTTPie** | curl com sintaxe humana: `http GET :8080/v1/contas/123/saldo` |
| **k9s / Lens** | Ver pods, logs e restarts no Kubernetes sem decorar kubectl (se a empresa usa k8s) |
| **DBeaver** | Cliente universal de banco — consultar a Entity na fonte |
| **Windows Terminal + WSL2** (se Windows) | Ambiente Linux de verdade para Docker e scripts |

---

## 🤖 IA no fluxo (com as rédeas na mão)

| Ferramenta | Papel |
|---|---|
| **Claude / Claude Code** | Gerar código, revisar, explicar trecho legado, gerar testes |
| **GitHub Copilot** | Autocomplete inline na IDE |
| **SonarLint (de novo!)** | O contrapeso: análise estática **independente** do que a IA gerou |

> ⚠️ Toda ferramenta de IA passa pelo checklist do [Capítulo 21](21-Como-trabalhar-com-IA-sem-depender-dela.md). A IA entra no fluxo, mas a revisão é sua.

---

## 🧪 Kit do ex-QA (sua vantagem competitiva)

Ferramentas que você já conhece de QA e continuam úteis no BFF:

- **Postman/Insomnia collections** → agora viram sua bancada de desenvolvimento, não só de teste
- **WireMock** → antes você mockava para testar; agora mocka para **desenvolver** sem depender do MS
- **Charles Proxy / mitmproxy** → interceptar o tráfego do app mobile e ver **exatamente** o que o front manda pro BFF (ouro para debugar contrato)
- **JMeter / k6** → quando alguém perguntar "o BFF aguenta?", você já sabe responder com dados

---

## ✅ Checklist de setup (dia 1 no projeto)

- [ ] IntelliJ + Lombok + SonarLint instalados
- [ ] JDK certo (confirme a versão no `pom.xml` → `<java.version>`)
- [ ] Docker rodando; `docker compose up` do projeto funciona
- [ ] Insomnia com environment local/dev configurado (baseUrl + token)
- [ ] Acesso ao Git da empresa + SSH key configurada
- [ ] Consegui rodar o BFF local e chamar 1 endpoint com sucesso
- [ ] Sei onde ficam os logs e o painel de observabilidade
- [ ] draw.io ou Mermaid pronto para desenhar a primeira história

---

⬅️ [22 - Guia de Bolso](22-Guia-de-Bolso.md) · [Voltar ao índice](README.md)
