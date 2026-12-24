
# Gerenciando Usuários no Linux 🐧

> Anotações sobre criação e exclusão de usuários, gerenciamento de grupos, permissões de arquivos e execução de scripts no Linux.

## 1. Criando e excluindo usuários

O Linux permite cadastrar diferentes usuários no sistema, cada um com suas próprias informações, diretório pessoal e permissões.

### Comandos apresentados

| Comando | Função |
|---|---|
| `useradd` | Cadastra um usuário. |
| `userdel` | Exclui um usuário. |
| `passwd` | Define ou altera uma senha. |
| `chsh` | Altera o shell de um usuário. |

### Parâmetros do useradd

- `-m`: cria o diretório pessoal do usuário.
- `-c`: adiciona um comentário, geralmente o nome completo.
- `-s`: define o shell de login.
- `-e`: define a data de expiração da conta.

Na criação do usuário, o cadastro da conta e a definição da senha são etapas distintas.

É importante evitar espaços e acentos no nome de login.

### Shell

O shell é o programa que interpreta os comandos digitados pelo usuário e permite a interação com o sistema operacional.

Um dos shells mais utilizados no Linux é o Bash, localizado normalmente em `/bin/bash`.

### Exclusão de usuários

- `-r`: inclui a remoção do diretório pessoal.
- `-f`: força a operação.

**Atenção:** excluir o diretório pessoal também pode apagar arquivos importantes daquele usuário.

---

## 2. Editando informações do usuário

O comando `usermod` permite alterar informações de uma conta já existente.

Durante a aula, também foi apresentado o arquivo:

`/etc/passwd`

Esse arquivo contém informações sobre as contas cadastradas no sistema, incluindo nome de usuário, identificadores, diretório pessoal e shell.

### Expiração de conta

É possível definir uma data de expiração para uma conta, algo útil para compreender o funcionamento de usuários temporários ou convidados.

---

## 3. Shell Script — Criando usuários em lote

A aula apresentou a ideia de automatizar tarefas administrativas utilizando scripts.

Um script é um arquivo que reúne comandos que podem ser executados em sequência, evitando a repetição manual de tarefas.

### Conceitos apresentados

- Criação de arquivos `.sh`.
- Automatização de tarefas repetitivas.
- Execução de scripts pelo terminal.
- Uso de parâmetros nos comandos.

O professor também abordou a geração de hashes de senha com o OpenSSL.

**Observação:** o parâmetro `-p` do `useradd` espera um hash de senha, e não uma senha em texto puro. Senhas reais não devem ficar escritas diretamente em scripts.

---

## 4. Adicionando usuários a grupos

Os grupos permitem organizar usuários e administrar permissões coletivamente.

O arquivo `/etc/group` contém informações sobre os grupos cadastrados no sistema.

### Comandos apresentados

| Comando | Função |
|---|---|
| `usermod` | Altera informações e associações de uma conta. |
| `gpasswd` | Administra membros de grupos. |

Durante a aula, foram apresentados os grupos `adm` e `sudo`, que podem estar associados a privilégios administrativos, dependendo da distribuição e das configurações do sistema.

---

## 5. Criando novos grupos

Os grupos ajudam a organizar as permissões de vários usuários.

Em vez de administrar individualmente cada conta, é possível associar usuários a um grupo e administrar permissões compartilhadas.

### Conceitos importantes

- **Grupo primário:** grupo principal associado à conta.
- **Grupos suplementares:** grupos adicionais dos quais o usuário participa.
- **Membros:** usuários associados a determinado grupo.

**Atenção:** alterar a lista de grupos suplementares pode substituir associações anteriores, dependendo dos parâmetros utilizados.

---

## 6. Conhecendo o sistema de permissões

No Linux, as permissões tradicionais são divididas em três categorias:

| Categoria | Permissões |
|---|---|
| Dono (User) | R W X |
| Grupo (Group) | R W X |
| Outros (Others) | R W X |

### Tipos de permissão

- `R` — Read: leitura.
- `W` — Write: escrita.
- `X` — Execute: execução.

O significado dessas permissões varia um pouco entre arquivos e diretórios.

Por exemplo, a permissão de execução em um diretório permite atravessá-lo para acessar seus elementos, desde que as demais permissões necessárias estejam presentes.

### Alterando proprietário e grupo

O comando `chown` permite alterar o proprietário e, opcionalmente, o grupo de um arquivo ou diretório.

---

## 7. Alterando permissões de arquivos e diretórios

O comando `chmod` permite modificar as permissões de arquivos e diretórios.

### Valores numéricos

| Permissão | Valor |
|---|---:|
| Leitura (R) | 4 |
| Escrita (W) | 2 |
| Execução (X) | 1 |

Os valores são somados para representar as permissões de cada categoria.

### Exemplo de cálculo

- `7` = 4 + 2 + 1 = leitura, escrita e execução.
- `6` = 4 + 2 = leitura e escrita.
- `4` = somente leitura.

Uma permissão como `777` representa leitura, escrita e execução para dono, grupo e outros.

Isso concede permissões amplas e não deve ser tratado como padrão para todos os arquivos.

---

## 8. Entendendo as permissões de execução de scripts

Durante a aula, foi criado um arquivo com extensão `.sh` utilizando o editor Nano.

O exemplo apresentado tinha como objetivo exibir uma mensagem e a data atual do sistema.

### Estrutura do script

- `#!/bin/bash`: indica o interpretador utilizado.
- `echo`: exibe uma mensagem no terminal.
- `date`: apresenta a data e o horário do sistema.

### Permissões de execução

Um arquivo de script pode possuir permissões de leitura e escrita sem possuir permissão de execução direta.

Na aula, foram comparadas as permissões:

- `744`: dono com leitura, escrita e execução; grupo e outros com leitura.
- `644`: dono com leitura e escrita; grupo e outros com leitura.

Também foi apresentada a notação simbólica do `chmod`, que permite alterar permissões sem calcular os valores numéricos.

---

## 9. Resumo dos comandos

| Comando | Finalidade |
|---|---|
| `useradd` | Criar usuários. |
| `userdel` | Excluir usuários. |
| `usermod` | Alterar informações de usuários. |
| `passwd` | Gerenciar senhas. |
| `chsh` | Alterar o shell de login. |
| `gpasswd` | Administrar membros de grupos. |
| `chown` | Alterar proprietário e grupo. |
| `chmod` | Alterar permissões. |
| `cat` | Exibir o conteúdo de arquivos. |

---

## 10. Observações pessoais

- O gerenciamento de usuários e grupos facilita a administração de sistemas Linux.
- As permissões são divididas entre dono, grupo e outros.
- Os valores numéricos do `chmod` são calculados pela soma das permissões.
- Scripts podem automatizar tarefas repetitivas.
- A criação de um arquivo `.sh` não garante que ele tenha permissão de execução.
- É importante compreender o efeito de cada parâmetro antes de utilizá-lo.
