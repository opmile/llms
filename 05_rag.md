# RAG

Modelos grandes (LLMs) **sabem muita coisa**, mas eles sabem apenas o que estava nos dados durante o treinamento.
Se você quer que o modelo:

* Use **informações específicas da sua empresa**
* Consulte **documentos internos**
* Responda sobre algo muito novo (lançado ontem)
* Ou dê respostas que **precisam estar corretas e atualizadas**

Ele não consegue confiar apenas na “memória” dele.

Aí entra o **RAG**: *Retrieval-Augmented Generation*.

---

### O que é RAG (em português direto)

**RAG é uma técnica onde, antes do modelo responder, ele faz uma busca inteligente por informações relevantes e usa essas informações como parte da resposta.**

Em vez de perguntar ao modelo sozinho, você pergunta assim:

> “Ei modelo, procure primeiro algo que faça sentido nesse banco de conhecimento, leia, e só depois responda.”

É como se o modelo tivesse aprendido a dizer:
“Calma, deixa eu conferir isso antes de falar.”

---

### O fluxo interno (visualize a sequência)

```
[Entrada do usuário]
        ↓
  Geração de Embeddings (transforma o texto em vetor)
        ↓
    Busca por vetores similares (Retrieval)
        ↓
   Retorna trechos relevantes (Contexto)
        ↓
 Modelo recebe: Pergunta + Contexto recuperado
        ↓
         Geração da resposta
```

Ou seja:

* **Ele não “lembra”**.
* **Ele busca**.

---

### De onde ele busca?

De um tipo especial de banco de dados chamado **Banco Vetorial (Vector Store)**.

### Por que um banco vetorial?

Porque lembrar significado exige **distância** entre ideias, não igualdade de letras.

Um banco vetorial armazena assim:

| Texto                        | Embedding (vetor)      |
| ---------------------------- | ---------------------- |
| "Contrato da empresa X"      | [0.12, -0.44, 0.88, …] |
| "Política interna de férias" | [0.55, 0.21, -0.17, …] |

Quando você faz uma pergunta:

```
"Qual é a regra de férias para estagiários?"
```

A pergunta também vira um vetor.

E o banco responde:

> “Os trechos mais próximos desse significado são esses aqui.”

Não importa se você usou palavras diferentes das do documento.

---

### Quando RAG faz sentido

Use RAG quando:

* Você quer que o modelo **fale com precisão sobre um domínio específico**.
* A informação é **atualizável** (não quer re-treinar modelo toda hora).
* Você precisa **respostas verificáveis** (com fonte anexa).
* A pergunta depende de **contexto externo**, não só de linguagem.

Exemplos:

* FAQ de empresa
* Documentação de software
* Base de conhecimento de suporte
* Regras internas
* Jurisprudência e decisões legais
* Medicina baseada em protocolo

---

### Quando **não** vale a pena usar RAG

* Quando a pergunta é genérica e o modelo já sabe sozinho.
* Quando você não tem uma base de conteúdo boa.
* Quando a precisão não importa muito.

---

Sem RAG:

> O modelo tenta lembrar.

Com RAG:

> O modelo pesquisa antes de responder.

---

## `PostgreSQL` + `pgvector`

Dá pra conectar o mundo Java/Spring com vetores, mas não do jeito “Spring Data JPA + PostgreSQL puro” sem ajustes. A questão é a seguinte:

PostgreSQL **não nasceu vetorial**, mas ele ganha essa habilidade quando você adiciona a extensão **pgvector**.

Então o cenário fica assim:

* **Sem pgvector** → PostgreSQL não sabe calcular “proximidade semântica” (similaridade de vetores).
* **Com pgvector** → PostgreSQL passa a armazenar vetores e buscar por *similaridade* (cosine, L2, dot).

A partir daí, sim, você pode integrar à sua aplicação Java.

---

### Como fica a arquitetura

Você continua usando Spring, mas com alguns cuidados:

1. **Instale pgvector** no seu PostgreSQL.

   ```sql
   CREATE EXTENSION IF NOT EXISTS vector;
   ```

