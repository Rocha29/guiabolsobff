# 📘 Guia de Bolso — Desenvolvedor BFF Java

> **De QA para Back-end.** Material de consulta diária para desenvolvimento de BFF (Backend For Frontend) com Java + Spring Boot, em arquitetura de microsserviços.

Este não é um curso. É um **guia de bolso**: aberto durante o trabalho, consultado quando chega uma história, quando aparece um erro 500, quando a IA gera um código e você precisa validar se está certo.

---

## 🗺️ Como usar este guia

| Situação | Vá para |
|---|---|
| Entrei no time agora | [01 - Arquitetura](01-Arquitetura.md) → [02 - Fluxo da Requisição](02-Fluxo-da-Requisicao.md) |
| Chegou uma história nova | [16 - Checklist de História](16-Checklist-de-Historia.md) |
| Preciso criar um endpoint | [03 - Controller](03-Controller.md) → [04 - Service](04-Service.md) |
| Preciso chamar um microsserviço | [05 - FeignClient](05-FeignClient.md) |
| Não sei qual objeto criar | [06 - DTO](06-DTO.md) → [07 - Response](07-Response.md) → [08 - Mapper](08-Mapper.md) |
| Deu erro (4xx / 5xx / timeout) | [12 - Erros HTTP](12-Erros-HTTP.md) |
| Preciso debugar | [13 - Debug](13-Debug.md) → [14 - Logs](14-Logs.md) |
| Vou revisar código (meu ou da IA) | [17 - Checklist de Code Review](17-Checklist-de-Code-Review.md) → [21 - IA sem dependência](21-Como-trabalhar-com-IA-sem-depender-dela.md) |
| Consulta rápida no meio do trabalho | [22 - Guia de Bolso](22-Guia-de-Bolso.md) ⚡ |
| Montar meu ambiente / escolher ferramentas | [23 - Ferramentas do Dia a Dia](23-Ferramentas.md) 🧰 |

---

## 📚 Índice completo

1. [Arquitetura](01-Arquitetura.md) — o mapa do sistema: Front → Gateway → BFF → Microsserviços → Banco
2. [Fluxo da Requisição](02-Fluxo-da-Requisicao.md) — a vida de uma requisição, do toque na tela até o banco
3. [Controller](03-Controller.md) — a porta de entrada do BFF
4. [Service](04-Service.md) — onde mora a orquestração e a regra do BFF
5. [FeignClient](05-FeignClient.md) — como o BFF conversa com os microsserviços
6. [DTO](06-DTO.md) — os objetos que trafegam entre as camadas
7. [Response](07-Response.md) — o contrato de saída para o mobile
8. [Mapper](08-Mapper.md) — a tradução entre mundos (MS → BFF → Front)
9. [Entity](09-Entity.md) — por que o BFF (quase) não tem Entity
10. [Headers](10-Headers.md) — correlation-id, autorização, canal, versão do app
11. [Autenticação](11-Autenticacao.md) — token, JWT, OAuth2 e propagação de credenciais
12. [Erros HTTP](12-Erros-HTTP.md) — 400, 401, 403, 404, 409, 422, 500, 503, timeout e cia
13. [Debug](13-Debug.md) — breakpoints, call stack e como achar o culpado
14. [Logs](14-Logs.md) — o que logar, o que NUNCA logar, e como rastrear uma requisição
15. [Testes](15-Testes.md) — unitário, integração e contrato (com seu olhar de QA)
16. [Checklist de História](16-Checklist-de-Historia.md) — o que fazer quando a história chega
17. [Checklist de Code Review](17-Checklist-de-Code-Review.md) — revisando código humano e de IA
18. [Perguntas que sempre faço](18-Perguntas-que-sempre-faco.md) — antes, durante e depois de codar
19. [Prompts para IA](19-Prompts-para-IA.md) — prompts prontos para SDD no dia a dia
20. [Glossário](20-Glossario.md) — todos os termos do time traduzidos
21. [⭐ Como trabalhar usando IA sem ficar dependente dela](21-Como-trabalhar-com-IA-sem-depender-dela.md)
22. [⚡ Guia de Bolso](22-Guia-de-Bolso.md) — resumos ultrarrápidos para o meio do expediente
23. [🧰 Ferramentas do Dia a Dia](23-Ferramentas.md) — IDE, plugins, Insomnia, draw.io e o kit completo

---

## 🏗️ A arquitetura em uma imagem

```mermaid
flowchart TD
    A[📱 Front Mobile] --> B[🚪 Gateway / Caronte]
    B --> C[🎯 BFF - Backend For Frontend]
    C --> D[⚙️ Microsserviço de Clientes]
    C --> E[⚙️ Microsserviço de Contas]
    C --> F[⚙️ Microsserviço de Cartões]
    D --> G[(🗄️ Banco Clientes)]
    E --> H[(🗄️ Banco Contas)]
    F --> I[(🗄️ Banco Cartões)]
```

**Regra de ouro deste guia:** o BFF **orquestra e traduz**. Quem guarda dados e executa regra de negócio pesada são os microsserviços.

---

## 🧭 Filosofia do guia

Cada capítulo segue a mesma trilha:

1. **Explicação simples** — como se você tivesse chegado hoje no time
2. **Como pensa o júnior / pleno / sênior** — três níveis de maturidade sobre o mesmo tema
3. **Fluxograma Mermaid** — visualizar antes de codar
4. **Exemplo real** — buscar cliente, saldo, extrato, PIX, login...
5. **Código explicado linha por linha**
6. **Como debugar e identificar problemas**
7. **Como validar código gerado por IA**
8. **Checklist final**

> 💡 **Lembre-se:** você vem de QA. Isso é uma **vantagem**, não um atraso. Você já pensa em cenários de erro, contratos de API e casos de borda antes da maioria dos devs. Este guia vai usar isso a seu favor o tempo todo.
