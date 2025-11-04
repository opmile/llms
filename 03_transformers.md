# Transformers

Imagine que você tem uma frase:
“Ela colocou o livro na mesa porque estava cansada.”

Agora, tem um detalhe: **“estava cansada”** se refere a **“ela”**, não ao **livro**.
Nós percebemos isso naturalmente. Um computador, não.

O que o *Transformer* faz é tentar **reconstruir essas relações internas** da frase.
E o mecanismo que permite isso se chama **Atenção**.

---

### Visualizando a Atenção

Pense na frase escrita assim:

```
Ela   colocou   o   livro   na   mesa   porque   estava   cansada
```

Agora, imagine que cada palavra pode **apontar** para outras palavras que são importantes para entender seu sentido.
Como fios ligando pontos.

Por exemplo, quando o modelo olha para a palavra **“cansada”**, ele não tenta adivinhar seu significado sozinho.
Ele *olha de volta* para outras partes da frase e pergunta:

* “De quem estamos falando?”
* “Qual palavra me dá contexto para esta?”

E aí surgem conexões do tipo:

```
cansada  →  ela      (forte)
cansada  →  livro    (quase nada)
cansada  →  colocou  (moderado, pra entender a ação)
```

Se você desenhasse isso, pareceria uma teia de setas com intensidades diferentes.
Essas intensidades são **pesos de atenção**.

---

### Como isso aparece internamente

Cada palavra vira um vetor (um conjunto de números).
O Transformer combina vetores para descobrir **quem deve olhar para quem**.

Você pode imaginar isso como:

* **Query** (o que estou procurando)
* **Key** (quem tem a informação relevante)
* **Value** (a informação em si)

A atenção responde:
**Quem “bate” melhor? Quem combina mais?**

Se *Query(cansada)* tem alta correspondência com *Key(ela)*, então o modelo puxa bastante *Value(ela)* para entender “cansada”.

É como se cada palavra perguntasse ao resto:
“Galera, quem aqui me ajuda a fazer sentido agora?”

---

### Por que isso é um avanço enorme?

Antes dos Transformers, modelos tentavam ler frases **em sequência**, um passo por vez.
Isso dificulta pegar relações longas na frase.

Transformers fazem diferente:

**Eles olham tudo ao mesmo tempo.**
Cada palavra pode conectar-se a qualquer outra.
E elas fazem isso **em várias camadas**, repetidamente.

Então em camadas iniciais o modelo percebe coisas simples:

* ela ↔ é sujeito
* livro ↔ é objeto

Em camadas mais profundas:

* “estava cansada” ↔ descreve o estado da “ela”

É uma construção incremental.

---

O modelo “prestar atenção” significa que **cada palavra escolhe quais outras palavras da frase importam para interpretá-la**, criando conexões ponderadas que formam a estrutura de sentido da linguagem dentro da rede.

---
