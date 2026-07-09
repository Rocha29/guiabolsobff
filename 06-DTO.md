# 06 — DTO

## 🎯 O que é

DTO = **Data Transfer Object**. Um objeto **burro** (sem lógica) cuja única função é **carregar dados entre fronteiras**: entre o MS e o BFF, entre o BFF e o app.

No BFF, os DTOs formam as "alfândegas" do sistema: cada fronteira tem seu próprio formato, e nada atravessa sem ser traduzido.

## 🗺️ Os tipos de DTO no BFF (nomenclatura típica)

```mermaid
flowchart LR
    APP[📱 App] -- "Request<br/>(entrada do BFF)" --> BFF[🎯 BFF]
    BFF -- "Response<br/>(saída do BFF)" --> APP
    BFF -- "ClientRequest<br/>(enviado ao MS)" --> MS[⚙️ MS]
    MS -- "ClientDTO / ClientResponse<br/>(recebido do MS)" --> BFF
```

| Objeto | Direção | Dono do contrato | Exemplo |
|---|---|---|---|
| `PixRequest` | App → BFF | **Você** (BFF) | O que a tela envia |
| `PixResponse` | BFF → App | **Você** (BFF) | O que a tela mostra |
| `PixClientRequest` | BFF → MS | O **MS** | Espelho do que o MS espera |
| `PixClientDTO` | MS → BFF | O **MS** | Espelho do que o MS devolve |

**Por que não usar o mesmo objeto em tudo?** Porque aí qualquer mudança no MS quebra o app, e qualquer necessidade da tela contamina o MS. DTOs separados = camadas desacopladas = você conserta mudanças **num único lugar** (o Mapper).

## 💻 Exemplo real: buscar cliente

JSON que o **MS de Clientes** devolve (contrato dele):

```json
{
  "id": "c-123",
  "fullName": "ROBSON ROCHA",
  "documentNumber": "12345678900",
  "birthDate": "1990-05-10",
  "status": "ACTIVE",
  "internalScore": 738
}
```

**ClientDTO** (espelho fiel do MS — recebe o que ele manda):

```java
public record ClienteClientDTO(          // (1)
    String id,
    String fullName,                     // (2)
    String documentNumber,
    LocalDate birthDate,                 // (3)
    String status,
    Integer internalScore                // (4)
) {}
```

**Response** (o que a TELA precisa — contrato seu):

```java
public record ClienteResponse(
    String nome,                         // (5)
    String cpfMascarado,                 // (6)
    boolean ativo                        // (7)
) {}
```

**Linha por linha:**

1. `record` — imutável, `equals/hashCode/toString` de graça. Padrão moderno para DTO. (Em código legado você verá classe + Lombok `@Data`; o papel é o mesmo.)
2. Os nomes **devem bater com o JSON do MS** (`fullName`, não `nomeCompleto`). Se divergir, o Jackson não acha o campo e deixa `null` **sem dar erro** — o bug silencioso nº 1 de BFF. Alternativa: `@JsonProperty("fullName")` se quiser outro nome Java.
3. `LocalDate` para datas (o Jackson converte ISO-8601 automaticamente). Nunca `String` se você vai manipular a data.
4. `Integer` (wrapper) e não `int`: se o MS não mandar o campo, wrapper fica `null`; primitivo viraria `0` — e `score 0` é MUITO diferente de `score desconhecido`.
5. A tela fala português e só precisa do nome → o Response reflete a tela, não o MS.
6. `internalScore` **não vai** pro app (dado interno!) e o documento vai **mascarado** (`***.456.789-**`). O Response é também uma barreira de **segurança e privacidade**.
7. A tela só quer saber "ativo?"— o Mapper traduz `status == "ACTIVE"` → `boolean`. Lógica de apresentação mora no [Mapper](08-Mapper.md).

## 🧠 Regras de ouro de DTO

1. **DTO não tem lógica.** No máximo um método de conveniência trivial. Regra = MS; tradução = Mapper.
2. **Dinheiro = `BigDecimal`.** `double` tem erro de ponto flutuante (`0.1 + 0.2 != 0.3`). Em banco, isso é incidente.
3. **Response nunca expõe campo interno** (score, flags de fraude, ids de infraestrutura).
4. **Campos que podem faltar = wrapper/objeto**, nunca primitivo.
5. **Um DTO por fronteira.** Reutilizar `ClientDTO` como `Response` "porque é igual" — hoje é igual; na primeira mudança do MS, o app quebra junto.

## 👨‍💻 Como cada nível pensa

**Júnior:** "Copiei os campos do JSON do MS pro record e funcionou."

**Pleno:** "Validei o contrato real no Insomnia antes de criar o ClientDTO. Separei ClientDTO de Response. Escolhi tipos certos (BigDecimal, LocalDate, wrappers). Mascarei dados sensíveis no Response."

**Sênior:** "Esse contrato de Response vai viver anos em apps na loja — cada campo que eu expor é um compromisso. O que é opcional vs garantido? Como o app se comporta com campo novo (deve ignorar) e com campo removido (nunca remover, deprecar)? O payload está enxuto pra rede móvel?"

## 🤖 Validando DTOs gerados por IA

- [ ] Os nomes dos campos batem com o JSON **real** do MS? (A IA chuta nomes! Confirme no Insomnia) 🔴
- [ ] Dinheiro como `BigDecimal`? (IA adora `double`) 🔴
- [ ] IA reutilizou o mesmo objeto nas duas fronteiras? 🟡
- [ ] Response expõe campo sensível/interno? 🔴
- [ ] Tipos de data corretos (`LocalDate`/`OffsetDateTime` vs `String`)?

## ✅ Checklist

- [ ] Contrato do MS confirmado com chamada real (não com a doc)
- [ ] ClientDTO espelha o MS; Response espelha a tela
- [ ] Sem `double` para dinheiro; sem primitivo para campo opcional
- [ ] Nada sensível no Response
