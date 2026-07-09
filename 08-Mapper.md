# 08 — Mapper

## 🎯 O que é

O Mapper é o **tradutor oficial** entre os contratos: pega os `ClientDTO`s (mundo dos MS) e produz o `Response` (mundo da tela). Toda transformação de dado no BFF mora aqui — em UM lugar, testável e visível.

```mermaid
flowchart LR
    A[ClienteClientDTO<br/>SaldoClientDTO<br/>LancamentoClientDTO] --> M[🎯 Mapper] --> B[HomeResponse]
```

**Por que uma classe separada?** Porque quando o MS mudar um campo (e vai mudar), você conserta **um arquivo**. E porque transformação com regra sutil (mascarar CPF, traduzir enum, tratar null) merece teste unitário próprio.

## 💻 Exemplo real: mapper da Home (manual)

```java
@Component                                                          // (1)
public class HomeMapper {

    public HomeResponse toHomeResponse(ClienteClientDTO cliente,
                                       SaldoClientDTO saldo,
                                       List<LancamentoClientDTO> extrato) {
        return new HomeResponse(
            primeiroNome(cliente.fullName()),                       // (2)
            saldo.saldoDisponivel(),                                // (3)
            mapLancamentos(extrato)                                 // (4)
        );
    }

    private String primeiroNome(String fullName) {
        if (fullName == null || fullName.isBlank()) return "";      // (5)
        return capitalizar(fullName.split(" ")[0]);
    }

    private List<LancamentoResponse> mapLancamentos(List<LancamentoClientDTO> extrato) {
        if (extrato == null) return List.of();                      // (6)
        return extrato.stream()
                .map(this::toLancamento)
                .toList();
    }

    private LancamentoResponse toLancamento(LancamentoClientDTO dto) {
        return new LancamentoResponse(
            dto.id(),
            dto.description(),
            dto.amount(),
            "CREDIT".equals(dto.type())                             // (7)
                ? TipoLancamento.ENTRADA
                : TipoLancamento.SAIDA
        );
    }
}
```

**Linha por linha:**

1. `@Component` — bean do Spring, injetável no Service. Mapper **não** chama client, **não** loga negócio, **não** lança exceção de domínio. Só transforma.
2. Regra de apresentação: a tela mostra "Olá, Robson", não "Olá, ROBSON ROCHA DA SILVA". Isso é lógica de Mapper.
3. Repasse direto — nem tudo precisa de transformação.
4. Delegação para métodos pequenos e nomeados: mapper legível é mapper revisável.
5. **Programação defensiva:** o MS *promete* mandar o nome, mas o Mapper não confia. `null` do MS não pode virar NPE no BFF.
6. Lista `null` → lista vazia. **Contrato defensivo com o mobile:** app itera lista vazia numa boa; `null` crasha.
7. Tradução de enum: `"CREDIT".equals(dto.type())` (constante primeiro = null-safe). Valor desconhecido cai em SAIDA — decisão consciente; alternativa: logar warn.

## 🤖 E o MapStruct?

Para mapeamentos grandes e mecânicos, o time pode usar **MapStruct** (gera a implementação em compile-time):

```java
@Mapper(componentModel = "spring")
public interface ExtratoMapper {

    @Mapping(target = "descricao", source = "description")
    @Mapping(target = "valor", source = "amount")
    @Mapping(target = "tipo", expression = "java(mapTipo(dto.type()))")
    LancamentoResponse toResponse(LancamentoClientDTO dto);

    default TipoLancamento mapTipo(String type) {
        return "CREDIT".equals(type) ? TipoLancamento.ENTRADA : TipoLancamento.SAIDA;
    }
}
```

- **Vantagem:** menos código repetitivo, erro de compilação se o campo sumir.
- **Perigo:** MapStruct mapeia campos de mesmo nome **automaticamente e em silêncio** — inclusive os que você NÃO queria expor. Configure `unmappedTargetPolicy = ReportingPolicy.ERROR` para o build quebrar em campo esquecido.
- Como ver o que ele gerou: `target/generated-sources/annotations/` — o código está lá, legível. **Leia ao menos uma vez.**

## 🔍 Como debugar mapper

- Campo `null` no app? Breakpoint no mapper: o `null` **entrou** (problema no MS/ClientDTO) ou **nasceu** aqui (bug seu)?
- Mapper é código puro sem Spring → o teste unitário roda em milissegundos. Debugar pelo teste é mais rápido que subir a aplicação.

```java
@Test
void deveConverterCreditEmEntrada() {
    var dto = new LancamentoClientDTO("l-1", "CREDIT", new BigDecimal("10.00"), "TED");
    var response = mapper.toLancamento(dto);
    assertEquals(TipoLancamento.ENTRADA, response.tipo());
}

@Test
void deveDevolverListaVaziaQuandoExtratoForNull() {
    assertTrue(mapper.mapLancamentos(null).isEmpty());
}
```

Seu instinto de QA manda aqui: null, lista vazia, enum desconhecido, string em branco — os casos de borda do mapper são os bugs de produção de amanhã.

## 👨‍💻 Como cada nível pensa

**Júnior:** "Copiei campo por campo do DTO pro Response."

**Pleno:** "Tratei null em todos os campos que o MS pode omitir. Traduzi enums explicitamente. Escrevi testes de borda. Nenhuma chamada externa dentro do mapper."

**Sênior:** "O mapper é a materialização do contrato — cada decisão aqui (default de enum desconhecido, lista vazia vs null, máscara de documento) é uma decisão de produto/segurança e deve estar testada e documentada. Se o time usa MapStruct, o build quebra em campo não mapeado."

## 🤖 Validando Mapper gerado por IA

- [ ] Trata null/lista vazia? (IA costuma assumir mundo perfeito) 🔴
- [ ] Mapeou campo sensível sem querer? (especialmente com MapStruct automático) 🔴
- [ ] Enum desconhecido tem comportamento definido?
- [ ] Colocou chamada a client ou regra de negócio dentro do mapper? 🔴
- [ ] Testes de borda vieram junto?

## ✅ Checklist

- [ ] Toda transformação centralizada no Mapper (nada de `.split()` solto no Service)
- [ ] Null-safety em todo campo vindo do MS
- [ ] Testes unitários: feliz + null + vazio + enum desconhecido
