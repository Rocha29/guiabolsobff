# 02 — Fluxo da Requisição

## 🎯 O que é

É a **vida completa de uma requisição**: do dedo do usuário na tela até o banco de dados — e a volta. Entender esse fluxo é o que te permite responder a pergunta mais importante do dia a dia:

> **"Onde exatamente essa requisição quebrou?"**

## 🗺️ O fluxo completo (exemplo real: buscar saldo)

```mermaid
sequenceDiagram
    autonumber
    participant U as 👤 Usuário
    participant App as 📱 App
    participant GW as 🚪 Gateway
    participant C as Controller (BFF)
    participant S as Service (BFF)
    participant F as FeignClient (BFF)
    participant MS as ⚙️ MS Contas
    participant DB as 🗄️ Banco

    U->>App: toca em "Ver saldo"
    App->>GW: GET /bff/v1/contas/saldo<br/>Authorization: Bearer eyJ...
    GW->>GW: valida token, injeta x-customer-id
    GW->>C: GET /v1/contas/saldo
    C->>C: valida headers/params (@Valid)
    C->>S: buscarSaldo(customerId)
    S->>F: contasClient.obterSaldo(customerId)
    F->>MS: GET /contas/{id}/saldo (HTTP interno)
    MS->>DB: SELECT saldo FROM conta WHERE cliente_id = ?
    DB-->>MS: 1234.56
    MS-->>F: 200 {"saldoDisponivel": 1234.56, "saldoBloqueado": 0.0}
    F-->>S: SaldoClientDTO
    S->>S: mapper.toResponse(dto)
    S-->>C: SaldoResponse
    C-->>GW: 200 {"saldo": "1234.56"}
    GW-->>App: 200
    App->>U: exibe "R$ 1.234,56"
```

## 🧠 O que acontece em cada passo (por trás dos panos)

| Passo | O que acontece | Onde quebra tipicamente |
|---|---|---|
| App → Gateway | HTTPS, token no header | 401 (token expirado), timeout de rede móvel |
| Gateway → BFF | Roteamento por path, injeção de headers | 404 (rota não cadastrada no gateway), 403 |
| Controller | Spring desserializa JSON → objeto, Bean Validation roda | 400 (JSON inválido, campo obrigatório faltando) |
| Service | Orquestra chamadas, aplica mapeamento | NullPointerException, lógica errada |
| FeignClient | Serializa request, abre conexão HTTP com o MS | FeignException, timeout, 503 (MS fora) |
| MS | Regra de negócio + query | 422 (regra violada), 500 (bug no MS) |
| Banco | Executa SQL | Lock, query lenta, dado inconsistente |
| Volta | Cada camada traduz a resposta | Erro de serialização, mapper com campo nulo |

**Dica de ouro (do seu lado QA):** quando um bug chega, a primeira pergunta é *"em qual dessas linhas da tabela ele mora?"*. O status HTTP + o log com correlation-id te dizem isso em minutos. Veja [13 - Debug](13-Debug.md) e [14 - Logs](14-Logs.md).

## 📦 A transformação dos dados ao longo do caminho

O mesmo "saldo" muda de forma 4 vezes:

```mermaid
flowchart LR
    A["Banco<br/>coluna: saldo NUMERIC"] --> B["MS<br/>SaldoEntity → SaldoDTO<br/>{saldoDisponivel, saldoBloqueado}"]
    B --> C["BFF (entrada)<br/>SaldoClientDTO<br/>espelho do contrato do MS"]
    C --> D["BFF (saída)<br/>SaldoResponse<br/>{saldo} — só o que a tela usa"]
    D --> E["App<br/>R$ 1.234,56 na tela"]
```

Por que tanta transformação? **Isolamento de contrato.** Se o MS renomear `saldoDisponivel` para `available`, você conserta só o Mapper do BFF — o app nem fica sabendo.

## 👨‍💻 Como cada nível pensa

**Júnior:** "A requisição entra no Controller, vai pro Service, chama o Feign e volta." (Correto! Esse é o mapa mínimo.)

**Pleno:** "Antes do meu Controller ainda tem gateway, filtros e interceptors. Depois do meu Feign tem load balancer, o MS e o banco. Se o erro é 401, provavelmente nem chegou no meu código. Se é FeignException, meu código chegou até o client — o problema está pra frente."

**Sênior:** "Cada salto de rede é um ponto de falha com latência e possibilidade de retry. Quantos milissegundos cada hop adiciona? Onde tem timeout configurado e quais são os valores? Se o MS demorar 30s, o app espera 30s ou o BFF corta antes? O retry do Feign pode duplicar um PIX?" (⚠️ retry em operação não-idempotente é um clássico!)

## 🔍 Como debugar o fluxo

1. **Pegue o correlation-id** da requisição (header `x-correlation-id` ou similar).
2. **Busque nos logs do BFF**: chegou no Controller? O Service logou a chamada ao MS?
3. **Olhe o status que o Feign recebeu**: o log da FeignException mostra o status e o body do MS.
4. **Se necessário, busque o mesmo correlation-id nos logs do MS.**
5. Reproduza no Insomnia chamando **direto o BFF** (pula gateway) e depois **direto o MS** (pula BFF) — isolar a camada é 80% do debug.

## 🤖 Validando o fluxo em código de IA

- A IA respeitou a ordem Controller → Service → Client, ou pulou camada (Controller chamando Feign direto)? 🔴
- Ela criou a transformação de contrato (ClientDTO → Response) ou passou o DTO do MS cru pro front? 🟡
- Ela propagou os headers obrigatórios (correlation-id, authorization) na chamada Feign? 🔴 se não

## ✅ Checklist do capítulo

- [ ] Sei listar todas as camadas que uma requisição atravessa
- [ ] Dado um status HTTP, sei estimar em qual camada o erro nasceu
- [ ] Sei explicar por que o dado muda de forma (Entity → DTO → Response)
- [ ] Sei isolar camadas testando com Insomnia (direto no BFF, direto no MS)
