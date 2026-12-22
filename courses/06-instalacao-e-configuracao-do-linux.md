
# Instalação e Configuração do Linux 🐧

> Anotações pessoais sobre a instalação do Ubuntu em máquinas virtuais, utilização do Oracle VirtualBox, criação de instâncias na AWS e configuração do WSL.

---

## 1. Objetivo da aula

Aprender diferentes maneiras de utilizar o Linux, tanto localmente quanto em ambientes de virtualização e computação em nuvem.

Durante a aula, foram abordadas as seguintes tecnologias:

- Ubuntu Server;
- Oracle VirtualBox;
- Máquinas virtuais (VMs);
- Amazon Web Services (AWS);
- Amazon EC2;
- Windows Subsystem for Linux (WSL).

---

## 2. Distribuição Linux utilizada

### 2.1. Ubuntu Server

A distribuição escolhida para o curso foi o **Ubuntu**, na versão Server.

**Versão instalada durante a prática:** Ubuntu Server 26.04.1 LTS.

O Ubuntu Server é uma distribuição Linux voltada para ambientes de servidores, normalmente administrada por meio do terminal, sem a necessidade de uma interface gráfica.

---

## 3. Máquinas Virtuais (VMs)

### 3.1. O que é uma máquina virtual?

Máquinas virtuais são computadores criados por software que possuem funcionalidades semelhantes às de computadores físicos.

Elas conseguem executar sistemas operacionais e aplicativos, utilizando os recursos de um computador físico como base.

Uma VM é composta por arquivos que representam sua configuração e seus recursos virtuais, funcionando como um computador independente dentro da máquina hospedeira.

**Fonte de referência:** VMware.

### 3.2. Oracle VirtualBox

Durante o curso, foi recomendado o **Oracle VirtualBox**, um software de virtualização que permite criar e executar máquinas virtuais no próprio computador.

<https://www.virtualbox.org/>

### 3.3. Instalando o VirtualBox

Durante a instalação, é necessário seguir as etapas do assistente de configuração e verificar os requisitos de virtualização do computador.

**Configuração relacionada ao Hypervisor:**

Durante a prática, foi abordada a alteração do parâmetro `hypervisorlaunchtype` pelo Prompt de Comando do Windows.

Comando utilizado para desativar o carregamento do Hyper-V:

```cmd
bcdedit /set hypervisorlaunchtype off
```

Para ativar novamente:

```cmd
bcdedit /set hypervisorlaunchtype auto
```

> [!IMPORTANT]
> A alteração desse parâmetro pode exigir a reinicialização do Windows. O comportamento depende da configuração de virtualização utilizada. Versões atuais do VirtualBox também podem funcionar com recursos do Hyper-V ativos, embora existam diferenças de compatibilidade e desempenho.
>
> Não é necessário assumir que VirtualBox e WSL são obrigatoriamente incompatíveis.

---

## 4. Criando máquinas virtuais no VirtualBox

Após instalar o VirtualBox, podemos criar uma máquina virtual para instalar o Ubuntu Server.

### 4.1. Configurações iniciais

Durante a criação da VM, são definidos alguns parâmetros:

- **Nome:** identificação da máquina virtual.
- **Memória RAM:** quantidade de memória que será disponibilizada para a VM.
- **Disco virtual:** espaço de armazenamento destinado ao sistema.
- **Tipo de rede:** configuração que determina como a máquina virtual se comunica com outras máquinas e com a rede.

A configuração de rede é especialmente importante porque, posteriormente, será necessário acessar a máquina remotamente.

### 4.2. Instalação do Ubuntu Server na máquina virtual

Depois de criar a VM, iniciamos a máquina e carregamos a imagem ISO do Ubuntu Server.

Durante o processo de instalação, são configuradas opções como:

- Idioma;
- Layout do teclado;
- Configurações de rede;
- Tipo de instalação;
- Disco de instalação;
- Usuário e senha;
- Aplicativos e componentes adicionais.

Após finalizar as configurações, o instalador inicia a instalação do sistema operacional.

