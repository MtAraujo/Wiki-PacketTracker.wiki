
# Requisitos do Projeto 2:

25 máquinas, 5 sem fio classe B e 20 com serviço automático de endereçamento de classe A
2 ambientes com roteadores sem fio
Conexão com a rede 1 

## Serviço automático de endereçamento de Classe A
 
Para fazer o serviço automático de endereçamento usaremos um servidor DHCP

![image](https://github.com/MtAraujo/Wiki-PacketTracker/assets/70243609/a1e8ff89-18b5-443d-838a-55269f23106d)

Clicando no servidor a janela de configuração ira ser aberta.

![image](https://github.com/MtAraujo/Wiki-PacketTracker/assets/70243609/f4bf0833-5698-4c08-8d96-e6850eaf3c03)

Agora iremos na aba **Desktop** e abriremos o menu de **IP Configuration**.

![image](https://github.com/MtAraujo/Wiki-PacketTracker/assets/70243609/491b44fc-252e-4094-80ee-28573003d0f9)

Entrando em **IP Configuration** configuraremos o ip do servidor, o ip escolhido de classe A foi o **20.0.0.1** com a mascara de rede de classe A **255.0.0.0.** e gateway padrão **20.0.0.2**.

![image](https://github.com/MtAraujo/Wiki-PacketTracker/assets/70243609/a68ba579-ebcf-4947-9bc5-483e398a7934)

Agora iremos na aba **Services** e clicaremos no menu **DHCP**. Nessa aba configuraremos o serviço **DHCP** que será o serviço de endereçamento automático onde colocaremos o gateway padrão e o dns que pode ser util no futuro, também configuraremos qual será o ip inicial que o servidor ira distribuir, o escolhido foi o ip **20.0.0.10**, as máquinas serão configuradas iniciando nesse numero de ip.

![image](https://github.com/MtAraujo/Wiki-PacketTracker/assets/70243609/6bd5e790-adfe-4b9d-95aa-646d1723a261)

Depois de configurar o DHCP é só clicar em add e o servidor esta pronto.

## Testando o serviço automático de endereçamento

Colocaremos as 20 máquinas que utilizarão o serviço automático de endereçamento e utilizarei um **switch** para conectar as 20 máquinas ao servidor

![image](https://github.com/MtAraujo/Wiki-PacketTracker/assets/70243609/20e0f379-acfc-47a0-a751-81cc2de02b5f)

### Máquina 
### Máquina 
### Máquina 
