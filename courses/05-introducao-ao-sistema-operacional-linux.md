
# Aula 01 — Introdução ao Sistema Operacional Linux 🐧

> Anotações pessoais do módulo **Introdução ao Sistema Operacional Linux**, ministrado por Denilson Bonatti (Tech Lead na DIO).

**Plataforma:** Digital Innovation One (DIO)  
**Instrutor:** Denilson Bonatti  
**Conteúdo:** Sistemas Operacionais, Linux e Modelo Cliente-Servidor.

---

## 1. Objetivo da aula

Compreender os fundamentos dos sistemas operacionais, conhecer a origem e as características do Linux e entender como funciona o modelo cliente-servidor.

A aula apresenta conceitos importantes para quem deseja trabalhar com tecnologia, desenvolvimento de software, infraestrutura e Cibersegurança.

## 2. O que é um Sistema Operacional?

### 2.1. Definição

Um Sistema Operacional (S.O.) é um software, ou conjunto de softwares, responsável por administrar e gerenciar os recursos de um sistema computacional.

Entre os principais recursos gerenciados estão:

- **Hardware:** componentes físicos do computador.
- **Sistemas de arquivos:** organização e armazenamento de dados.
- **Programas de terceiros:** aplicativos, jogos e outros softwares instalados.

### 2.2. Principal função

Estabelecer uma interface entre o hardware e o usuário, permitindo que os programas utilizem os recursos do computador de maneira organizada.

### 2.3. Kernel — Núcleo do Sistema Operacional

O Kernel é a parte central do sistema operacional. Ele atua como uma camada de comunicação entre os programas e o hardware.

É responsável por tarefas fundamentais para o funcionamento do sistema.

**Principais responsabilidades:**

| Responsabilidade | Descrição |
|---|---|
| **Abstração de baixo nível** | Fornece uma interface para que os softwares utilizem os recursos do hardware. |
| **Gerenciamento de recursos** | Administra processador, memória RAM, sistemas de arquivos e dispositivos de entrada e saída. |
| **Gerenciamento de processos** | Controla a execução dos programas e a utilização do processador. |
| **Gerenciamento de dispositivos e memória** | Controla o acesso aos dispositivos e a utilização da memória. |
| **Escalonamento** | Organiza a execução dos processos, considerando prioridades e outros critérios. |

### 2.4. Visão em camadas

Representação simplificada da comunicação entre usuário, sistema operacional e hardware:

```text
Usuário
   ↓
Explorador de arquivos / Aplicativos
   ↓
Sistema Operacional (Kernel)
   ↓
Hardware: CPU | Memória | Dispositivos de I/O
```

### 2.5. Sistemas Operacionais mais utilizados em computadores pessoais

- Microsoft Windows
- macOS
- Linux

**Observação dos slides:**

- **Bare Metal:** execução de um sistema diretamente sobre o hardware físico, sem uma camada de virtualização entre eles.

---

## 3. O que é o Linux?

### 3.1. Panorama geral

O Linux é um dos sistemas operacionais mais utilizados no mundo, especialmente em ambientes de servidores e no desenvolvimento de software.

Características destacadas:

- Ampla utilização em servidores.
- Presença significativa no ambiente de desenvolvimento.
- Grande variedade de distribuições.
- Possibilidade de personalização para diferentes necessidades.
- Presença em dispositivos e sistemas embarcados.

### 3.2. Origem do Linux

- O desenvolvimento do Kernel Linux começou em **1991**, por Linus Torvalds.
- Foi inspirado no Unix, sistema operacional criado na década de 1970.
- O desenvolvimento inicial aconteceu enquanto Linus era estudante em Helsinque, na Finlândia.

### 3.3. Quem mantém o Linux?

O Kernel Linux é desenvolvido e mantido por uma comunidade internacional de desenvolvedores e empresas.

Pontos importantes:

- Seu código-fonte está disponível publicamente.
- Seu desenvolvimento é colaborativo.
- Empresas e desenvolvedores contribuem para sua evolução.
- A Linux Foundation apoia o ecossistema Linux e diversos projetos relacionados.

**Site oficial:** https://linuxfoundation.org/

### 3.4. Mascote do Linux

O mascote oficial do Linux é o **Tux**, um pinguim.

### 3.5. Distribuições Linux

Uma distribuição Linux é um sistema construído utilizando o Kernel Linux em conjunto com outros componentes e aplicativos.

Normalmente, uma distribuição reúne:

