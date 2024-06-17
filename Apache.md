# Apache

## 4. Apache

### 4.1 Conceituando o Apache

O serviço Apache no Ubuntu Server é um servidor web de código aberto que é amplamente utilizado para hospedar sites e aplicativos web. Ele é um dos servidores web mais populares do mundo devido à sua robustez, flexibilidade e suporte extensivo da comunidade. O Apache é um componente essencial para muitos servidores web e, com a configuração adequada, pode ser usado para servir sites e aplicativos de alta performance de maneira eficiente.

---

### 4.2 Instalação

1. Use o primeiro comando para que você adquira privilégios de super usuário.
2. Em seguida instale o `apache2` e sua documentação.

```bash
sudo su
apt install apache2 apache2-doc
```

---

### **4.3 Habilitando UTF-8 no Apache**

1. Use o primeiro comando para entrar no diretório do Apache 2.
2. Usando o comando nano, você será capaz de editar o arquivo `charset.conf`.

```bash
cd /etc/apache2     
nano conf-available/charset.conf
```

1. Nesse arquivo, basta descomentar a linha: `AddDefaultCharset UTF-8` 

![Untitled](Apache%20ffa621de99494eec80ac683fe1532df9/Untitled.png)

---

### 4.4 Adicionando um novo site

1. Digite o comando abaixo para criar uma configuração nova de site. No meu caso será `app.pedro.com`

```bash
cp sites-available/000-default.conf sites-available/app.pedro.com.conf
```

1. O comando abaixo é para editarmos o arquivo `app.pedro.com.conf`

```bash
nano sites-available/app.pedro.com.conf
```

1. Faça as alterações abaixo para que o seu arquivo fique conforme as mudanças que eu adicionei.

![Untitled](Apache%20ffa621de99494eec80ac683fe1532df9/Untitled%201.png)

---

### **4.5 Ativar o Novo Site e Desativar o Site Padrão**

1. Utilize os dois comandos abaixo para adicionar o novo site e desativar o padrão atual.

```bash
a2ensite app.pedro.com.conf     
a2dissite 000-default.conf
```

---

### **4.6 Criar Diretório e Arquivo HTML do Site**

1. Utilize o comando mkdir para criar o dirétorio do seu site.
2. Crie um arquivo HTML com o nano.

```bash
 mkdir /var/www/app.pedro.com     
 nano /var/www/app.pedro.com/index.html
```

1. Você pode copiar a mesma estrutura que eu para testar o arquivo HTML. Salve o arquivo em seguida.

![Untitled](Apache%20ffa621de99494eec80ac683fe1532df9/Untitled%202.png)

---

### **4.7 Reiniciando o Serviço Apache**

1. Use os comandos abaixo para reiniciar o servidor apache e verificar o seu funcionamento em seguida.

```bash
 systemctl restart apache2
 systemctl status apache2
```

---

### **4.8 Testando o Servidor Web**

1. Utilizando o links, insira o endereço de IP e verifique o funcionamento do Apache.

```bash
 links 127.0.0.1
```

![Untitled](Apache%20ffa621de99494eec80ac683fe1532df9/Untitled%203.png)