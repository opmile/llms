# Tokens

Quando falamos de modelos como GPT, a unidade base da linguagem não é exatamente a palavra. O modelo não “vê” frases como nós vemos. Ele trabalha com **tokens**.

**Tokens** são pequenos pedaços de texto: podem ser uma palavra inteira, parte de uma palavra, ou até um símbolo isolado.
Exemplo simples:

* “computador” pode virar algo como `compu` + `tador`
* “de” talvez seja um token sozinho
* “, ” (vírgula com espaço) pode ser outro token

A divisão exata depende do **tokenizer**, que é um algoritmo que pega o texto e quebra em blocos que o modelo aprendeu durante o treinamento.

---

### Por que tokens existem?

Porque o modelo precisa transformar **texto** em **números**, já que redes neurais só lidam com números.
Mas não dá pra simplesmente mapear cada palavra para um número, por dois motivos principais:

1. **Vocabulário explode**:
   Línguas têm gírias, erros de digitação, palavras raras. Se cada palavra fosse uma unidade, o modelo precisaria representar milhões de palavras. Isso é impraticável para treinar e armazenar.

2. **Composição semântica**:
   Palavras complexas têm pedaços com significado (prefixos, sufixos, raízes).
   Se o modelo entende pedaços, ele generaliza melhor para palavras novas.

Então os tokens são um compromisso: não pequenos demais (como caracteres) nem grandes demais (como palavras inteiras).
Eles são o “alfabeto funcional” do modelo.

---

### Como tokens influenciam o pensamento do modelo

Um modelo como o GPT **não pensa em conceitos diretamente**, ele pensa em **tokens e nas probabilidades de qual token vem depois**.

O fluxo básico dele é:

1. Recebe uma sequência de tokens.
2. Converte cada token em um **vetor** (um embedding).
3. A rede neural (com seus parâmetros) transforma esses vetores.
4. No final, ela produz uma distribuição de probabilidade para o **próximo token**.
5. Escolhe um token.
6. Repete.

Então, na prática, o modelo está sempre jogando um jogo de:
**“Qual pedaço de texto vem agora dado tudo o que veio antes?”**

---

### Onde os tokens impactam sua percepção do modelo

1. **Limite de contexto**
   Um modelo não lê texto infinito. Ele tem um limite de tokens por input.
   Se o modelo tem limite de 32.000 tokens, é como se disséssemos:
   “Você só consegue olhar para esta quantidade de peças de texto de cada vez.”

   Então textos longos podem ser “esquecidos” simplesmente porque ultrapassam o limite de contexto.

2. **Custo (para empresas e usuários)**
   Tokens consumidos = quanto você paga.
   Cada pergunta ou resposta consome tokens.

3. **Precisão da resposta**
   Se você escreve frases longas mas pouco informativas, está gastando tokens à toa.
   Um prompt mais enxuto e claro “limpa o canal” e ajuda o modelo a raciocinar melhor.

4. **Estilo de escrita do modelo**
   Modelos aprendem padrões de frequência de tokens.
   Se um token é muito comum (ex: “de”), ele tem influência diferente de tokens raros (ex: um termo técnico).
   Isso molda a forma como o modelo **tende a escrever**.

---

### Resumo em uma frase

Tokens são as unidades mínimas de texto que o modelo reconhece e usa para calcular probabilidades do que vem a seguir. Eles existem para permitir que o texto seja representado de forma eficiente como números, e eles moldam tanto o custo quanto a capacidade do modelo de lembrar, entender e gerar linguagem.

---

