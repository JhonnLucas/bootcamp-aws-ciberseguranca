
# Introdução à Engenharia de Prompts

## 1. Objetivo da aula

Entender os fundamentos da Engenharia de Prompts e conhecer boas práticas para formular comandos eficazes, obtendo respostas mais úteis e alinhadas ao objetivo desejado.

O curso apresenta conceitos por meio de analogias, exemplos práticos e aplicações no cotidiano.

## 2. Introdução à Engenharia de Prompts

### 2.1. Por que aprender Engenharia de Prompts?

A Engenharia de Prompts é uma habilidade importante para melhorar a comunicação com ferramentas de Inteligência Artificial.

Uma forma simples de entender isso é por meio da analogia de uma pizzaria:

- Pedir apenas "Oi, quero uma pizza" é muito vago. O atendente ainda precisa perguntar o sabor, o tamanho e se será entrega ou retirada.
- Com a IA acontece algo semelhante: um pedido sem informações suficientes pode gerar uma resposta genérica.
- Quanto mais contexto e detalhes forem fornecidos, maior a possibilidade de obter uma resposta útil e adequada.

**Ideia central:** pedidos vagos tendem a gerar respostas vagas.

### 2.2. Exemplo: e-mail para um cliente

| Tipo de prompt | Característica | Resultado |
|---|---|---|
| **Vago** | "Escreva um e-mail para um cliente." | E-mail genérico, com campos entre colchetes para preencher. |
| **Específico** | Define o tipo de e-mail, produto, características, oferta e tom. | E-mail pronto e alinhado ao objetivo. |

Elementos que ajudam a construir um prompt mais específico:

- **Formalidade:** definir se o e-mail será formal ou informal.
- **Produto e destinatário:** identificar o produto e para quem a mensagem será enviada.
- **Características:** informar os pontos que devem ser destacados.
- **Oferta comercial:** especificar descontos e códigos promocionais.
- **Tom desejado:** definir se a comunicação será profissional, amigável ou descontraída.

### 2.3. O que é Engenharia de Prompts?

- **Prompt:** mensagem ou comando enviado ao modelo de Inteligência Artificial.
- **Engenharia de Prompts:** habilidade de formular e estruturar esses comandos para obter respostas mais eficazes.

### 2.4. Por que essa habilidade importa?

- É uma habilidade prática, não apenas técnica.
- Ajuda a economizar tempo e esforço.
- Facilita tarefas como escrever e-mails, resumir documentos e gerar ideias para projetos.
- Melhora a comunicação entre o usuário e a ferramenta de IA.

---

## 3. Como os modelos de linguagem processam um prompt

### 3.1. LLMs — Large Language Models

Os LLMs (Grandes Modelos de Linguagem) são modelos treinados com grandes volumes de texto para processar e gerar linguagem natural.

Características importantes:

- Aprendem padrões a partir dos dados utilizados no treinamento.
- Não entendem a linguagem exatamente como um ser humano.
- Calculam probabilidades com base nos padrões aprendidos.
- São baseados, em grande parte, na arquitetura Transformer.

Um dos trabalhos fundamentais para essa arquitetura foi o artigo **"Attention Is All You Need"**, publicado por Vaswani e colaboradores em 2017.

### 3.2. Mecanismo de atenção (Attention Mechanism)

O mecanismo de atenção permite que o modelo considere a relação entre diferentes partes do texto, identificando quais informações são mais relevantes para o contexto.

Diferentemente de uma análise estritamente linear, o Transformer consegue relacionar diferentes palavras e trechos de uma entrada.

**Analogia do editor experiente:**

Imagine a frase:

> "Ana pegou o livro porque achou interessante."

Um editor experiente não analisa apenas cada palavra isoladamente. Ele relaciona as partes da frase para compreender quem é Ana, o que foi considerado interessante e qual é a relação entre essas informações.

O mecanismo de atenção realiza um processo semelhante, atribuindo relevância às diferentes partes do contexto.

### 3.3. Como o prompt é processado

Fluxo simplificado do processamento:

```text
Prompt (texto)
   ↓
Tokenização
   ↓
Tokens
   ↓
Conversão
   ↓
Embeddings (vetores)
   ↓
Camadas Transformer + atenção
   ↓
Processamento do contexto
   ↓
Distribuição de probabilidade do próximo token
   ↓
Geração da resposta (repetição do processo)
```

**Conceitos importantes:**

- **Token:** unidade básica de processamento. Pode representar uma palavra, parte de uma palavra ou um caractere.
- **Embedding:** representação vetorial utilizada para representar informações dos tokens e suas relações semânticas.

### 3.4. Exemplo de tokenização

Durante a aula, foi utilizada a ferramenta Tokenizer da OpenAI:

