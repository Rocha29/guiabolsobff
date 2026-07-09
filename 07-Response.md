# 07 — Response

## 🎯 O que é

O Response é o **contrato de saída do BFF para o app**. É o DTO mais importante do BFF, porque:

1. É **desenhado para a tela**, não para o banco nem para o MS
2. Uma vez publicado, **vive por anos** (apps antigos na loja continuam chamando)
3. É a **barreira final** de segurança e privacidade antes do mundo externo

> Pense no Response como uma API pública da sua empresa. Porque é exatamente isso que ele é.

## 💻 Exemplo real: extrato

O MS devolve lançamentos "crus":

```json
[
  {"id": "l-9", "type": "DEBIT", "amount": 152.90, "date": "2026-07-08T14:22:01Z", "merchantCategoryCode": "5411", "description": "SUPERMERCADO XYZ LTDA"},
  {"id": "l-8", "type": "CREDIT", "amount": 3500.00, "date": "2026-07-05T09:00:00Z", "merchantCategoryCode": null, "description": "TED RECEBIDA"}
]
```

A **tela** de extrato mostra: lista agrupada por dia, com ícone por categoria, valor com sinal e descrição amigável. Então o Response é desenhado assim:

```java
public record ExtratoResponse(
    List<GrupoDiaResponse> dias                     // (1)
) {
    public record GrupoDiaResponse(
        LocalDate data,                             // (2)
        List<LancamentoResponse> lancamentos
    ) {}

    public record LancamentoResponse(
        String id,                                  // (3)
        String descricao,
        BigDecimal valor,                           // (4)
        TipoLancamento tipo,                        // (5)
        String categoria                            // (6)
    ) {}

    public enum TipoLancamento { ENTRADA, SAIDA }
}
```

**Linha por linha:**

1. A estrutura **espelha a tela** (grupos por dia), não o retorno do MS (lista plana). Agrupar no BFF poupa processamento no device e garante consistência entre iOS e Android.
2. `LocalDate` serializa como `"2026-07-08"` — formatação visual ("Ter, 8 de julho") pode ficar no app; a **estrutura** fica no BFF. Alinhe com o time mobile onde termina a responsabilidade de cada um.
3. O `id` vai junto: a tela vai precisar dele quando o usuário tocar no lançamento (detalhe).
4. Valor sempre positivo + campo `tipo` separado — mais explícito para o app do que sinal negativo mágico.
5. Enum próprio (`ENTRADA/SAIDA`) traduzido de `CREDIT/DEBIT`: se o MS criar um `type` novo, seu Mapper decide o que fazer em vez de vazar valor desconhecido pro app.
6. `merchantCategoryCode: "5411"` virou `categoria: "MERCADO"` — tradução de código interno para conceito de tela. A tabela de-para mora no BFF (Mapper/enum).

### Envelope de erro (Response de erro também é contrato!)

```java
public record ErroResponse(
    String codigo,        // "CONTA_NAO_ENCONTRADA" — código estável p/ o app decidir a UX
    String mensagem,      // "Conta não localizada" — texto exibível
    String correlationId  // para o suporte rastrear
) {}
```

O app **não** deve fazer parse de stack trace nem de mensagem em inglês do Spring. Padronize o envelope de erro com o time mobile e use no `@RestControllerAdvice` ([12 - Erros HTTP](12-Erros-HTTP.md)).

## 🧠 Regras de evolução de contrato (as mais importantes!)

| Ação | Pode? | Por quê |
|---|---|---|
| **Adicionar** campo novo | ✅ | Apps antigos ignoram campos desconhecidos |
| **Remover** campo | ❌ | App antigo na loja quebra. Deprecie e só remova em `/v2` |
| **Renomear** campo | ❌ | É remover + adicionar. Quebra igual |
| Mudar **tipo** de campo (`string` → `number`) | ❌ | Quebra o parse no app |
| Campo que era sempre preenchido virar `null` | ⚠️ | Tecnicamente compila, na prática crasha app que não trata null |

**Se precisa quebrar: versione.** `/v1/extrato` continua vivo, `/v2/extrato` nasce com o contrato novo, e um dia (meses depois) o v1 morre com telemetria mostrando zero uso.

## 👨‍💻 Como cada nível pensa

**Júnior:** "Devolvi os campos que a tela pediu no formato JSON."

**Pleno:** "Desenhei o Response com o dev mobile ANTES de codar (contract-first). Garanti nulos tratados, enums traduzidos, nada sensível. Erro tem envelope padrão."

**Sênior:** "Esse contrato é um compromisso de anos. Cada campo tem justificativa? A estrutura aguenta a evolução prevista da tela (ex: paginação futura no extrato — já nasço com `nextCursor`?)? Como monitoro quais versões de app ainda usam o v1?"

## 🤖 Validando Response gerado por IA

- [ ] A IA copiou o ClientDTO e chamou de Response? (acoplamento disfarçado) 🟡
- [ ] Expôs campo interno/sensível? 🔴
- [ ] Estrutura reflete a TELA da história ou o retorno do MS? (a IA não viu a tela — **você** viu)
- [ ] Erro padronizado no envelope do time?
- [ ] Alterou contrato existente removendo/renomeando campo? 🔴 quebra apps na loja

## ✅ Checklist

- [ ] Contrato revisado com o time mobile antes de codar
- [ ] Nenhum campo sensível/interno exposto
- [ ] Evolução compatível (só adições) ou versionada
- [ ] Envelope de erro padrão aplicado
