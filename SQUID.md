# SQUID

## 9. SQUID

### 9.1 Conceituando o SQUID

O serviço Squid no Ubuntu Server é um servidor proxy de cache de código aberto que é usado para melhorar o desempenho e a segurança de redes de computadores. O Squid pode armazenar em cache páginas web, reduzir a largura de banda consumida e controlar o acesso à internet, tornando-se uma ferramenta útil para organizações que desejam otimizar o uso da internet e implementar políticas de acesso.

---

### 9.2 Instalação

1. Ative os privilégios de super usuário e faça a instação dos pacotes do SQUID.

```bash
sudo su
apt install squid
```

---

### 9.3 Configurando o SQUID

1. Acesse o diretório do SQUID e crie um backup de segurança do arquivo de configuração do SQUID.

```bash
cd /etc/squid
cp squid.conf squid.conf.backup
```

1. Edite o arquivo de configuração do SQUID.

```bash
 nano squid.conf
```

1. Realize as seguintes modificações:

```bash
http\_port 3128
visible\_hostname pedro
cache\_mgr pedro[@pedro.com](mailto:israel@israel.com)
error\_directory /usr/share/squid/errors/Portuguese
cache\_dir ufs /var/spool/squid 1000 16 256
cache\_mem 1024 MB
maximum\_object\_size\_in\_memory 64 KB
maximum\_object\_size 512 MB
cache\_swap\_low 70
cache\_swap\_high 95
acl blocked\_websites dstdomain "/etc/squid/blocked.acl"
http\_access deny blocked\_websites
acl Safe\_ports port 80
acl Safe\_ports port 21
acl Safe\_ports port 443
acl CONNECT method CONNECT
http\_access deny !Safe\_ports
acl localnet src 172.16.0.0/24
http\_access deny !localnet
```

![Untitled](SQUID%20ad9b52207e714979a04230d7f5abfa42/Untitled.png)

---

### 9.4 Reiniciando o SQUID

1. Reinicie o serviço do SQUID e verifique sua funcionalidade.

```bash
 systemctl restart squid
 systemctl status squid
```