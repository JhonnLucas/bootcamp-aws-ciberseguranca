# 🤖 DIO Agent — Mentor com Inteligência Artificial

O **DIO Agent** é um agente de Inteligência Artificial criado para acompanhar a jornada de estudos na **DIO** (Bootcamps, Formações, Cursos e Desafios), auxiliando no aprendizado, na prática e no planejamento de carreira.

---

## ✨ Conceitos Fundamentais

* **🧠 Agente de IA:** Diferente de um chatbot comum (que apenas responde perguntas), um agente lê contextos, planeja e executa etapas para ajudar a atingir um objetivo.
* **🖥️ Harness:** É o ambiente ou programa onde o agente é executado (a "sala de encontro" entre você e o mentor). O mesmo agente funciona em diferentes harnesses.
* **🧩 Skill:** Habilidade específica do agente descrita em um guia passo a passo. O agente identifica automaticamente a necessidade do usuário e aciona a skill adequada.

---

## 🚀 Passo a Passo de Configuração

### 1. Instalar um Harness
Escolha um dos harnesses compatíveis e siga sua documentação oficial:

| Harness | Observação | Documentação Oficial |
| :--- | :--- | :--- |
| **Google Antigravity** | Recomendado (limites generosos para iniciantes) | [antigravity.google/docs](https://antigravity.google/docs) |
| **Claude Code** | CLI oficial da Anthropic | [code.claude.com/docs](https://code.claude.com/docs) |
| **Codex** | Ferramenta da OpenAI | [developers.openai.com/codex](https://developers.openai.com/codex) |
| **OpenCode** | Alternativa open-source | [opencode.ai/docs](https://opencode.ai/docs) |
| **Hermes** | Nous Research | [hermes-agent.nousresearch.com/docs](https://hermes-agent.nousresearch.com/docs) |

### 2. Baixar o Repositório do DIO Agent
* **Via Git:**
  ```bash
  git clone https://github.com/digitalinnovationone/dio-agent.git
  ```
* **Sem Git:** Baixe o arquivo `.zip` diretamente no GitHub (`Code` > `Download ZIP`) e extraia a pasta.

Em seguida, abra a pasta do projeto (`dio-agent` ou `dio-agent-main`) no harness escolhido. O arquivo `AGENTS.md` será lido automaticamente para carregar a identidade do mentor.

### 3. Iniciar a Conversa
Converse naturalmente fornecendo contexto claro. Para atualizar o agente futuramente, basta executar `git pull` dentro da pasta do projeto.

---

## 🧩 Skills Disponíveis

| Skill | Finalidade | Exemplo de Uso |
| :--- | :--- | :--- |
| **Plano de estudos** | Organiza cronograma, ordem de estudo e prazos | *"Quero concluir este Bootcamp em 2 meses, me ajuda?"* |
| **Destravar desafio** | Guia até a solução sem entregar a resposta pronta | *"Travei nesse desafio, me ajuda?"* |
| **Explicar conceito** | Explica temas complexos com analogias e exemplos | *"Não entendi o que é uma API."* |
| **Pesquisa na web** | Busca informações atualizadas com fontes citadas | *"Qual a versão estável do Node hoje?"* |
| **Revisão de portfólio** | Avalia GitHub e projetos antes de candidaturas | *"O que falta no meu GitHub para uma vaga júnior?"* |
| **Caminho AI Builder** | Orienta próximos passos na Carreira AI Builder | *"Qual Formação AI Builder combina comigo?"* |

> **Nota sobre busca na web:** Caso o harness utilizado não possua pesquisa nativa, é possível conectar a API gratuita do **You.com** (instruções em `docs/youcom-mcp.md`).

---

## 📝 Modelos de Prompts Úteis

### 🗺️ Plano de Estudos
```text
Quero montar um plano de estudos.
- Meu objetivo: [ex: ser dev back-end, concluir um Bootcamp]
- O que quero fazer na DIO: [link ou nome do Bootcamp, Formação, Aceleração ou Carreira]
- O que já tenho: [um plano de ação ou de estudos, se tiver]
- Meu nível hoje: [iniciante, intermediário, avançado]
- Tempo disponível: [ex: 1 hora por dia, de segunda a sexta]
```

### 🔓 Destravar Desafio
```text
Estou travado em um Desafio de [Código, Projeto ou Criativo] da DIO.
- O que o desafio pede: [cole o enunciado ou link do repositório]
- Onde eu travei: [explique o ponto da dificuldade]
- Meu código ou repositório: [cole o código ou link, se tiver]
Me ajuda a destravar sem dar a resposta pronta.
```

### 💡 Explicar Conceito
```text
Me explica o conceito de [ex: API, laço de repetição, herança].
- Meu nível: [nunca vi, já ouvi falar, quero aprofundar]
```

### 🧭 Caminho AI Builder
```text
Quero escolher meu próximo passo na Carreira AI Builder.
- O que quero construir com IA: [ex: produto para meu negócio, software, agentes]
- Minha experiência com programação: [nenhuma, o básico, trabalho com desenvolvimento]
- Meu objetivo: [ex: mudar de carreira, tirar uma ideia do papel]
```

---

## 🗂️ Estrutura do Repositório

```text
dio-agent/
├── README.md                # Guia principal do projeto
├── AGENTS.md                # Definição do agente (lida pelo harness)
├── CLAUDE.md                # Atalho de configuração para o Claude Code
├── agent/
│   ├── persona.md           # Personalidade e tom de voz do mentor
│   └── knowledge/           # Base de conhecimento sobre a DIO
├── skills/                  # Diretórios de skills (cada uma com seu SKILL.md)
└── docs/
    ├── glossary.md          # Glossário de termos de IA e agentes
    └── youcom-mcp.md        # Tutorial para conectar busca via You.com
```
