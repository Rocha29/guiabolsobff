# 19 — Prompts para IA

> Prompts prontos para o dia a dia de SDD (Spec Driven Development). A regra de ouro: **quanto mais contexto real (contrato do MS, código existente, história), melhor a saída — e menos chance de a IA inventar.**

## 🧱 Anatomia de um bom prompt de desenvolvimento

```
[PAPEL]     Você é um dev sênior Java/Spring Boot num BFF de banco digital.
[CONTEXTO]  Arquitetura: Front Mobile → Gateway → BFF → Microsserviços.
            Padrões do projeto: <cole um Controller/Service existente como exemplo>.
[FATO REAL] Contrato REAL do MS (resposta do Insomnia): <cole o JSON>.
[TAREFA]    Crie o fluxo completo para <história>.
[RESTRIÇÕES]- Sem regra de negócio no BFF (só orquestração/tradução)
            - Dinheiro em BigDecimal; null-safety no mapper
            - Não invente campos: use SOMENTE os do JSON fornecido
            - Siga exatamente o padrão do código de exemplo
[SAÍDA]     Liste os arquivos criados e AVISE o que você assumiu sem certeza.
```

O bloco **[FATO REAL]** é o que diferencia SDD sério de loteria: sem o JSON real, a IA cria um contrato plausível e falso.

## 📋 Prompts prontos

### 1. Criar um endpoint novo (fluxo completo)

```
Contexto: BFF Java 17 / Spring Boot / OpenFeign. Padrão do projeto no exemplo abaixo.
História: <cole a história e critérios de aceite>
Tela: o Response deve conter exatamente: <liste os campos da tela>
Contrato real do MS (não invente nada além disso): <JSON do Insomnia>

Gere: Controller, Service, FeignClient, ClientDTO, Response, Mapper, ErrorDecoder e o trecho do application.yml (com timeouts).
Regras: chamadas independentes em paralelo; degradar <X> se falhar; propagar erro se <Y> falhar; null-safety no mapper.
Ao final, liste TODAS as suposições que você fez.

Exemplo de padrão do projeto:
<cole um fluxo existente>
```

### 2. Explicar código existente (aprender o projeto)

```
Explique este código em 3 níveis:
1. O que ele faz (visão de negócio, 3 linhas)
2. Como funciona linha por linha (didático, para quem veio de QA)
3. Decisões de design: por que está estruturado assim e que alternativas existiriam

Depois me faça 3 perguntas para testar se eu entendi.

<código>
```

### 3. Revisar código (inclusive o que a própria IA gerou)

```
Atue como revisor sênior cético. Revise este código de BFF procurando ESPECIFICAMENTE:
1. Regra de negócio que deveria estar no microsserviço
2. Falta de null-safety / cenários de falha não tratados
3. Contrato: campos expostos indevidamente, tipos errados (double para dinheiro?)
4. Problemas de resiliência: timeout, retry em escrita, chamadas em série desnecessárias
5. Logs: dados sensíveis, falta de contexto, exceção sem stack trace
6. Segurança: IDOR (identidade vinda de input do usuário), secrets hardcoded

Para cada achado: gravidade (🔴🟡🟢), explicação e correção sugerida.
<código>
```

### 4. Gerar testes de borda

```
Gere testes JUnit 5 + Mockito para esta classe. Obrigatório cobrir:
- caminho feliz com asserção de VALORES (não só assertNotNull)
- campo null vindo do client / lista vazia / enum desconhecido
- client lançando exceção (timeout e 404): valide o comportamento decidido (degradar ou propagar)
NÃO mude o código de produção. Se o código não permitir testar algo, me avise em vez de contornar.
<código>
```

### 5. Debug assistido

```
Erro em produção no BFF. Me ajude com HIPÓTESES, não com código ainda.
Stack trace: <cole>
Código do fluxo: <cole>
Log da requisição: <cole>
Liste as 3 causas mais prováveis em ordem, e para cada uma: como eu confirmo (que breakpoint, que chamada no Insomnia, que log olhar).
```

### 6. Entender um erro/conceito

```
Sou dev em transição de QA para back-end Java. Explique <FeignException.ServiceUnavailable / MDC / lock otimista / ...>:
- o que significa na prática
- as 3 causas mais comuns num BFF
- como investigar cada uma
- como prevenir
Use analogias e um exemplo de código curto.
```

### 7. Traduzir história em plano técnico (antes de codar!)

```
História: <cole>
Tela: <descreva/cole>
MS disponíveis e contratos: <liste com JSONs>

NÃO gere código. Gere um PLANO:
1. Endpoints do BFF a criar (verbo, rota, request, response)
2. Sequência de chamadas aos MS (série/paralelo) com justificativa
3. Tabela de cenários de erro e comportamento em cada um
4. Decisões que EU preciso tomar (liste como perguntas)
5. Riscos e dependências
```

Este é o prompt mais poderoso da lista: usar a IA no **desenho** mantém você no comando — ela propõe, **você decide**, e só então ela gera código do plano aprovado.

## ⚠️ Anti-padrões de prompt

- ❌ "Crie um BFF de extrato" (sem contrato real → IA inventa tudo)
- ❌ Aceitar a 1ª resposta sem pedir "quais suposições você fez?"
- ❌ Colar erro e pedir "conserta" sem entender (você vira refém — [cap. 21](21-Como-trabalhar-com-IA-sem-depender-dela.md))
- ❌ Colar token/secret/dado real de cliente no prompt 🔴 (dado sensível NUNCA sai do ambiente corporativo)
- ❌ Deixar a IA escolher biblioteca nova sem validar com o padrão do time

## 👨‍💻 Como cada nível usa IA

**Júnior:** pede código pronto e cola. Rápido hoje, refém amanhã.

**Pleno:** fornece contexto real, restrições e padrão do projeto; pede plano antes de código; revisa com checklist ([cap. 17](17-Checklist-de-Code-Review.md)).

**Sênior:** usa IA como multiplicador nos dois extremos — exploração de design (prompt 7) e boilerplate (testes, mappers) — mantendo para si as decisões de arquitetura e o entendimento profundo. E ensina o time a fazer o mesmo.