2. Crie uma coluna do tipo `vector`:

   ```sql
   ALTER TABLE documentos ADD COLUMN embedding vector(1536);
   ```

   (1536 é só exemplo, depende do modelo de embeddings que você usar)

3. Ao inserir:

   * Você envia o embedding como array de floats.

4. Para buscar:

   * Você faz uma query com operador de similaridade.
     Exemplo:

     ```
     SELECT *
     FROM documentos
     ORDER BY embedding <-> :embeddingQuery
     LIMIT 5;
     ```

     (`<->` é o operador de distância)

---

### Integrando com Spring

Você não usa **Spring Data JPA** puro de forma confortável, porque ele não entende vetor nativo.
Mas você pode:

* Usar **Spring Data JDBC**
* Ou usar **Spring Data JPA**, mas mapeando a coluna como `float[]` e usando queries nativas.
* Ou usar **JOOQ** (fica mais elegante quando envolve esse tipo de operação).
* Ou usar bibliotecas como **LangChain4j**, que já têm integração com pgvector.

Então, sim, dá:

```
Spring Boot
   + LangChain4J
   + PostgreSQL
   + pgvector
```

Essa é uma stack bem limpa para RAG.

---

### Quando *não* vale usar PostgreSQL + pgvector

Se o seu volume de dados cresce muito (ex.: mais de milhões de embeddings) ou se você precisa latência muito baixa, bancos vetoriais especializados se tornam melhores. Aí entram:

* Qdrant
* Weaviate
* Pinecone (cloud)
* Milvus

Mas isso só faz sentido quando o projeto realmente escala.

---

### Resumindo de forma direta

* **Sim**, é possível usar banco vetorial com Java e Spring.
* **Sim**, pode ser no PostgreSQL.
* **Mas**: você precisa da extensão **pgvector**.
* E normalmente vai usar **queries nativas ou JDBC**, não JPA puro.

---

## Diferenciando Consulta Literal de Vetorial

Vamos colocar as duas realidades lado a lado, para o contraste ficar nítido.
Quero que você enxergue que **a estrutura geral da aplicação não muda** — o que muda é **o que você armazena** e **como você consulta**.

Você já sabe fazer algo assim:

```
Spring Boot
→ Controllers
→ Services
→ Repositories
→ PostgreSQL
```

Isso continua **igual**.

A diferença é:
Antes você salvava **dados literais** (nome, idade, descrição, etc).
Agora você também salva **significado** (representado como vetores).

---

## Onde o mundo se separa

### 1) Antes (REST tradicional)

Você armazena texto como texto:

| id | texto                           |
| -- | ------------------------------- |
| 1  | "Política de férias da empresa" |

E consulta por igualdade ou cláusulas de LIKE:

```sql
SELECT * FROM documentos WHERE texto ILIKE '%férias%';
```

Isso é **busca literal**.

Se o usuário escrever “folga”, já era.
Você não encontra.

---

### 2) Agora (RAG com Embeddings + pgvector)

Você armazena:

| id | texto                           | embedding (vector)       |
| -- | ------------------------------- | ------------------------ |
| 1  | "Política de férias da empresa" | [0.12, -0.44, 0.88, ...] |

Esse vetor **representa o significado** do texto.

Quando o usuário pergunta:

```
"Como funciona a folga dos funcionários?"
```

Você transforma a pergunta em embedding também:

```
perguntaEmbedding → [0.10, -0.40, 0.81, ...]
```

E consulta **por similaridade semântica**:

```sql
SELECT *
FROM documentos
ORDER BY embedding <-> :perguntaEmbedding
LIMIT 3;
```

Esse operador `<->` calcula “quão próximo em significado é”,
não “se a palavra é igual”.

Ou seja:
Você não busca por “férias”.
Você busca por “qual documento expressa ideia parecida com a pergunta”.

Esse é o núcleo da diferença.

---

### E onde isso entra no Spring?

No código, a parte visualmente nova é muito pequena.

