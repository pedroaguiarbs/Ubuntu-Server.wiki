# Instalação da Máquina Virtual

## **2. Instalação da Máquina Virtual**

### **2.1 Instalação da ISO**

O primeiro passo é a instalação da ISO do Ubuntu Server. Acesso o site oficial do [Ubuntu](https://ubuntu.com/download/server) para realizar o download. Eu recomendo que você leia com atenção os detalhes de requisitos mínimos de instalação para que você possa verificar se a sua máquina terá uma boa performance com o sistema operacional. Eu instalei a ultima verão disponível no site, a 24.04 LTS.

### **2.2  Criação da Máquina Virtual**

Hoje o mercado conta com diferentes softwares de virtualização, para esse tutorial eu estarei utilizando o *Oracle VM VirtualBox*. Você pode utilizar o software de sua preferência. Porém, sua experiência nesse tutorial será mais direta caso você utilize o mesmo programa que eu.

1. Na tela inicial do Oracle VM VirtualBox, clique em **Novo**.
2. Na janela que será aberta, nomeie sua máquina virtual e escolhe a ISO conforme o endereço onde você instalou o arquivo da ISO anteriormente.
3. Clique em **Next**.

![Untitled](Instalac%CC%A7a%CC%83o%20da%20Ma%CC%81quina%20Virtual%20c446502e8aa540b58b82c77cf1e76308/Untitled.png)

1. Insira o nome de usuário e senha de sua preferência. Como estamos simulando um ambiente empresarial, meu usuário ficou definido como *ADM*.
2. Não utilizamos nenhuma chave de produto.
3. Clique em **Next**.

![Untitled](Instalac%CC%A7a%CC%83o%20da%20Ma%CC%81quina%20Virtual%20c446502e8aa540b58b82c77cf1e76308/Untitled%201.png)

1. A janela a seguir mostra as configurações de performance e armazenamento da VM. Eu utilizei os valores padrões recomendados pelo programa.
2. Clique em **Next**.

![Untitled](Instalac%CC%A7a%CC%83o%20da%20Ma%CC%81quina%20Virtual%20c446502e8aa540b58b82c77cf1e76308/Untitled%202.png)

![Untitled](Instalac%CC%A7a%CC%83o%20da%20Ma%CC%81quina%20Virtual%20c446502e8aa540b58b82c77cf1e76308/Untitled%203.png)

1. Aqui está um relatório da sua VM. Clique em **Finalizar**.

![Untitled](Instalac%CC%A7a%CC%83o%20da%20Ma%CC%81quina%20Virtual%20c446502e8aa540b58b82c77cf1e76308/Untitled%204.png)

1. Clique em **Iniciar**.
2. A seguir o Ubuntu Server começará a fazer algumas instalações básicas.

![Untitled](Instalac%CC%A7a%CC%83o%20da%20Ma%CC%81quina%20Virtual%20c446502e8aa540b58b82c77cf1e76308/Untitled%205.png)

![Untitled](Instalac%CC%A7a%CC%83o%20da%20Ma%CC%81quina%20Virtual%20c446502e8aa540b58b82c77cf1e76308/Untitled%206.png)

1. O programa vai te pedir para fazer algumas etapas de configuração da máquina. Começando pela linguagem. Fique a vontade para colocar a de sua preferencia. Eu coloquei Português.

![Untitled](Instalac%CC%A7a%CC%83o%20da%20Ma%CC%81quina%20Virtual%20c446502e8aa540b58b82c77cf1e76308/Untitled%207.png)

1. Algumas etapas de personalização não importantes para nós agora. Por isso, em algumas janelas vamos pular as configurações e só clicar **continue**, como é o caso dessa.

![Untitled](Instalac%CC%A7a%CC%83o%20da%20Ma%CC%81quina%20Virtual%20c446502e8aa540b58b82c77cf1e76308/Untitled%208.png)

1. Não iremos configurar o Proxy agora. Clique em Continue.

![Untitled](Instalac%CC%A7a%CC%83o%20da%20Ma%CC%81quina%20Virtual%20c446502e8aa540b58b82c77cf1e76308/Untitled%209.png)

1. Não faremos essa configuração. Clique em Continue.

![Untitled](Instalac%CC%A7a%CC%83o%20da%20Ma%CC%81quina%20Virtual%20c446502e8aa540b58b82c77cf1e76308/Untitled%2010.png)

1. Nessa etapa, marque essa primeira e segunda opção que estão nesse grupo cascata. 
2. Clique em Continue.

![Untitled](Instalac%CC%A7a%CC%83o%20da%20Ma%CC%81quina%20Virtual%20c446502e8aa540b58b82c77cf1e76308/Untitled%2011.png)

1. Nessa etapa também não é necessária nenhuma configuração. Clique em Continue.

![Untitled](Instalac%CC%A7a%CC%83o%20da%20Ma%CC%81quina%20Virtual%20c446502e8aa540b58b82c77cf1e76308/Untitled%2012.png)

![Untitled](Instalac%CC%A7a%CC%83o%20da%20Ma%CC%81quina%20Virtual%20c446502e8aa540b58b82c77cf1e76308/Untitled%2013.png)

1. Aqui vamos configurar suas credencias de acesso. Personalize conforme a sua preferencia. O meu ficou assim caso você queira usar ele de modelo.
2. Clique em Continue.

![Untitled](Instalac%CC%A7a%CC%83o%20da%20Ma%CC%81quina%20Virtual%20c446502e8aa540b58b82c77cf1e76308/Untitled%2014.png)

1. Marque a opção **Skip for Now**.
2. Clique Continue.

![Untitled](Instalac%CC%A7a%CC%83o%20da%20Ma%CC%81quina%20Virtual%20c446502e8aa540b58b82c77cf1e76308/Untitled%2015.png)

1. Aqui ele te pergunta se você quer instalar o Servidor OpenSSH agora, como é uma configuração que faremos posteriormente nesse trabalho, não marque nenhuma opção. Clique em Continue apenas.

![Untitled](Instalac%CC%A7a%CC%83o%20da%20Ma%CC%81quina%20Virtual%20c446502e8aa540b58b82c77cf1e76308/Untitled%2016.png)

1. Aqui está uma lista de pacotes que ele te mostra que podem ser instalados, também vamos pular essa instalação. Note aqui que estamos configurando o nosso servidor da forma mais “crua” o possível, pois vamos realizar por conta própria a instalação dos serviços.
2. Clique em Continue.

![Untitled](Instalac%CC%A7a%CC%83o%20da%20Ma%CC%81quina%20Virtual%20c446502e8aa540b58b82c77cf1e76308/Untitled%2017.png)

1. Essa é a etapa final. Aqui o servidor irá começar as instalações e configurações definidas pelo usuário. Espere a instalação ser concluída e clique em **Rebot for Now**.

![Untitled](Instalac%CC%A7a%CC%83o%20da%20Ma%CC%81quina%20Virtual%20c446502e8aa540b58b82c77cf1e76308/Untitled%2018.png)

Essa é a tela do nosso servidor. Faça um login com as credencias que você definiu e agora podemos começar nossas configurações do nosso servidor.

![Untitled](Instalac%CC%A7a%CC%83o%20da%20Ma%CC%81quina%20Virtual%20c446502e8aa540b58b82c77cf1e76308/Untitled%2019.png)