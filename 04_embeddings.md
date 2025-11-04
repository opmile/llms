# Embeddings

Quando falamos em **embeddings**, estamos falando de pegar algo que não é numérico (como palavras, frases, imagens, código…) e **transformar em números**.
Mas não é qualquer número jogado. É um conjunto de números que **representa significado**.

Pensa que cada palavra vira um ponto num **espaço multidimensional** — um lugar onde significados se organizam por proximidade.

---

### Metáfora 1: Mapa de cidades, mas para significados

Imagina um mapa do Brasil.

* Cidades próximas geralmente têm culturas parecidas.
* Cidades muito distantes costumam ser diferentes.

Agora troca “cidades” por **palavras**.

Se você coloca palavras num mapa invisível:

* “cachorro” fica perto de “gato”.
* “avião” fica longe de “cachorro”.
* “printar” fica perto de “codar”, porque compartilham contexto entre devs.

Esse mapa é o **espaço de embeddings**.

Cada palavra vira um **vetor**:
um conjunto de números que é, essencialmente, a **coordenada** dessa palavra no mapa.

---

### Metáfora 2: Cada palavra ganha um endereço

Um vetor é tipo um endereço:

```
cachorro -> [0.22, -0.13, 0.77, 0.05, ...]
gato     -> [0.20, -0.18, 0.80, 0.04, ...]
avião    -> [0.91,  0.14, -0.30, 0.50, ...]
```

Quando dois vetores ficam **próximos**, significa:

> “Essas palavras significam coisas relacionadas.”

Quando ficam **distantes**:

> “Essas palavras têm significados bem diferentes.”

---

### Por que isso é útil?

Computador **não entende letras**, ele entende **números**.
Se eu disser:

```
C-A-C-H-O-R-R-O
```

isso é só símbolo.
Mas se eu transformo isso em um vetor, agora o computador consegue:

* Calcular **similaridade** (quem é parecido com quem).
* Fazer **busca semântica** (encontrar conteúdo pelo sentido, não só pela palavra exata).
* Permitir **RAG** buscar trechos relevantes por significado.
* Permitir que modelos “raciocinem” comparando ideias.

Sem embeddings, o modelo só decoraria texto.
Com embeddings, ele começa a **perceber relações**.

---

### Metáfora 3: Biblioteca organizada por vibe, não por ordem alfabética

Imagine uma biblioteca onde os livros não estão ordenados por título, mas por **clima**:

* Livros poéticos e suaves juntos.
* Suspense perto de thriller.
* Romance leve longe de teoria dos jogos.

Se você quer algo “parecido” com um livro específico, você olha **ao redor** na estante.

Isso é o que embeddings permitem fazer com texto e conhecimento.
Você não busca por palavras;
você busca por **significado**.

---

### Em uma frase só:

**Embeddings** são maneiras de transformar palavras em números de forma que palavras com significados próximos fiquem próximas também no espaço matemático.
Isso permite que o computador **compare sentido**, não só texto.

---

Quando você compara textos **por palavras exatas**, o computador olha para a escrita literal.
Se uma frase usa “cachorro” e a outra usa “cão”, ele não percebe que é a mesma ideia.
É como procurar um livro só pelo título.

Quando você compara textos usando **embeddings**, o computador compara **significados**.
Ele transforma cada palavra ou frase em coordenadas num espaço onde coisas parecidas ficam próximas.
Então “cachorro”, “cão” e “animal de estimação” acabam na mesma vizinhança, mesmo escritos diferente.

Em outras palavras:

* **Por palavras** → o computador pergunta: “As letras são iguais?”
* **Por embeddings** → o computador pergunta: “A ideia é a mesma?”