### 4.3. Tempo de instalação

O tempo de instalação pode variar conforme:

- Quantidade de memória RAM disponibilizada;
- Capacidade de processamento;
- Espaço disponível no disco;
- Velocidade da conexão com a internet;
- Atualizações e aplicativos selecionados.

Em máquinas virtuais, esse processo pode levar de 15 a 30 minutos ou mais.

### 4.4. Minha experiência durante a instalação

No meu caso, essa foi a etapa mais demorada e estressante da prática.

Enfrentei dificuldades principalmente por conta de:

- Falta de espaço disponível no disco C: do notebook;
- Travamentos durante as verificações e atualizações de rede;
- Demora na etapa de instalação do sistema (in-target).

Precisei refazer o processo de instalação pelo menos cinco vezes.

**Soluções que utilizei:**

1. Alterei o diretório padrão de armazenamento das máquinas virtuais do VirtualBox para o disco D:.
2. Desativei temporariamente o adaptador de rede durante a instalação.

Essas alterações ajudaram a contornar os problemas encontrados durante a configuração.

> [!NOTE]
> Minha experiência pode variar de acordo com o hardware e a configuração de cada computador. A falta de espaço em disco e os problemas de rede foram os principais obstáculos encontrados na minha instalação.

### 4.5. Interface do Ubuntu Server

Diferentemente de distribuições Desktop, o Ubuntu Server instalado durante a prática não possui interface gráfica por padrão.

Sua administração é realizada diretamente pelo **terminal**, utilizando comandos.

---

## 5. Desligando e salvando o estado da máquina virtual

O VirtualBox oferece diferentes opções ao encerrar uma máquina virtual.

É importante compreender a diferença entre desligar o sistema e salvar o estado da máquina.

### 5.1. Desligamento pelo terminal

Para desligar o Ubuntu corretamente, podemos utilizar:

```bash
sudo shutdown now
```

Outra alternativa:

```bash
sudo poweroff
```

Esse processo encerra o sistema operacional, de maneira semelhante ao desligamento de um computador físico.

Quando a máquina for iniciada novamente, será necessário realizar o processo normal de inicialização (boot).

### 5.2. Salvar o estado da máquina

A opção **Salvar o estado da máquina** permite guardar o estado atual da VM.

Ao iniciar novamente, a máquina retorna ao ponto em que estava, sem precisar realizar um novo processo completo de boot.

| Opção | Funcionamento |
|---|---|
| **Desligar a máquina** | Encerra o sistema operacional. A próxima inicialização realiza o boot normalmente. |
| **Salvar o estado** | Preserva o estado atual da máquina virtual para continuar posteriormente. |
| **Desligamento forçado** | Interrompe a execução da VM sem o procedimento normal de desligamento. Pode causar perda de dados. |

---

## 6. Criando uma conta na AWS

### 6.1. O que é a AWS?

A Amazon Web Services (AWS) é uma plataforma de computação em nuvem que disponibiliza diversos serviços de infraestrutura e tecnologia.

Uma das possibilidades é utilizar máquinas virtuais hospedadas na infraestrutura da AWS, em vez de executar tudo diretamente no computador pessoal.

Nesse cenário, os recursos computacionais são fornecidos pela infraestrutura do provedor de nuvem.

**Site oficial:** <https://aws.amazon.com/pt/>

### 6.2. Criação da conta

Para utilizar os serviços da AWS, é necessário criar uma conta na plataforma.

Durante o cadastro, podem ser solicitadas informações de pagamento, incluindo um cartão de crédito.

> [!WARNING]
> A existência de uma oferta gratuita não significa que todos os serviços serão gratuitos ou que não haverá cobranças.
>
> Antes de utilizar qualquer recurso, confira as condições do nível gratuito, os limites de utilização e os preços aplicáveis à sua conta.

### 6.3. Nível gratuito da AWS

Durante a aula, foi apresentado o exemplo do Amazon EC2, com uma referência de até **750 horas por mês** em determinadas condições de utilização gratuita.

Essa quantidade pode variar conforme a oferta, o tipo de instância, a região e as condições da conta.

