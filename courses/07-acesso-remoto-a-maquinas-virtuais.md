
# Acesso Remoto a Máquinas Virtuais 🖥️

> Anotações sobre como acessar máquinas virtuais Linux remotamente, utilizando o Windows, o Linux e instâncias hospedadas na AWS.

## 1. Acesso remoto via Windows

Para acessar uma máquina virtual Linux pelo Windows, podemos utilizar o **PuTTY**, um programa que permite estabelecer conexões SSH.

### Configurações necessárias

- É importante conhecer o endereço IP da máquina virtual.
- A placa de rede da máquina virtual deve estar configurada como **Bridge (Placa em modo Bridge)**, para que ela possa ser acessada pela rede.
- O serviço SSH precisa estar instalado e ativo na máquina Linux.

### Identificando o endereço IP

Comando:

```bash
ip a
```

Esse comando apresenta as interfaces de rede e os endereços IP disponíveis na máquina.

### Instalando o servidor SSH

Na máquina Linux de destino, execute:

```bash
sudo apt-get install openssh-server
```

O pacote `openssh-server` permite que a máquina receba conexões remotas por meio do protocolo SSH.

### Acesso utilizando o PuTTY

1. Abra o PuTTY no Windows.
2. Informe o endereço IP da máquina virtual.
3. Selecione a conexão SSH.
4. Inicie a conexão.
5. Informe o usuário e a senha da máquina Linux, quando solicitados.

---

## 2. Acesso remoto via Linux

O acesso entre máquinas Linux pode ser feito diretamente pelo terminal, sem a necessidade de instalar softwares de terceiros.

### Comando SSH

```bash
ssh usuario@IP
```

Exemplo:

```bash
ssh jhon@192.164.0.103
```

Nesse exemplo:
- `ssh`: inicia a conexão remota.
- `jhon`: usuário da máquina de destino.
- `192.164.0.103`: endereço IP da máquina de destino.

Após executar o comando, pode ser solicitada a confirmação da identidade do servidor e, em seguida, a senha do usuário.

**Observação:** o endereço IP do exemplo é fictício. Utilize o endereço real da máquina que deseja acessar.

---

## 3. Acessando uma máquina virtual em nuvem pelo PuTTY

Para acessar uma instância Linux hospedada na AWS pelo PuTTY, é necessário utilizar a chave privada gerada durante a criação da instância.

Normalmente, essa chave é baixada no formato `.pem`.

### Convertendo a chave PEM para PPK

O PuTTY utiliza tradicionalmente o formato `.ppk` para autenticação por chave privada.

Para realizar a conversão:

1. Abra a ferramenta **PuTTYgen**.
2. Importe o arquivo `.pem` baixado durante a criação da instância.
3. Converta ou salve a chave no formato `.ppk`.
4. Abra o PuTTY e configure o endereço IP público da instância.
5. Nas configurações de autenticação SSH, selecione o arquivo `.ppk`.
6. Inicie a conexão.

Nesse tipo de autenticação, normalmente não é necessário informar a senha da conta Linux, pois a autenticação é feita pela chave privada.

---

## 4. Acessando uma máquina virtual em nuvem pelo SSH

Também é possível acessar uma instância da AWS diretamente pelo terminal Linux, utilizando o arquivo `.pem`.

### Comando SSH

```bash
ssh -i Ubuntu-Aws.pem ubuntu@192.168.158.49
```

Nesse exemplo:

- `ssh`: inicia a conexão remota.
- `-i`: indica o arquivo da chave privada.
- `Ubuntu-Aws.pem`: nome do arquivo de chave.
- `ubuntu`: usuário padrão utilizado no exemplo.
- `192.168.158.49`: endereço IP da instância.

**Observação:** o nome do arquivo, o usuário e o endereço IP são fictícios. Altere-os conforme as informações da sua instância.

### Corrigindo permissões do arquivo PEM

Caso apareça um erro informando que o arquivo de chave possui permissões muito abertas ou não está protegido, ajuste as permissões:

```bash
chmod 600 Ubuntu-Aws.pem
```

Esse comando restringe o acesso ao arquivo, permitindo leitura e escrita somente pelo proprietário.

Depois, tente realizar a conexão novamente.

**Importante:** mantenha sua chave `.pem` privada e não a compartilhe com outras pessoas.

---

## 5. Excluindo uma instância na AWS

O professor recomenda que, caso o aluno não pretenda continuar utilizando uma instância na AWS durante o curso, considere encerrá-la para evitar cobranças futuras.

A utilização de serviços em nuvem pode gerar custos conforme os recursos utilizados e as condições do plano contratado.

### Encerrando uma instância

No painel da AWS:

1. Acesse o serviço de instâncias EC2.
2. Selecione a instância desejada.
3. Entre em **Estado da instância**.
4. Selecione **Encerrar instância**.
5. Confirme a opção **Encerrar**.

**Atenção:** encerrar uma instância não garante que todos os recursos associados deixem de gerar cobranças. Volumes EBS, snapshots, endereços IP e outros recursos podem continuar gerando custos, dependendo da configuração. Verifique os recursos associados após o encerramento.

---

## 6. Comandos importantes

| Comando | Função |
|---|---|
| `ip a` | Exibe interfaces de rede e endereços IP. |
| `sudo apt-get install openssh-server` | Instala o servidor SSH. |
| `ssh usuario@IP` | Conecta a uma máquina remota. |
| `ssh -i arquivo.pem usuario@IP` | Conecta utilizando uma chave privada. |
| `chmod 600 arquivo.pem` | Restringe as permissões do arquivo de chave. |

---

## 7. Observações pessoais

- O acesso remoto via Linux é mais direto, pois pode ser realizado pelo próprio terminal.
- O PuTTY permite acessar máquinas Linux pelo Windows.
- Para acessar instâncias da AWS, podemos utilizar autenticação por chave privada.
- É importante encerrar instâncias e verificar os recursos associados quando não forem mais necessários, evitando cobranças inesperadas.

