# Primeiras Configuras do Servidor

## 3. Primeiras Configurações do Servidor

### 3.1 Alterações na Placa de Rede

Com a máquina virtual desligada, acesse as configurações. Na Aba de Rede, mude as configurações de (*conectado a:)* para Placa em Modo Bridge. Fazer isso faz com que a máquina hospedeira atue como uma ponte para a máquina virtual. Em (*modo promíscuo)* ponha Permitir Tudo. O modo promíscuo permite que a máquina virtual possa receba pacotes enviados para endereços MAC que não sejam seus próprios endereços. 

![Untitled](Primeiras%20Configuras%20do%20Servidor%205bb1fed3577a41a48ff173d2e4ef3c8b/Untitled.png)

Antes de iniciarmos o nosso servidor, é válido enfatizar alguns pontos. O Ubuntu Server não trabalha com uma interface gráfica robusta feita especificadamente para servidores (Diferente do Windows Server, por exemplo). Devido a isso, temos uma experiencia muito mais simples e direta na customização do nosso servidor. Por isso que ao longo deste trabalho, vamos colocar mais trechos de código a serem utilizados do que prints de tela da função, pois vai tornar o tutorial mais proveitoso até para você.

 Então vamos lá!

---

### 3.2 Atualizando e Adicionando Pacotes

1. Vamos iniciar atualizando os pacotes do nosso sistema com os comandos abaixo:
2. Espere a instalação ser concluída.

```bash
sudo apt update && sudo apt upgrade
```

1. Vamos Instalar o `net-tools`. Ele possui utilitários importantes para rede como o **`netstat`** e **`ifconfig`**.

```bash
sudo apt install net-tools 
```

1. O comando abaixo vai instalar o pacote `**links**`. Esse pacote é um navegador de texto de linha de comando para sistemas Unix e Linux. Ele permite que os usuários naveguem na internet e acessem páginas da web diretamente a partir do terminal, sem a necessidade de um navegador gráfico como o Firefox ou o Chrome.

```bash
sudo apt install links
```