#### Antes: Repositório tradicional

```java
public interface DocumentoRepository extends JpaRepository<Documento, Long> {
    List<Documento> findByTextoContainingIgnoreCase(String termo);
}
```

#### Agora: Você adiciona uma consulta nativa para similaridade

```java
@Query(value = "SELECT * FROM documentos ORDER BY embedding <-> :vector LIMIT 5", nativeQuery = true)
List<Documento> findSimilar(@Param("vector") float[] vector);
```

Só isso.
Essa é a **diferença prática**.

O resto da aplicação continua a mesma estrutura.

---

### Então onde entra o LangChain4j?

Ele só faz as duas coisas que seriam chatas à mão:

1. **Gerar embeddings** (converter texto → vetor)
2. **Chamar o modelo** (OpenAI, Claude, local, etc)

Seu código passa a ter um serviço como:

```java
float[] embedding = embeddingModel.embed("Política de férias da empresa");
documentoRepository.save(new Documento("Política...", embedding));
```

E depois:

```java
float[] embeddingPergunta = embeddingModel.embed(pergunta);
List<Documento> contexto = documentoRepository.findSimilar(embeddingPergunta);
String resposta = llm.generate(pergunta, contexto);
```

---

| REST comum                      | RAG                                                  |
| ------------------------------- | ---------------------------------------------------- |
| Armazena texto literal          | Armazena texto + significado (vetor)                 |
| Busca por palavra               | Busca por similaridade                               |
| O modelo responde sozinho       | O modelo responde *apoiado* por contexto real        |
| Erra fácil em temas específicos | Começa a acertar melhor                              |
| Cresce lento                    | Fica cada vez mais inteligente conforme base aumenta |

---

## Prática

Entendo que você quer ver isso “de ponta a ponta”, mas sem enfeite.
Vou te mostrar o caminho **exato**, em ordem, igual você faria na vida real.

Nada aqui é conceitual — é o *como fazer*.

---

## 1) Habilitar `pgvector` no PostgreSQL

Entre no banco via `psql`:

```
psql -U seu_usuario -d seu_banco
```

Execute:

```
CREATE EXTENSION IF NOT EXISTS vector;
```

Confirme:

```
\dx
```

Se `vector` aparecer na lista, está ok.

---

## 2) Criar a tabela para guardar documentos + embeddings

```sql
CREATE TABLE documentos (
    id SERIAL PRIMARY KEY,
    texto TEXT NOT NULL,
    embedding vector(1536) -- tamanho depende do modelo que gerar embeddings
);
```

> 1536 é o tamanho do embedding do modelo `text-embedding-ada-002` (OpenAI).
> Se usar outro modelo, ajusta.

---

## 3) Dependências (Maven)

No `pom.xml`, você precisa:

```xml
<dependency>
  <groupId>dev.langchain4j</groupId>
  <artifactId>langchain4j</artifactId>
  <version>0.26.0</version>
</dependency>

<dependency>
  <groupId>dev.langchain4j</groupId>
  <artifactId>langchain4j-openai</artifactId>
  <version>0.26.0</version>
</dependency>
```

E claro, o driver do Postgres + Spring Data.

---

## 4) Entidade Java

```java
@Entity
@Table(name = "documentos")
public class Documento {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String texto;

    // Não tente mapear como @Column(columnDefinition="vector")
    // JPA não entende. Trate como array e use query nativa.
    @Transient
    private float[] embedding;

    // Getters/Setters
}
```

`@Transient` é usada para dizer ao JPA: **“não tente salvar esse campo no banco.”**

No contexto do nosso caso, o campo `embedding` não deve ser tratado como uma coluna normal quando o JPA for mapear a tabela. O valor do embedding vem de outro processo (ex.: chamado do modelo), ou é armazenado de forma especial (ex.: vetor no pgvector). Então:

* Sem `@Transient`: o JPA tentaria gerar uma coluna tipo `byte[]` ou `text` e daria conflito.
* Com `@Transient`: esse campo fica fora do mapeamento JPA tradicional e você controla manualmente como ele é persistido/consultado (via SQL nativo, funções, repositório custom, etc.).