- Kernel Linux;
- Ferramentas do sistema;
- Aplicativos;
- Gerenciadores de pacotes;
- Ambiente gráfico, quando disponível.

O objetivo é oferecer um sistema adequado a determinado tipo de utilização ou grupo de usuários.

### 3.6. Sistemas embarcados

Sistemas embarcados são combinações de hardware e software projetadas para executar funções específicas dentro de um sistema maior.

Estão presentes em diferentes setores:

- Automotivo;
- Médico;
- Industrial;
- Militar;
- Eletrônicos e dispositivos inteligentes.

**Exemplo citado na aula — Android:**

Sistema operacional móvel desenvolvido principalmente pelo Google. Inicialmente, o projeto Android foi pensado para câmeras digitais antes de se tornar uma plataforma voltada para dispositivos móveis.

---

## 4. Modelo Cliente-Servidor

### 4.1. Definição

O modelo cliente-servidor é uma estrutura de aplicação que distribui tarefas e cargas de trabalho entre dois componentes principais:

- **Cliente:** dispositivo ou aplicação que solicita um serviço ou recurso.
- **Servidor:** sistema responsável por fornecer o serviço ou recurso solicitado.

### 4.2. Funcionamento

A comunicação acontece por meio de requisições e respostas.

```text
Cliente  ── Requisição ──▶  Servidor

Cliente  ◀── Resposta ─────  Servidor
```

**Etapas básicas:**

1. O cliente realiza uma solicitação.
2. O servidor recebe e processa a requisição.
3. O servidor retorna uma resposta.
4. O cliente recebe o resultado.

### 4.3. Exemplo apresentado na aula

Foi citado o cenário de uma aplicação de supermercado que utiliza um data center local e um aplicativo online.

Pontos levantados:

- Estrutura de um supermercado com infraestrutura própria.
- Possibilidade de expansão para mais hipermercados.
- Necessidade de considerar os custos de hardware.
- Utilização de uma aplicação online para disponibilizar serviços.

**Observação:** os slides apresentam principalmente imagens desse exemplo. É necessário complementar as anotações com as explicações apresentadas no vídeo.

---

## 5. Materiais de apoio

### 5.1. Slides do módulo

- `O que é um sistema operacional.pptx`
- `O que é o Linux.pptx`
- `Diferenças entre o Linux Desktop e Linux Server.pptx`

### 5.2. O que é Linux?

- [Viva o Linux](https://www.vivaolinux.com.br/linux/)
- [O que é Linux? — Red Hat](https://www.redhat.com/pt-br/topics/linux/what-is-linux)

### 5.3. O que é virtualização?

- [O que é virtualização? — TechTudo](https://www.techtudo.com.br/listas/2020/07/o-que-e-virtualizacao-entenda-como-funciona-o-processo-no-pc.ghtml)
- [O que é virtualização? — Red Hat](https://www.redhat.com/pt-br/topics/virtualization/what-is-virtualization)

### 5.4. O que é Cloud Computing?

- [O que é Cloud Computing? — AWS](https://aws.amazon.com/pt/what-is-cloud-computing/)
- [O que é computação em nuvem? — Microsoft Azure](https://azure.microsoft.com/pt-pt/resources/cloud-computing-dictionary/what-is-the-cloud/)

### 5.5. Vídeo citado nos slides

- https://youtu.be/eJuvKn5j_kE

---

## 6. Anotações pessoais e próximos exercícios

- [ ] Instalar uma distribuição Linux utilizando uma máquina virtual ou WSL.
- [ ] Pesquisar três distribuições Linux e identificar para qual público cada uma é voltada.
- [ ] Completar o exemplo do supermercado no modelo cliente-servidor com as explicações do vídeo.
- [ ] Pesquisar as diferenças entre Linux Desktop e Linux Server.
- [ ] Relacionar os conceitos com Cibersegurança: por que servidores Linux são alvos comuns e quais são as boas práticas de proteção.

---

## 7. Conclusão

Nesta aula, foram apresentados os fundamentos dos sistemas operacionais, o funcionamento do Kernel, a origem do Linux, suas distribuições e o modelo cliente-servidor.

Esses conceitos são importantes para compreender como os computadores, servidores e aplicações funcionam.

Para quem deseja seguir na área de Cibersegurança, conhecer Linux e entender a comunicação entre clientes e servidores representa uma base importante para os próximos estudos.

---

**Fonte:** Slides e materiais de apoio do módulo Introdução ao Sistema Operacional Linux — DIO.
