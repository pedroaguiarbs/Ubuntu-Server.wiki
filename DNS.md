# DNS

## 5. DNS

### 5.1 Conceituando o DNS

O serviço DNS (Domain Name System) no Ubuntu Server é responsável por traduzir nomes de domínio amigáveis (como [www.google.com](http://www.exemplo.com/)) em endereços IP (como 192.168.1.1), que são utilizados para localizar e identificar computadores e serviços na rede. Este serviço é crucial para a navegação na internet e o funcionamento de redes locais, pois permite que os usuários acessem recursos usando nomes de domínio em vez de memorizar endereços IP. Configurando corretamente o BIND no Ubuntu Server, você pode estabelecer um serviço DNS robusto e seguro, essencial para a infraestrutura de rede.

---

### 5.2 Instalação

1. Utilize os privilégios de super usuário e em seguida digite o comando para a instação do Bind9 e sua documentação.

```bash
 sudo su
 apt install bind9 bind9utils bind9-doc
```

---

### 5.3 Configurações da Rede

1. Com os comandos abaixo você irá acessar o diretório do netplan e editar o arquivo 50-cloud-init.yaml

```bash
cd /etc/netplan
nano 50-cloud-init.yaml
```

![Untitled](DNS%2097adf2c8e5204a19ac1160b6d677d55e/Untitled.png)

1. Aplique as configurações da rede e verifique se o IP foi configurado corretamente

```bash
netplan apply
ip a
```

---

### 5.4 Configurando o BIND

1. Acesse o diretório do BIND e altere os arquivos de configuração.

```bash
cd /etc/bind
ls -la
```

1. Configure as zonas DNS

```bash
nano named.conf.local
```

1. Adicione as configurações para a zona direta e a zona reversa conforme a imagem abaixo:

![Untitled](DNS%2097adf2c8e5204a19ac1160b6d677d55e/Untitled%201.png)

1. Adicionar um servidor de encaminhamento DNS

```bash
 nano named.conf.options
```

1. Coloque as seguintes configurações no arquivo:

![Untitled](DNS%2097adf2c8e5204a19ac1160b6d677d55e/Untitled%202.png)

1. Crie os arquivos de zona nescessários

```bash
cp db.local [db.pedro.com](http://db.israel.com/)
nano [db.pedro.com](http://db.israel.com/)
```

1. Edite o arquivo [db.pedro.com](http://db.pedro.com) para as configurações da zona direta.

![Untitled](DNS%2097adf2c8e5204a19ac1160b6d677d55e/Untitled%203.png)

1. Copie o arquivo de exemplo db.0 para criar o arquivo de zona reversa:

```bash
cp db.0 db.1.168.192.in-addr.arpa
nano db.1.168.192.in-addr.arpa
```

1. Edite o arquivo `db.1.168.192.in-addr.arpa` para configurar a zona reversa:

![Untitled](DNS%2097adf2c8e5204a19ac1160b6d677d55e/Untitled%204.png)

1. Configure o resolv.conf e insire a linha do name server

```bash
 nano /etc/resolv.conf
 nameserver 192.168.1.254
```

1. Edite o arquivo hosts

```bash
 nano /etc/hosts
```

1. Adicione a entrada para o servidor DNS:

```bash
 192.168.1.254 [www.pedro.com](http://www.israel.com/)
```

---

### 5.5 Reiniciando o serviço BIND

1. Para aplicar as configurações, reinicie e verfique o status do serviço BIND

```bash
  systemctl restart bind9
  systemctl status bind9
```

---

### 5.6 Teste das configurações do DNS

1. Utilize o comando nslookup para realizar o teste com a configuração do DNS

```bash
 nslookup [servidor.pedro.com](http://servidor.israel.com/)
```