É basicamente um aviso:
**“Esse campo existe na classe, mas não é um atributo da tabela”**.

---

## 5) Repository com consulta por similaridade

```java
public interface DocumentoRepository extends JpaRepository<Documento, Long> {

    @Query(value = """
        SELECT id, texto
        FROM documentos
        ORDER BY embedding <-> :vector
        LIMIT 5
        """, nativeQuery = true)
    List<Map<String, Object>> findSimilar(@Param("vector") float[] vector);
}
```

Você só precisou de `JdbcTemplate` porque o **Spring Data JPA ainda não entende nativamente colunas `vector`**.
Pra inserir e consultar embeddings com JPA puro, ficaria quebrado, então o `JdbcTemplate` entra como atalho direto pro SQL.

Mas você tem alternativas sem usar ele:

1. **Hibernate Types + pgvector** (existe uma lib que dá suporte a `vector` como tipo customizado)
2. **Spring AI VectorStore** (abstrai completamente a persistência)
3. **Usar repositório nativo com `@Query`** + converter manualmente no service.

`JdbcTemplate` só está aí como o jeito **mais simples e direto**.

---

## 6) Gerando embeddings no Java (LangChain4j)

```java
import dev.langchain4j.model.embedding.Embedder;
import dev.langchain4j.model.openai.OpenAiEmbeddingModel;

@Service
public class EmbeddingService {

    private final Embedder embedder = new OpenAiEmbeddingModel("SUA_OPENAI_KEY");

    public float[] embed(String texto) {
        return embedder.embed(texto).content();
    }
}
```

---

## 7) Inserindo documento com embedding

```java
@Service
public class DocumentoService {

    private final DocumentoRepository repo;
    private final EmbeddingService embeddingService;
    private final JdbcTemplate jdbcTemplate;

    public DocumentoService(DocumentoRepository repo, EmbeddingService embeddingService, JdbcTemplate jdbcTemplate) {
        this.repo = repo;
        this.embeddingService = embeddingService;
        this.jdbcTemplate = jdbcTemplate;
    }

    public void salvar(String texto) {
        float[] embedding = embeddingService.embed(texto);

        jdbcTemplate.update(
            "INSERT INTO documentos (texto, embedding) VALUES (?, ?)",
            texto,
            embedding
        );
    }
}
```

---

## 8) Consultando documentos semelhantes

```java
@Service
public class BuscaSemanticaService {

    private final DocumentoRepository repo;
    private final EmbeddingService embeddingService;

    public BuscaSemanticaService(DocumentoRepository repo, EmbeddingService embeddingService) {
        this.repo = repo;
        this.embeddingService = embeddingService;
    }

    public List<Map<String, Object>> buscar(String pergunta) {
        float[] embeddingPergunta = embeddingService.embed(pergunta);
        return repo.findSimilar(embeddingPergunta);
    }
}
```

---

## 9) Controller simples

```java
@RestController
@RequestMapping("/docs")
public class DocumentoController {

    private final DocumentoService documentoService;
    private final BuscaSemanticaService buscaService;

    public DocumentoController(DocumentoService documentoService, BuscaSemanticaService buscaService) {
        this.documentoService = documentoService;
        this.buscaService = buscaService;
    }

    @PostMapping
    public void salvar(@RequestBody String texto) {
        documentoService.salvar(texto);
    }

    @GetMapping("/buscar")
    public List<Map<String, Object>> buscar(@RequestParam String q) {
        return buscaService.buscar(q);
    }
}
```

---

Você agora tem:

* Um **repositório de conhecimento semântico**
* Capaz de **buscar por significado** (não por palavra)
* Usando:

  * Java + Spring Boot (nada novo para você estruturalmente)
  * PostgreSQL com pgvector (memória semântica)
  * LangChain4j (ponte com modelos)

Você não adicionou complexidade.
Você adicionou **inteligência**.

---





