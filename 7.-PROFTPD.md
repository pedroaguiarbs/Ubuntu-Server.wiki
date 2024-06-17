# PROFTPD

## 7. PROFTPD

### 7.1 Conceituando o PROFTPD

O serviço PROFTPD no Ubuntu Server é um servidor FTP (File Transfer Protocol) robusto e configurável que permite a transferência de arquivos entre um cliente e um servidor em uma rede. PROFTPD é popular devido à sua flexibilidade, segurança e desempenho, sendo uma escolha comum para servidores de hospedagem e outros ambientes que necessitam de um servidor FTP. 

---

### 7.2 Instalação

1. Utilize os privilégios de super usuário e instale os pacotes e documentação do PROFTPD

```bash
sudo su
apt install proftpd proftpd-doc
```

---

### 7.3 Configurando o PROFTPD

1. Vá ao diretório de configurações do PROFTPD e faça uma cópia de segurança para os arquivos de configuração.
2. Edite o arquivo de configuração do PROFTPD

```bash
cd /etc/proftpd
cp proftpd.conf proftpd.conf.backup
nano proftpd.conf
```

1. Faça as seguintes alterações no arquivo.

![Untitled](PROFTPD%206773ce5d3cce4eac82540abb86b405f6/Untitled.png)

---

### 7.4 Adicionando um novo Usuário

1. Use o comando abaixo para adicionar e faça as configurações de login.

```bash
sudo adduser user1
```

---

### **7.5 Adicionando uma pasta para o usuário**

1. Utilize o comando para entrar no diretório do usuário e criar uma pasta ftp.

```bash
cd /home/user1
mkdir ftp
nano /etc/passwd
```

1. Encontre a linha correspondente e a edite para o modelo abaixo:

```bash
user1:x:1001:1001:Usuario FTP 01,,,:/home/user1/ftp:/bin/nologin
```

1. Altere as permissões da pasta ftp:

```bash
chown user1:user1 ftp
chmod 770 ftp
```

---

### 7.6 Reiniciando o PROFTPD

1. Use os comandos abaixo para reiniciar o ProFTPD  e verifique sua funcionalidade.

```bash
 systemctl restart proftpd
 systemctl status proftpd
```

---

### 7.8 Teste das Configurações

1. Crie alguns arquivos de teste para testar a funcionalidade do diretório FTP.

```bash
touch ftp/spider-man.mov
touch ftp/peter.jpg
```