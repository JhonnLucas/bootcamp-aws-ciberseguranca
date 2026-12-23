
# Manipulando Arquivos no Linux 🐧

> Anotações sobre o uso do terminal Linux, navegação entre diretórios, manipulação de arquivos, permissões administrativas e comandos essenciais.

## 1. Terminal Linux — Apresentação

Ao abrir o terminal Linux, encontramos uma linha semelhante a esta:

```bash
usuario@localhost:~$
```

Essa estrutura apresenta algumas informações:

- `usuario`: nome do usuário conectado.
- `localhost`: nome da máquina.
- `~`: diretório atual, nesse caso, a pasta pessoal do usuário.
- `$`: indica que o terminal está sendo utilizado por um usuário comum.

Quando o terminal é acessado como root, normalmente o símbolo apresentado é `#`.

**Observações:**

- Os comandos são executados após pressionar a tecla `ENTER`.
- O Linux diferencia letras maiúsculas de minúsculas.
- O comando `clear` limpa a tela do terminal.

Atalho para limpar a tela:

```text
Ctrl + L
```

---

## 2. Navegando pelo sistema de arquivos

No Linux, os arquivos e diretórios são organizados em uma estrutura hierárquica.

### Caminhos e diretórios

- `~`: representa a pasta pessoal do usuário.
- `/`: representa o diretório raiz do Linux.
- `\`: é utilizado como separador de diretórios no Windows.

### Comandos importantes

**pwd — Print Working Directory**

Mostra o caminho completo do diretório em que você está atualmente.

```bash
pwd
```

**ls — List**

Lista os arquivos e diretórios do local atual.

```bash
ls
```

**cd — Change Directory**

Permite mudar de diretório.

```bash
cd nome_da_pasta
```

Para voltar ao diretório anterior na hierarquia:

```bash
cd ..
```

**Tecla TAB**

Ajuda a completar automaticamente nomes de arquivos e diretórios, facilitando a navegação pelo terminal.

---

## 3. Filtrando a exibição de arquivos

O Linux permite utilizar operadores e caracteres especiais para facilitar a visualização e filtragem de arquivos.

### Utilizando o comando more

```bash
ls | more
```

O operador `|` (pipe) encaminha a saída de um comando para outro.

Nesse exemplo, a listagem produzida pelo `ls` é apresentada pelo `more`, permitindo visualizar o conteúdo por páginas.

### Utilizando caracteres especiais

O caractere `*` representa uma sequência de caracteres, enquanto `?` representa exatamente um caractere.

Exemplo apresentado na aula:

```bash
ls m?g*
```

Esse comando lista os nomes que começam com `m`, possuem qualquer caractere na segunda posição, apresentam `g` na terceira posição e podem ter outros caracteres depois.

Exemplos de possíveis correspondências:

- `magic`
- `magic.mime`

### Criando arquivos vazios

O comando `touch` permite criar um arquivo vazio, caso ele ainda não exista.

```bash
touch arquivo.txt
```

---

## 4. Localizando arquivos

O comando `find` é utilizado para procurar arquivos e diretórios dentro do sistema.

### Exemplo

```bash
find . -name "arq*"
```

Nesse exemplo:

- `find`: inicia a busca.
- `.`: indica que a busca começa no diretório atual.
- `-name`: define o nome ou padrão que será procurado.
- `"arq*"`: procura nomes que começam com `arq`.

A busca pode ser realizada a partir de diferentes diretórios, desde que o usuário tenha permissão para acessá-los.

---

## 5. Criando diretórios

O comando `mkdir` (Make Directory) é utilizado para criar diretórios.

### Criando uma pasta

```bash
mkdir Documentos
```

### Criando pastas com espaços no nome

Para criar diretórios com espaços em branco, podemos utilizar aspas simples ou duplas.

```bash
mkdir 'Meus Documentos'
```

Também é possível criar diretórios utilizando aspas duplas:

```bash
mkdir "Meus Documentos"
```

**Observação:** as alterações realizadas pelo terminal também aparecem na interface gráfica do sistema. Da mesma forma, arquivos e pastas criados pela interface gráfica podem ser acessados pelo terminal.

---

## 6. Excluindo arquivos e diretórios

O Linux possui comandos específicos para remover arquivos e diretórios.

### rmdir — Removendo diretórios vazios

```bash
rmdir nome_da_pasta
```

O comando `rmdir` remove diretórios vazios.

Caso o diretório possua arquivos ou outros diretórios dentro dele, poderá aparecer a mensagem:

```text
Directory not empty
```

Isso significa que o diretório não está vazio e precisa ter seu conteúdo removido antes de ser excluído com `rmdir`.

### rm — Removendo arquivos

```bash
rm arquivo.txt
```

O comando `rm` remove arquivos.

### rm -rf — Remoção recursiva e forçada

```bash
rm -rf nome_da_pasta
```

Esse comando permite excluir diretórios e todo o seu conteúdo de forma recursiva.

- `-r`: remove diretórios e seus conteúdos recursivamente.
- `-f`: força a remoção, sem solicitar confirmação em situações comuns.

**Atenção:** tenha muito cuidado com `rm -rf`. Um caminho digitado incorretamente pode provocar a exclusão de arquivos importantes do sistema. Sempre confira o caminho antes de executar.

---

## 7. Obtendo ajuda

O Linux oferece diferentes maneiras de consultar informações sobre comandos e seus parâmetros.

### Utilizando --help

A opção `--help` apresenta uma explicação resumida sobre como utilizar determinado comando.

```bash
ls --help
```

### Listando arquivos ocultos

Arquivos e diretórios cujo nome começa com ponto (`.`) são considerados ocultos.

Para visualizá-los:

```bash
ls -la
```

Para visualizar os arquivos ocultos com tamanhos em formato mais fácil de interpretar:

```bash
ls -lah
```

### Utilizando o man

O comando `man` apresenta o manual de determinado comando, com informações sobre seu funcionamento e suas opções.

Exemplo:

```bash
man ls
```

### Documentação externa

Também podemos consultar documentações e materiais de apoio na internet.

- Documentação oficial do Ubuntu: https://ubuntu.com/desktop/docs/en/latest/
- Pesquisas na internet também podem ajudar a entender o funcionamento dos comandos e seus parâmetros.

---

## 8. Executando tarefas administrativas como root

O `root` é o superusuário do Linux. Ele possui privilégios administrativos e pode realizar alterações importantes no sistema.

Quando precisamos executar uma tarefa que exige privilégios administrativos, podemos utilizar o comando `sudo` antes do comando desejado.

### Exemplos

Criando um diretório com privilégios administrativos:

```bash
sudo mkdir pasta
```

Criando um arquivo com privilégios administrativos:

```bash
sudo touch arquivo.txt
```

O `sudo` permite executar um comando com privilégios elevados, normalmente utilizando a autenticação do usuário autorizado.

---

## 9. Logando como usuário root

Embora o usuário root tenha acesso administrativo completo, não é recomendado utilizá-lo constantemente.

Isso acontece porque ele pode modificar arquivos importantes, visualizar arquivos de outros usuários e executar operações que comprometem o funcionamento do sistema.

### Definindo uma senha para o root

```bash
sudo passwd root
```

Esse comando permite definir ou alterar a senha do usuário root.

### Acessando o root

```bash
su -
```

O comando solicita a senha do root e inicia uma sessão como superusuário.

Nesse caso, não é necessário utilizar `sudo` antes do comando `su`, pois estamos informando diretamente a senha do usuário que desejamos acessar.

### Trocando para outro usuário

```bash
su marcos
```

Esse comando tenta iniciar uma sessão utilizando o usuário `marcos`.

---

## 10. Liberando acesso remoto do usuário root

Por padrão, o acesso remoto SSH diretamente como root costuma ser bloqueado ou restrito por configurações de segurança.

O serviço responsável pelo acesso remoto é o **SSHD (OpenSSH Server)**.

### Arquivo de configuração

O arquivo principal de configuração do servidor SSH é:

```bash
/etc/ssh/sshd_config
```

Para visualizar seu conteúdo:

```bash
cat /etc/ssh/sshd_config
```

O comando `cat` permite exibir o conteúdo de arquivos de texto no terminal.

Para editar o arquivo:

```bash
sudo nano /etc/ssh/sshd_config
```

### Configuração do acesso root

A configuração relacionada ao acesso remoto do root é:

```text
PermitRootLogin
```

Ela pode assumir diferentes valores, como:

- `yes`: permite o acesso remoto direto como root.
- `no`: bloqueia o acesso remoto direto como root.
- `prohibit-password`: permite autenticação por chave pública, mas não por senha.

**Correção importante:** `PermitLocalCommand` não é a configuração responsável por liberar o login remoto do root. A opção correta é `PermitRootLogin`.

Depois de alterar a configuração, é necessário verificar se ela está correta e recarregar ou reiniciar o serviço SSH para aplicar as mudanças.

Verificando o serviço:

```bash
sudo systemctl status ssh
```

**Observação de segurança:** liberar o acesso remoto direto como root não é recomendado em ambientes reais. É mais seguro acessar com um usuário comum autorizado e utilizar `sudo` quando necessário.

---

## 11. Trabalhando com arquivos de texto

O Linux possui editores de texto que podem ser utilizados diretamente pelo terminal.

Dois exemplos apresentados na aula:

### VI

O `vi` é um editor de texto tradicional do Linux.

Possui diferentes modos de operação e comandos próprios, o que pode tornar sua utilização mais complicada para iniciantes.

### Nano

O `nano` é um editor de texto mais simples, com uma interface intuitiva e atalhos apresentados na própria tela.

Exemplo:

```bash
nano arquivo.txt
```

Durante a aula, foi utilizado o usuário root para facilitar a realização de algumas atividades administrativas.

**Observação:** o `vi` é um editor tradicional e muito utilizado em ambientes Linux. O `nano` costuma ser mais amigável para quem está começando.

---

## 12. Histórico de comandos

O terminal Linux mantém um histórico dos comandos utilizados pelo usuário.

O comando `history` permite consultar esse histórico.

### Exibindo o histórico

```bash
history
```

Lista os comandos utilizados recentemente.

### Exibindo os últimos 30 comandos

```bash
history 30
```

Apresenta apenas os últimos 30 comandos registrados.

### Executando um comando pelo número

```bash
!numero
```

Substitua `numero` pela posição do comando apresentada na lista do histórico.

Exemplo:

```bash
!15
```

Executa novamente o comando que aparece na posição 15.

### Executando o último comando

```bash
!!
```

Executa novamente o último comando utilizado.

### Filtrando o histórico

```bash
history | grep 'ls'
```

Nesse exemplo, o `grep` filtra o histórico e exibe as linhas que contêm `ls`.

---

## 13. Comandos importantes

| Comando | Função |
|---|---|
| `clear` | Limpa a tela do terminal. |
| `pwd` | Exibe o diretório atual. |
| `ls` | Lista arquivos e diretórios. |
| `cd` | Muda de diretório. |
| `cd ..` | Volta um nível na hierarquia. |
| `more` | Exibe conteúdo por páginas. |
| `touch` | Cria arquivos vazios. |
| `find` | Localiza arquivos e diretórios. |
| `mkdir` | Cria diretórios. |
| `rmdir` | Remove diretórios vazios. |
| `rm` | Remove arquivos. |
| `rm -rf` | Remove diretórios e seus conteúdos recursivamente. |
| `man` | Abre o manual de um comando. |
| `sudo` | Executa comandos com privilégios administrativos. |
| `passwd` | Define ou altera senhas. |
| `su` | Alterna para outro usuário. |
| `cat` | Exibe o conteúdo de arquivos. |
| `nano` | Abre um editor de texto no terminal. |
| `history` | Exibe o histórico de comandos. |
| `grep` | Filtra linhas que correspondem a um padrão. |

---

## 14. Observações pessoais

- O terminal permite realizar praticamente todas as operações básicas de gerenciamento de arquivos e diretórios.
- A tecla `TAB` facilita bastante a navegação e evita erros na digitação de caminhos.
- É importante entender a diferença entre diretório raiz (`/`) e pasta pessoal (`~`).
- O `sudo` deve ser utilizado quando uma operação exigir privilégios administrativos.
- O acesso constante como root não é recomendado por questões de segurança.
- O comando `rm -rf` exige atenção, pois pode excluir grandes quantidades de arquivos sem solicitar confirmação.