**Atenção aos custos:**

- Verifique se a instância escolhida está contemplada na oferta gratuita.
- Acompanhe o consumo dos recursos.
- Confira possíveis cobranças de armazenamento, endereços IP e outros serviços associados.
- Não deixe recursos ativos sem necessidade.

> [!CAUTION]
> Ao terminar uma atividade, não basta simplesmente fechar o terminal ou desconectar da máquina.
>
> Verifique se a instância foi parada ou encerrada conforme sua necessidade e confira se outros recursos associados continuam gerando custos.
>
> A exclusão da instância não garante que todos os recursos relacionados, como volumes de armazenamento e snapshots, também serão excluídos.

---

## 7. AWS — Criando uma máquina virtual na nuvem (Amazon EC2)

### 7.1. O que é o Amazon EC2?

O Amazon Elastic Compute Cloud (EC2) é um serviço da AWS que permite criar e executar servidores virtuais na nuvem.

Esses servidores são chamados de **instâncias EC2**.

**Conceito importante:**

- Instância EC2 = máquina virtual executada na infraestrutura da AWS.
- Diferentemente da VM criada no VirtualBox, a instância EC2 não utiliza diretamente o hardware do notebook do usuário.

### 7.2. Criando uma instância

Durante a criação de uma instância EC2, algumas configurações precisam ser definidas.

**Principais etapas:**

1. **Nome:** identificação da instância.
2. **Imagem do sistema operacional (AMI):** escolha do sistema que será instalado.
3. **Tipo de instância:** definição dos recursos computacionais.
4. **Par de chaves:** configuração utilizada para autenticação.
5. **Configuração de rede:** definição das regras de comunicação.
6. **Armazenamento:** definição do espaço em disco.

### 7.3. Escolhendo o sistema operacional

A AWS disponibiliza diferentes opções de sistemas operacionais, dependendo da imagem e da região escolhidas.

Exemplos:

- Linux;
- Ubuntu;
- Red Hat;
- Windows Server;
- SUSE.

Algumas opções de instâncias e sistemas podem não estar disponíveis nas condições do nível gratuito.

### 7.4. Par de chaves (.pem)

Durante a criação da instância, é possível criar um par de chaves para permitir o acesso remoto.

Na prática, foi realizado o download de uma chave no formato `.pem`, utilizada na autenticação por SSH.

**Conceito:**

- **Chave pública:** permanece associada à configuração de acesso da instância.
- **Chave privada:** fica com o usuário e é utilizada para autenticação.

> [!IMPORTANT]
> A chave privada `.pem` deve ser armazenada com segurança. Não compartilhe esse arquivo, não o envie para repositórios públicos e não o exponha em capturas de tela.

### 7.5. Configurando a rede e o SSH

Para acessar a instância remotamente, é necessário configurar as regras de entrada da rede.

O protocolo utilizado na prática é o **SSH (Secure Shell)**.

- Porta padrão: `22`.
- Protocolo: TCP.
- Utilização: acesso remoto seguro ao terminal da máquina.

**Boa prática de segurança:**

Permita o acesso SSH somente a endereços IP confiáveis sempre que possível, evitando liberar o acesso para qualquer origem sem necessidade.

### 7.6. Acesso remoto

Depois de criar a instância e configurar o acesso, podemos utilizar um software compatível com SSH para conectar ao servidor.

Dessa forma, é possível administrar uma máquina Linux que está hospedada na infraestrutura da AWS, mesmo sem ela estar fisicamente no computador pessoal.

---

## 8. Utilizando o WSL (Windows Subsystem for Linux)

### 8.1. O que é o WSL?

O Windows Subsystem for Linux (WSL) é um recurso do Windows que permite executar um ambiente GNU/Linux diretamente no sistema operacional Windows.

Ele possibilita utilizar:

- Ferramentas de linha de comando;
- Utilitários Linux;
- Aplicativos Linux;
- Ambientes de desenvolvimento.

Com o WSL, é possível trabalhar com ferramentas Linux sem precisar instalar uma distribuição em uma máquina virtual tradicional.

