# 16 — Checklist de História

> Chegou uma história na sprint. Este é o passo a passo do que fazer **antes, durante e depois** — o roteiro completo, do refinamento ao deploy.

## 📥 Fase 1 — Entender (antes de escrever qualquer código)

- [ ] **Li a história inteira**, inclusive critérios de aceite e anexos (tela/Figma!)
- [ ] **Vi a tela.** O Response nasce da tela. Sem tela, sem contrato.
- [ ] Sei responder: **qual problema do usuário isso resolve?** (Se não sei, pergunto ao PO)
- [ ] **Quais microsserviços fornecem os dados?** Cada campo da tela tem uma origem mapeada
- [ ] **Os endpoints dos MS já existem?** Se não → dependência! Sinalize JÁ (bloqueio descoberto no dia 1 é planejamento; no último dia é atraso)
- [ ] Chamei os endpoints dos MS no **Insomnia** e salvei os JSONs reais (não confio em doc)
- [ ] Defini os **cenários de erro**: MS fora? dado inexistente? regra violada? (seu forte de QA — faça a tabela de cenários AGORA)
- [ ] Existe endpoint/fluxo **parecido no projeto** para usar como referência de padrão?

## 📐 Fase 2 — Desenhar (15 minutos que economizam 2 dias)

- [ ] Rascunhei o fluxo: Controller → Service → Client(s) → Mapper → Response
- [ ] Desenhei o **contrato do Response** e validei com o dev mobile (contract-first!)
- [ ] Decidi: chamadas em série ou paralelo? O que é essencial vs degradável?
- [ ] Decidi onde mora cada lógica (teste do "canal web" — [cap. 04](04-Service.md))
- [ ] Operação de escrita? Pensei em **idempotência**
- [ ] Listei o que vou pedir pra IA gerar e o que vou revisar com atenção ([cap. 21](21-Como-trabalhar-com-IA-sem-depender-dela.md))

## ⚙️ Fase 3 — Construir

Ordem sugerida (de fora pra dentro):

1. [ ] **ClientDTO + FeignClient** (com o JSON real do Insomnia do lado)
2. [ ] **Response** (com a tela do lado)
3. [ ] **Mapper** + testes de borda
4. [ ] **Service** (orquestração + decisões de falha) + testes
5. [ ] **Controller** + validações + testes
6. [ ] **ErrorDecoder/handler** para os erros mapeados na Fase 1
7. [ ] **application.yml**: URLs, timeouts (todos os ambientes!)
8. [ ] Logs nos marcos do fluxo ([cap. 14](14-Logs.md))

## ✅ Fase 4 — Validar (antes do PR)

- [ ] Roteiro de teste manual no Insomnia: feliz + TODOS os cenários de erro da Fase 1
- [ ] Testei com o MS **desligado/mockado fora** (WireMock com delay/500) — comportou como desenhado?
- [ ] Rodei a suíte inteira (não só meus testes)
- [ ] Revisei meu próprio diff linha por linha ANTES de abrir o PR (você vai achar coisa, sempre acha)
- [ ] Critérios de aceite da história: reli um por um e marquei ✔

## 🚀 Fase 5 — Entregar

- [ ] PR com descrição: o que, por quê, como testar, prints do Insomnia
- [ ] Avisei o dev mobile que o contrato está disponível em [ambiente]
- [ ] Acompanhei o deploy em homolog e **testei em homolog** (ambiente != local)
- [ ] Após deploy em prod: olhei logs/métricas do endpoint novo na primeira hora

## 👨‍💻 Como cada nível trata uma história

**Júnior:** lê a descrição, começa a codar, descobre as surpresas no meio (endpoint do MS não existe, campo não vem de onde achava).

**Pleno:** investe na Fase 1-2, descobre bloqueios cedo, valida contrato com mobile antes, entrega sem sustos.

**Sênior:** além disso, questiona a história ("essa tela precisa MESMO de 2 endpoints novos ou o /home existente atende?"), enxerga impacto em outros times e negocia escopo/contratos antes da sprint começar.