[OpenAI Tokenizer](https://platform.openai.com/tokenizer)

A frase sobre a DIO utilizada como exemplo, nos modelos GPT-4 e GPT-4 mini, foi dividida em **24 tokens**.

---

## 4. Aplicações práticas no dia a dia

### 4.1. Contexto

A Inteligência Artificial já estava presente em diversas atividades, como recomendações personalizadas e assistentes virtuais.

Com a possibilidade de interação por linguagem natural, seu uso tornou-se mais acessível, inclusive para pessoas que não trabalham diretamente com tecnologia.

**Setores e aplicações mencionados:**

- Atendimento ao cliente;
- Criação de conteúdo;
- Automação de tarefas;
- Área jurídica;
- Área financeira.

Por isso, saber escrever bons prompts tornou-se uma habilidade cada vez mais importante.

### 4.2. Exemplo prático 01 — Planejamento de metas pessoais

A proposta é utilizar a IA para criar um plano de desenvolvimento pessoal, considerando objetivos, disponibilidade e recursos financeiros.

**Template do prompt:**

```text
Crie um plano detalhado de desenvolvimento pessoal para os próximos [período]
considerando:
- Foco: [área de interesse ou hobby]
- Objetivos: [objetivos específicos]
- Limitações de tempo: [disponibilidade semanal/diária]
- Recursos financeiros: [orçamento disponível]

Estruture o plano com:
1. Metas específicas e mensuráveis
2. Recursos de aprendizado dentro do orçamento
3. Cronograma semanal adaptado à disponibilidade
4. Métricas de acompanhamento
5. Possíveis obstáculos e estratégias de superação
```

**Exemplo apresentado na aula:**

Criação de um plano de seis meses para aprender escultura em biscuit, considerando:

- Disponibilidade de cinco horas semanais;
- Orçamento de R$ 150 por mês.

### 4.3. Exemplo prático 02 — Preparação para entrevista de emprego

A proposta é utilizar a IA para simular uma entrevista de emprego, fazendo uma pergunta por vez e fornecendo feedback após cada resposta.

**Template do prompt:**

```text
Simule uma entrevista de emprego para o cargo de [cargo], considerando:
- Perfil: [experiência e qualificações]
- Descrição da vaga: [responsabilidades, habilidades, requisitos]
- Empresa: [tipo, setor, foco]
- Nível de senioridade: [nível esperado]

Passo 1: faça a primeira pergunta mais provável da entrevista.
Passo 2: o usuário responde.
Passo 3: dê feedback (o que foi bom, o que melhorar,
         sugestões com exemplos, dicas de performance).
Passo 4: continue, uma pergunta por vez, com feedback a cada resposta.
```

**Exemplo apresentado na aula:**

Simulação de entrevista para uma vaga de Arquiteto Pleno, considerando:

- Cinco anos de experiência;
- Conhecimentos em AutoCAD;
- Conhecimentos em Revit;
- Conhecimentos em SketchUp.

### 4.4. Padrões encontrados nos bons prompts

Ao analisar os exemplos, podemos identificar alguns elementos que se repetem:

1. **Contexto e perfil:** informações sobre quem está fazendo a solicitação.
2. **Restrições claras:** tempo disponível, orçamento e tom desejado.
3. **Estrutura de saída:** definir como a resposta deve ser organizada, por exemplo, em listas ou etapas.
4. **Fluxo de interação:** dividir tarefas em etapas quando necessário.
5. **Templates reutilizáveis:** utilizar campos entre colchetes para adaptar o mesmo prompt a diferentes situações.

---

## 5. Próximos passos

O curso representa apenas o início dos estudos sobre Engenharia de Prompts.

Para aprofundar os conhecimentos, foram indicados os seguintes caminhos:

- Estudar técnicas de Engenharia de Prompts, como **Zero-shot** e **Few-shot**.
- Entender os **parâmetros de inferência**, que influenciam a geração de previsões e respostas pelo modelo.
- Explorar outros cursos da plataforma e os materiais complementares.

---

## 6. Glossário

| Termo | Descrição |
|---|---|
| **Attention Mechanism** | Mecanismo que permite ao modelo dar atenção a partes específicas do texto de entrada. |
| **Chunks** | Segmentos de texto utilizados para dividir informações em partes menores. |
| **Contexto longo** | Capacidade de processar prompts maiores, mantendo informações relevantes ao longo da interação. |
| **Contextualização** | Interpretação das palavras considerando o contexto em que aparecem. |
| **Embeddings** | Representações vetoriais utilizadas para representar informações e relações semânticas. |
| **Feedforward Network** | Rede neural em que a informação segue uma direção, passando por camadas intermediárias. |
| **Few-shot Learning** | Utilização de poucos exemplos para orientar o modelo na execução de uma tarefa. |
| **Fine-tuning** | Ajuste de um modelo pré-treinado utilizando dados específicos. |
| **Guardrails** | Limites e diretrizes utilizados para manter as respostas dentro de condições definidas. |
| **Inferência** | Processo de geração de uma saída a partir de um modelo já treinado. |
| **Janela de contexto** | Quantidade de tokens que o modelo consegue considerar em uma interação. |
| **Modelo de linguagem** | Modelo de IA treinado para processar e gerar linguagem, como GPT, BERT e T5. |
| **N-grama** | Sequência de N tokens consecutivos, como unigramas, bigramas e trigramas. |
| **Overfitting** | Quando o modelo se ajusta excessivamente aos dados de treinamento e apresenta dificuldade para generalizar. |
| **Parâmetros de aprendizagem** | Configurações utilizadas durante o treinamento, como a taxa de aprendizado. |
| **Parâmetros do modelo** | Valores internos ajustados durante o treinamento de um modelo. |
| **Parsing** | Análise estrutural de um texto, considerando sua sintaxe e relações gramaticais. |
| **Prompt Engineering** | Planejamento e otimização de prompts para obter respostas mais eficazes. |
| **Prompt** | Texto ou comando fornecido ao modelo para orientar a geração de uma resposta. |
| **NER** | Reconhecimento de Entidades Nomeadas. Identifica informações como nomes, locais e datas. |
| **RAG** | Retrieval-Augmented Generation. Técnica que utiliza informações recuperadas de uma base de dados para auxiliar na geração de respostas. |
| **Stopwords** | Palavras muito comuns, como "a", "o" e "de", que podem ser desconsideradas em determinados processos de análise textual. |
| **Stemming** | Técnica que reduz palavras a uma forma básica para lidar com variações morfológicas. |
| **Token** | Unidade básica de processamento de texto, podendo representar uma palavra, parte de uma palavra ou caractere. |
| **Tokenização** | Processo de divisão de um texto em tokens. |
| **Underfitting** | Quando o modelo não consegue aprender adequadamente os padrões dos dados de treinamento. |
| **Zero-shot Learning** | Execução de uma tarefa sem exemplos específicos fornecidos no prompt, utilizando o conhecimento prévio do modelo. |

---

## 7. Referências e links úteis

### 7.1. Materiais de estudo

- [Material de apoio — Introdução à Engenharia de Prompts (Elidiana Andrade)](https://elidianaandrade.gitbook.io/cursos/introducao-a-engenharia-de-prompts)
- [Introdução à Engenharia de Prompts com GitHub Copilot — Microsoft Learn](https://learn.microsoft.com/pt-br/training/modules/introduction-prompt-engineering-with-github-copilot/)
- [Engenharia de Prompts — GitHub Docs](https://docs.github.com/pt/copilot/using-github-copilot/prompt-engineering-for-github-copilot)
- [Prompt Engineering — OpenAI](https://platform.openai.com/docs/guides/prompt-engineering)
- [Técnicas de Engenharia de Prompts — Azure OpenAI](https://learn.microsoft.com/pt-br/azure/ai-services/openai/concepts/prompt-engineering?tabs=chat)
- Vaswani, A. et al. **Attention Is All You Need**. NeurIPS, 2017. [Acessar artigo](https://papers.nips.cc/paper/7181-attention-is-all-you-need.pdf)

### 7.2. Ferramentas

- [ChatGPT](https://chatgpt.com/)
- [GitHub Copilot](https://github.com/features/copilot)
- [Microsoft Copilot](https://copilot.microsoft.com/)
- [Tokenizer da OpenAI](https://platform.openai.com/tokenizer)

### 7.3. Bibliotecas de prompts

- [Prompt Examples — OpenAI](https://platform.openai.com/docs/examples)
- [Prompt Library — Anthropic](https://docs.anthropic.com/en/prompt-library/library)

---

## 8. Anotações pessoais e próximos exercícios

- [ ] Testar o exemplo de prompt vago versus específico em uma ferramenta de IA.
- [ ] Utilizar o Tokenizer com frases em português e inglês.
- [ ] Criar um template próprio para uma tarefa recorrente.
- [ ] Relacionar Engenharia de Prompts com os estudos de Cibersegurança.
- [ ] Explorar como prompts bem estruturados podem auxiliar nos estudos e nas análises de segurança.
- [ ] Estudar os cuidados necessários ao compartilhar dados sensíveis com ferramentas de IA.

---

## 9. Conclusão

A Engenharia de Prompts é uma habilidade que ajuda a utilizar melhor as ferramentas de Inteligência Artificial.

Aprender a fornecer contexto, definir objetivos, estabelecer restrições e organizar a resposta esperada permite tornar a interação com os modelos mais eficiente.

Mais do que simplesmente fazer perguntas, o objetivo é aprender a comunicar com clareza aquilo que esperamos que a IA realize.
