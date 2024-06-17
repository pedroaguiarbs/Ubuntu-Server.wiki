# SAMBA

## 6. SAMBA

### 6.1 Conceituando o SAMBA

O serviço Samba no Ubuntu Server é uma implementação de software livre do protocolo SMB (Server Message Block), que permite a interoperabilidade entre sistemas operacionais Windows e Unix/Linux. Ele é amplamente utilizado para compartilhamento de arquivos e impressoras entre computadores com diferentes sistemas operacionais em uma rede local. 

---

### 6.2 Instalação

1. Utilize os privilégios de super usuario para fazer a instalação dos pacotes do SAMBA.

```bash
sudo su
apt install samba samba-common
```

---

### 6.3 Configurações do Samba

1. Acesse o diretorio do SAMBA
2. Crie um arquivo backup de segurança
3. Edite o arquivo `smb.conf`

```bash
 cd /etc/samba
 cp smb.conf smb.conf.backup
 nano smb.conf
```

1. Dentro do arquivo, replique as alterações feitas por mim no print abaixo:

![Untitled](SAMBA%204a87782967364e659bfa02e913a23979/Untitled.png)

---

### 6.4 Configurando as pastas de Compartilhamento

### Pasta Pública

1. Crie um diretório para a pasta publica

```bash
 mkdir -p /srv/samba/public
```

1. Ajuste as permissões do diretório para liberar o acesso publico.

```bash
chown -R nobody:nogroup /srv/samba/public
chmod -R 0775 /srv/samba/public
```

---

### Pasta Privada

1. Defina o login do usuário para  pasta privada.

```bash
 smbpasswd -a pedro
 mkdir -p /srv/samba/pedro
```

1. Ajuste as permissões do diretório para permitir acesso exclusivo ao usuário criado:

```bash
chown -R pedro:pedro /srv/samba/pedro
chmod -R 0770 /srv/samba/pedro
```

---

### 6.5 Reiniciando o Samba

1. Reinicie o serviço do samba e verifique sua funcionalidade com os comandos abaixo.

```bash
 systemctl restart smbd
 systemctl status smbd
```