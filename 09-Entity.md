# 09 — Entity

## 🎯 O que é

Entity é a classe que representa uma **tabela do banco de dados**, geralmente com JPA/Hibernate:

```java
@Entity
@Table(name = "conta")
public class ContaEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;                                  // coluna id (PK)

    @Column(name = "cliente_id", nullable = false)
    private String clienteId;                         // coluna cliente_id

    @Column(name = "saldo", precision = 15, scale = 2)
    private BigDecimal saldo;                         // NUMERIC(15,2)

    @Version
    private Long version;                             // lock otimista
}
```

- `@Entity`/`@Table` — mapeia a classe para a tabela.
- `@Id` + `@GeneratedValue` — chave primária gerada pelo banco.
- `@Column(precision = 15, scale = 2)` — dinheiro no banco é `NUMERIC`, nunca float.
- `@Version` — **lock otimista**: dois updates simultâneos no mesmo registro → o segundo falha em vez de sobrescrever silenciosamente. Em conta bancária, isso evita perder dinheiro.

## ⚠️ A regra mais importante deste capítulo

> **No BFF, você (quase) nunca deve ver uma Entity.**

Quem tem Entity é o **microsserviço**, porque é ele que tem banco. O BFF não tem banco de domínio, então:

```mermaid
flowchart LR
    subgraph MS [⚙️ Microsserviço]
        E[Entity] --> R[Repository] --> DTOms[DTO do MS]
    end
    subgraph BFF [🎯 BFF]
        CD[ClientDTO] --> MP[Mapper] --> RS[Response]
    end
    DTOms -- HTTP/JSON --> CD
```

Se você encontrar num BFF: `@Entity`, `JpaRepository`, `spring-boot-starter-data-jpa` no `pom.xml`, string de conexão de banco de domínio no yml → 🚩 **questione no code review**. Ou é legado a ser explicado, ou alguém (humano ou IA) copiou arquitetura de tutorial CRUD.

**Exceção aceitável:** cache/estado técnico do próprio BFF (ex: Redis para cachear nome do cliente). Mesmo assim: cache, não domínio.

## 🧠 Por que entender Entity mesmo trabalhando no BFF?

1. **Debug de ponta a ponta:** o bug pode estar na query do MS. Saber ler a Entity/Repository do MS te deixa autônomo pra investigar (e abrir bug certeiro pro time do MS — seu forte de QA).
2. **Entender o dado na origem:** "de onde vem o campo `saldoBloqueado`?" — a resposta final está na Entity/tabela do MS.
3. **Seu futuro:** como back-end, cedo ou tarde você vai trabalhar num MS. Entity, Repository e transação serão seu dia a dia.

### O lado do MS em 30 segundos (para você ler o código deles)

```java
public interface ContaRepository extends JpaRepository<ContaEntity, Long> {
    Optional<ContaEntity> findByClienteId(String clienteId);   // vira SELECT ... WHERE cliente_id = ?
}

@Service
public class SaldoService {
    @Transactional(readOnly = true)                            // transação de leitura
    public SaldoDTO obterSaldo(String clienteId) {
        return repo.findByClienteId(clienteId)
                   .map(SaldoDTO::from)                        // Entity NUNCA sai crua — vira DTO
                   .orElseThrow(ContaNaoEncontradaException::new);  // ele devolve 404
    }
}
```

- `findByClienteId` — o Spring Data gera o SQL pelo **nome do método**. Sim, é mágico; sim, funciona.
- `@Transactional` — abre/fecha transação. Em escrita, se algo lançar exceção, dá **rollback** de tudo.
- Entity → DTO antes de sair do MS: Entity exposta em JSON vaza schema do banco e causa problemas de lazy loading. Boa prática universal.

## 👨‍💻 Como cada nível pensa

**Júnior:** "Entity é a classe do banco. No meu BFF não tem, então sigo em frente."

**Pleno:** "Quando o dado vem errado do MS, abro o repositório do MS, acho a Entity e a query, e descubro se o problema é dado sujo no banco, query errada ou mapeamento. Meu bug report vai com a causa raiz."

**Sênior:** "Entendo o modelo de dados dos domínios que consumo: cardinalidades, índices, o que é caro de consultar. Isso muda como desenho o BFF — ex: não vou pedir extrato de 5 anos numa chamada se sei que a tabela tem bilhões de linhas sem índice por data."

## 🤖 Validando código de IA neste tema

- [ ] A IA adicionou JPA/Entity/Repository **no BFF**? 🔴 — quase sempre ela copiou padrão de tutorial CRUD. Remova e use FeignClient.
- [ ] A IA sugeriu o BFF ler o banco do MS "pra ganhar performance"? 🔴 — quebra o isolamento de domínio. A resposta certa é: endpoint novo no MS ou cache no BFF.
- [ ] Se você estiver mexendo num MS: dinheiro com `precision/scale`? `@Version` onde há concorrência? Entity nunca serializada direto?

## ✅ Checklist

- [ ] Sei explicar por que o BFF não tem Entity
- [ ] Sei ler Entity + Repository de um MS para investigar bug
- [ ] Sei reconhecer o 🚩 de JPA aparecendo num PR de BFF
