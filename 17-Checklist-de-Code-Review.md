# 17 — Checklist de Code Review

> Vale para revisar código de colega, código seu (antes do PR) e — com atenção redobrada — código gerado por IA.

## 🧭 Como revisar (método)

1. **Leia a história primeiro.** Sem saber o que deveria ser feito, você só revisa sintaxe.
2. **Comece pelo contrato** (Response/Request): é o que mais custa mudar depois.
3. **Depois o fluxo** (Controller → Service → Client): responsabilidades no lugar?
4. **Depois os detalhes** (null-safety, logs, nomes).
5. **Rode o código.** Review só de leitura deixa passar o que só execução mostra.
6. Comente com pergunta e contexto: *"o que acontece aqui se o MS devolver 503?"* ensina mais que *"falta try/catch"*.

## 🏛️ Arquitetura e responsabilidade

- [ ] Controller magro (rota + validação + delegação)?
- [ ] Regra de negócio de domínio vazou pro BFF? (teste do "canal web")
- [ ] Service orquestra; Mapper traduz; Client comunica — cada um no seu quadrado?
- [ ] JPA/Entity/acesso a banco apareceu no BFF? 🚩
- [ ] Chamadas independentes em paralelo?
- [ ] Falha de cada dependência tem comportamento decidido (propagar/degradar)?

## 📜 Contrato

- [ ] Response desenhado pra tela (não é cópia do ClientDTO)?
- [ ] Nada sensível/interno exposto?
- [ ] Mudança em contrato existente é retrocompatível (só adições)?
- [ ] ClientDTO bate com o JSON **real** do MS (tem print/collection do Insomnia no PR)?
- [ ] Dinheiro = `BigDecimal`; datas = tipos de data; opcionais = wrappers?

## 🛡️ Robustez

- [ ] Null-safety no Mapper (null, lista vazia, enum desconhecido)?
- [ ] Timeouts configurados para clients novos?
- [ ] ErrorDecoder/handler cobre os erros que o MS documenta?
- [ ] Nenhum `catch` vazio ou que só imprime?
- [ ] Retry apenas em operação idempotente?
- [ ] Identidade do cliente vem do gateway (nunca de body/param)? — IDOR check

## 🔎 Observabilidade

- [ ] Logs nos marcos com correlation-id e contexto?
- [ ] Nada sensível em log (token, CPF, cartão)?
- [ ] Nível certo (ERROR só para o que exige ação)?

## 🧪 Testes

- [ ] Cenários de erro e borda testados (não só caminho feliz)?
- [ ] Asserções em valores concretos?
- [ ] Decisões de degradação cobertas por teste?

## 🤖 Camada extra para código de IA

O código de IA parece certo — está formatado, nomeado e comentado. Os bugs dele são **semânticos**:

- [ ] **Contrato real?** Todos os paths/campos de client conferidos contra o MS de verdade (IA inventa contratos plausíveis)
- [ ] **Código morto?** Método/classe gerada que ninguém chama (`Ctrl+Alt+H`)
- [ ] **Padrão do projeto?** Compare com um fluxo existente — IA mistura estilos e versões de bibliotecas
- [ ] **Dependência nova no pom.xml?** Justificada? Versão compatível? (IA adiciona libs desnecessárias)
- [ ] **Mundo perfeito?** Cenários de null/falha/concorrência tratados?
- [ ] **Você consegue explicar cada linha?** Se não consegue explicar, não pode aprovar. Pergunte à IA, estude, e SÓ ENTÃO aprove ([cap. 21](21-Como-trabalhar-com-IA-sem-depender-dela.md))
- [ ] **Testes gerados testam algo?** Mude um valor esperado e veja se falham

## 👨‍💻 Como cada nível revisa

**Júnior:** olha sintaxe, nomes e formatação; aprova se "parece certo" e os testes passam.

**Pleno:** revisa contra a história e o contrato; roda o código; procura os cenários de falha; questiona responsabilidades fora do lugar.

**Sênior:** revisa o impacto sistêmico: esse contrato nos amarra em quê? Essa dependência nova aguenta nosso volume? Esse padrão novo vai ser copiado pelo time (review é onde a cultura se propaga)? E usa o review para ensinar, não só para filtrar.
