# 21 — ⭐ Como trabalhar usando IA sem ficar dependente dela

> A pergunta que define sua carreira nos próximos anos não é "sei usar IA?" — todo mundo vai saber. É: **"eu continuo sendo o engenheiro, ou virei o estagiário da IA?"**

## 🎯 O princípio

**A IA gera. Você decide.**

- Decisão de arquitetura → sua
- Contrato com o mobile → seu
- O que é essencial vs degradável na tela → seu
- Aprovação final de cada linha → sua
- Digitação de boilerplate → dela

O dia em que você aprova código que não consegue explicar, a hierarquia inverteu. E ela inverte silenciosamente, um PR de cada vez.

## 🚦 O teste da dependência (seja honesto)

Responda sobre a última feature que você entregou com IA:

1. Você consegue **explicar cada classe** para um colega, de cabeça?
2. Se o código quebrar em produção, você **debuga sem a IA**?
3. Você saberia **reescrever a parte central** sozinho (mais devagar, mas saberia)?
4. Você **discordou** da IA em algum ponto e mudou a abordagem?

4 sins = você está no comando. 2 ou menos = alerta: você está acumulando **débito de conhecimento** — parece produtividade, cobra juros no primeiro incidente sério (que sempre acontece fora do horário, com pressão, e sem tempo de "perguntar pra IA e torcer").

## 🔍 Como revisar código gerado por IA

A IA erra diferente de humano. Humano erra por pressa/cansaço; IA erra por **não conhecer sua realidade** — com total confiança e ótima formatação.

### Os 7 pecados capitais do código de IA

1. **Contrato inventado** — paths e campos plausíveis que não existem no MS real. *Antídoto:* JSON real do Insomnia lado a lado com o ClientDTO.
2. **Mundo perfeito** — zero tratamento de null, vazio, timeout, concorrência. *Antídoto:* sua tabela de cenários de erro (QA mode ON).
3. **Regra de negócio no lugar errado** — IA não conhece a divisão BFF/MS do seu sistema. *Antídoto:* teste do "canal web" ([cap. 04](04-Service.md)).
4. **Frankenstein de padrões** — mistura estilos, versões de lib e convenções de projetos diferentes. *Antídoto:* comparar com um fluxo existente do SEU projeto.
5. **Código morto** — classes/métodos que ninguém chama. *Antídoto:* `Ctrl+Alt+H` em tudo que ela criou.
6. **Dependência surpresa** — lib nova no pom.xml sem necessidade. *Antídoto:* revisar o diff do pom com carinho.
7. **Segurança ingênua** — identidade via parâmetro (IDOR), token em log, secret hardcoded. *Antídoto:* checklist de segurança ([cap. 10](10-Headers.md), [11](11-Autenticacao.md), [14](14-Logs.md)).

### Como validar arquitetura

Pergunte à IA (sim, use-a contra ela mesma): *"desenhe em Mermaid o fluxo do código que você gerou"*. Compare com o desenho que VOCÊ fez na fase de plano. Divergiu? Alguém está errado — descubra quem, **antes** de commitar.

### Como validar regras de negócio

A IA não leu sua história — leu seu prompt. Volte aos **critérios de aceite**, um por um, e aponte no código ONDE cada um é atendido. Critério sem linha correspondente = buraco. Linha sem critério correspondente = a IA inventou requisito.

### Como identificar código ruim (mesmo bonito)

- Método de 60 linhas fazendo 4 coisas
- `try/catch` genérico engolindo tudo
- Comentários explicando O QUE (código bom explica-se; comentário bom explica POR QUÊ)
- Abstração prematura (interface com uma implementação, factory sem variação)
- Cópia sutil de lógica que já existe no projeto

## 🧠 Como aprender ENQUANTO usa IA (o método)

### 1. Plano antes de código
Use o prompt 7 do [cap. 19](19-Prompts-para-IA.md): a IA propõe o plano, **você aprova o design**. Quem desenha, aprende. Quem só recebe, decora.

### 2. A regra dos 15 minutos
Antes de pedir a solução para um erro, tente 15 minutos sozinho: leia o stack trace, formule hipótese, teste. SÓ ENTÃO pergunte — e pergunte a hipótese, não a solução: *"acho que é X porque Y — confere?"*. A luta curta é onde o aprendizado gruda; a resposta pronta escorre.

### 3. Interrogue todo código que não entender
```
"Por que você usou CompletableFuture aqui e não @Async?"
"O que aconteceria se removêssemos esse orElseThrow?"
"Que alternativas existiam para esse design e por que essa?"
```
Você tem um sênior infinitamente paciente à disposição. Usá-lo só para digitar é desperdício absurdo — use-o como **mentor socrático**.

### 4. Reescreva um trecho por semana
Escolha um trecho gerado (um mapper, um teste) e reescreva do zero, sem olhar. Compare. As diferenças são exatamente o que você ainda não sabia. 30 minutos/semana que compõem absurdamente.

### 5. Feche o ciclo: código → conhecimento
Depois de cada feature com IA, escreva 5 linhas (num `APRENDIZADOS.md` seu):
- O que a IA fez que eu não teria feito?
- O que ela errou e como percebi?
- Que conceito novo apareceu? (vá ler sobre ele 10 min)
Sem esse fecho, a feature passa e o conhecimento não fica.

### 6. Mantenha "músculos de emergência"
Uma vez por mês, faça uma tarefa pequena inteira SEM IA (um endpoint simples, um bug). Como simular queda de energia num hospital: você garante que o gerador funciona **antes** de precisar dele.

## 📈 O caminho: de QA a back-end sólido na era da IA

Sua rota não é "aprender a codar tudo na mão como em 2015". É:

1. **Dominar o mapa** (arquitetura, fluxo, responsabilidades — caps. 01-02) → para dirigir a IA
2. **Dominar contratos e bordas** (caps. 05-08 + sua bagagem de QA) → para pegar os erros dela
3. **Dominar debug e observabilidade** (caps. 13-14) → para os momentos em que só você resolve
4. **Usar IA para volume** (boilerplate, testes, exploração) → para entregar como um pleno desde cedo
5. **Interrogar tudo** → para que cada entrega deposite conhecimento em você, não só no repositório

O dev que a IA substitui é o que só digitava. O dev que a IA multiplica é o que **entende, decide e valida**. Este guia inteiro existe para te colocar no segundo grupo.

## ✅ Checklist antes de aprovar código da IA

- [ ] Explico cada linha sem colar no chat
- [ ] Contratos conferidos contra o MS real
- [ ] Critérios de aceite mapeados linha a linha
- [ ] Cenários de falha da minha tabela todos tratados
- [ ] Padrão do projeto respeitado (comparei com fluxo existente)
- [ ] Sem código morto, sem dependência surpresa, sem furo de segurança
- [ ] Testes falham quando eu saboto um valor esperado
- [ ] Anotei o que aprendi (5 linhas)
