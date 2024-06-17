# DHCP

## 8. DHCP

### 8.1 Conceituando o DHCP

O serviço DHCP (Dynamic Host Configuration Protocol) no Ubuntu Server é um serviço de rede que permite a configuração automática de parâmetros de rede (como endereços IP, máscara de sub-rede, gateway padrão e servidores DNS) para dispositivos conectados à rede. O DHCP simplifica a administração da rede, evitando a necessidade de configurar manualmente os endereços IP em cada dispositivo.

---

### 8.2 Instalação

1. Utilize os privilégios de super usuário e faça a instalação do pacote do `isc-dhcp-server`

```bash
sudo su
apt install isc-dhcp-server
```

---

### 8.3 Configurações do DHCP

1. Edite o arquivo de do DHCP para definir a interface de refe utilizada.

```bash
 nano /etc/default/isc-dhcp-server
```

1. E faça a seguinte alteração: `INTERFACESv4=”enp0s8”`
2. Cri um arquivo backup de segurança para o arquivo DHCP. Uma boa prática para ser feita sempre que possível.

```bash
cd /etc/dhcp
cp dhcpd.conf dhcpd.conf.backup
```

1. Edite o arquivo de configuração dhcpd para realizarmos algumas alterações.

```bash
 nano /etc/dhcp/dhcpd.conf
```

1. Adicione as seguintes linhas conforme o print a seguir:

![Untitled](DHCP%20951457ca2d8d46d88507fff6c42f2674/Untitled.png)

---

### **8.4 Reiniciando o Serviço DHCP**

1. Reinicie e verifique o status do serviço DHCP para saber se tudo deu certo.

```bash
 systemctl restart isc-dhcp-server
 systemctl status isc-dhcp-server
```