### 8.2. Requisitos

O WSL está disponível em versões compatíveis do Windows 10 e Windows 11.

**Observação importante:** não é obrigatório possuir uma edição Pro. O WSL também pode ser utilizado em edições Home compatíveis, desde que o sistema atenda aos requisitos necessários.

### 8.3. VirtualBox ou WSL?

Durante a aula, foi apresentada a utilização das duas alternativas para trabalhar com Linux no Windows.

| Característica | VirtualBox | WSL |
|---|---|---|
| Funcionamento | Executa uma máquina virtual completa. | Integra um ambiente Linux ao Windows. |
| Sistema operacional | Possui uma instalação própria do Linux. | Executa uma distribuição Linux integrada ao Windows. |
| Interface | Pode utilizar interface gráfica ou terminal, dependendo do sistema instalado. | Principalmente terminal, com suporte a aplicativos gráficos no WSL 2. |
| Recursos | Utiliza recursos de hardware configurados para a VM. | Compartilha recursos com o ambiente Windows. |
| Utilização | Laboratórios, servidores virtuais e testes de sistemas completos. | Desenvolvimento e utilização de ferramentas Linux no Windows. |

### 8.4. Hypervisor e virtualização

Durante a configuração, foi abordada a opção `hypervisorlaunchtype`, que pode ser configurada como:

- `off`: impede o carregamento do Hyper-V durante a inicialização do Windows.
- `auto`: permite o carregamento do Hyper-V.

Essa configuração pode influenciar o funcionamento de determinadas soluções de virtualização.

> [!NOTE]
> O VirtualBox e o WSL 2 podem utilizar tecnologias de virtualização do Windows. Portanto, não é correto considerar que seja obrigatório escolher apenas um deles.
>
> O funcionamento e o desempenho dependem da versão do VirtualBox, do Windows e das configurações de virtualização disponíveis.

---

## 9. Comparação das tecnologias estudadas

| Tecnologia | Finalidade |
|---|---|
| **Ubuntu Server** | Distribuição Linux voltada para ambientes de servidores. |
| **VirtualBox** | Software para criar e executar máquinas virtuais localmente. |
| **AWS** | Plataforma de computação em nuvem. |
| **Amazon EC2** | Serviço para executar máquinas virtuais na nuvem. |
| **SSH** | Protocolo utilizado para acesso remoto seguro. |
| **WSL** | Recurso do Windows para executar ambientes Linux. |

---

## 10. Anotações pessoais e próximos exercícios

- [ ] Verificar a instalação e o funcionamento do Ubuntu Server no VirtualBox.
- [ ] Conferir a quantidade de memória RAM e armazenamento disponibilizados para a VM.
- [ ] Praticar os comandos de desligamento e inicialização do Linux.
- [ ] Pesquisar mais sobre o funcionamento do Hyper-V.
- [ ] Comparar o uso do VirtualBox e do WSL.
- [ ] Acessar uma máquina Linux remotamente utilizando SSH.
- [ ] Entender melhor o funcionamento dos pares de chaves `.pem`.
- [ ] Explorar o painel de custos da AWS.
- [ ] Verificar e excluir recursos da AWS que não estejam mais sendo utilizados.

---

## 11. Conclusão

Nesta aula, foram apresentadas diferentes maneiras de instalar, executar e administrar o Linux.

Começamos com a instalação do Ubuntu Server em uma máquina virtual utilizando o VirtualBox. Em seguida, conhecemos a possibilidade de executar servidores Linux na nuvem por meio do Amazon EC2 e exploramos o WSL como alternativa integrada ao Windows.

Esses conhecimentos são importantes para desenvolver familiaridade com ambientes Linux, servidores, virtualização e infraestrutura em nuvem.

Para os estudos de Cibersegurança, compreender essas tecnologias é fundamental, pois muitos ambientes e serviços utilizados no mercado dependem de servidores Linux e infraestrutura em nuvem.

---

**Fonte:** Anotações pessoais da aula e materiais apresentados durante o curso.
