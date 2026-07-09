# 18 — Perguntas que sempre faço

> As perguntas certas, na hora certa, valem mais que respostas decoradas. Use como roteiro mental.

## 📥 Quando a história chega

1. Qual problema do usuário isso resolve?
2. Como é a **tela**? (o Response nasce dela)
3. De quais **microsserviços** vem cada dado? Os endpoints existem?
4. Quais são os **cenários de erro** possíveis? O que a tela mostra em cada um?
5. Existe algo **parecido no projeto** para seguir o padrão?
6. Isso é **leitura** ou **escrita**? (escrita → idempotência, riscos, transação no MS)
7. O que está **fora do escopo**? (evita gold plating)

## ⚙️ Enquanto desenvolvo

8. Essa lógica pertence ao BFF ou ao MS? ("se surgir canal web, duplicaria?")
9. O que acontece se **este** MS estiver fora / lento / devolver null?
10. Essas chamadas podem ir em **paralelo**?
11. Esse campo pode vir null? O que faço com ele?
12. Esse nome de campo bate com o JSON **real** do MS?
13. Estou repetindo código que já existe no projeto?
14. Se isso quebrar em produção às 3h, **o log conta a história**?

## 🤝 Quando dependo de outro time

15. O contrato que preciso está **documentado e estável**, ou vou construir sobre areia?
16. Em qual **ambiente** posso testar contra o serviço deles?
17. Qual o **prazo** deles vs o meu? (desalinhamento aqui = sprint estourada)
18. Quem é o **ponto de contato** quando o serviço deles se comportar estranho?

## 🚀 Antes de entregar

19. Reli os **critérios de aceite** um por um?
20. Testei os cenários de **erro**, não só o feliz?
21. Testei em **homolog** (não só local)?
22. O dev **mobile** sabe que o contrato está pronto e onde?
23. Se der problema no deploy, **como faço rollback**? A mudança é retrocompatível?

## 🤖 Antes de aceitar código de IA

24. Eu consigo **explicar cada linha** para um colega?
25. O contrato que a IA usou **existe de verdade**?
26. Que cenário de falha a IA **não** tratou?
27. Isso segue o **padrão do projeto** ou o padrão do tutorial em que ela foi treinada?
28. O que eu **aprendi** com esse código? (se a resposta é "nada", pare e estude-o — [cap. 21](21-Como-trabalhar-com-IA-sem-depender-dela.md))

## 🧠 Perguntas de crescimento (uma por semana)

- Por que essa decisão de arquitetura foi tomada neste projeto? (pergunte aos sêniores — histórias de guerra ensinam mais que docs)
- O que mais quebra em produção no nosso time? Por quê?
- Qual parte do sistema eu não saberia debugar sozinho hoje? (vá estudá-la antes de precisar)

## 👨‍💻 Como cada nível usa perguntas

**Júnior:** pergunta "como faço X?" — busca instrução.

**Pleno:** pergunta "por que fazemos X assim?" — busca o raciocínio para decidir sozinho da próxima vez.

**Sênior:** pergunta "e se...?" — provoca o cenário que ninguém pensou (e se o MS duplicar o evento? e se o app antigo chamar isso?). E faz as perguntas em público, para o time inteiro aprender junto.
