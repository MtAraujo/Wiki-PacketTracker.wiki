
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

Agora iremos verificar se o serviço automático de endereçamento esta funcionando.

### Máquina 1

![image](https://github.com/MtAraujo/Wiki-PacketTracker/assets/70243609/f754974a-214b-4837-9afd-d61e325c1711)

### Máquina 2

![image](https://github.com/MtAraujo/Wiki-PacketTracker/assets/70243609/39d19139-fa63-475f-8d6f-c644d4595482)

### Máquina 3

![image](https://github.com/MtAraujo/Wiki-PacketTracker/assets/70243609/ecd39edb-147e-48c5-94ac-a33faae9a7b8)

### Máquina 4

![image](https://github.com/MtAraujo/Wiki-PacketTracker/assets/70243609/7d39ab89-97eb-41e3-b1ce-07bdcab543ea)

### Máquina 5

![image](https://github.com/MtAraujo/Wiki-PacketTracker/assets/70243609/aa56b969-d4a3-471a-a8bb-3c126e69002c)

### Máquina 6

![image](https://github.com/MtAraujo/Wiki-PacketTracker/assets/70243609/179fa89b-4af8-4fcf-9d05-68606c131575)

### Máquina 7

![image](https://github.com/MtAraujo/Wiki-PacketTracker/assets/70243609/68af2a3c-274d-43e1-8b48-cc2d58ef62c9)

### Máquina 8

![image](https://github.com/MtAraujo/Wiki-PacketTracker/assets/70243609/da54fad5-f081-49a2-ad88-f366be129ecd)

### Máquina 9

![image](https://github.com/MtAraujo/Wiki-PacketTracker/assets/70243609/9a74df59-7c4d-4e6a-86b9-c697e4dad408)

### Máquina 10

![image](https://github.com/MtAraujo/Wiki-PacketTracker/assets/70243609/a3624aeb-2003-47b1-a4a5-326bfc080ef4)

### Máquina 11

![image](https://github.com/MtAraujo/Wiki-PacketTracker/assets/70243609/05109c83-29a1-4fc4-a846-d361697c63ae)

### Máquina 12

![image](https://github.com/MtAraujo/Wiki-PacketTracker/assets/70243609/fddc6864-51ed-494f-b0ca-684203418a3c)

### Máquina 13

![image](https://github.com/MtAraujo/Wiki-PacketTracker/assets/70243609/62670218-e397-4e6a-b93b-62c2d695303b)

### Máquina 14

![image](https://github.com/MtAraujo/Wiki-PacketTracker/assets/70243609/cae49b58-a181-4bf6-a27a-cc341244d126)

### Máquina 15

![image](https://github.com/MtAraujo/Wiki-PacketTracker/assets/70243609/1c2af83f-7a1d-4309-af2d-5f13a3409937)

### Máquina 16

![image](https://github.com/MtAraujo/Wiki-PacketTracker/assets/70243609/2218ea56-c89f-4e97-9c48-2880ec516d69)

### Máquina 17

![image](https://github.com/MtAraujo/Wiki-PacketTracker/assets/70243609/a6126e39-d3d7-4ce4-b4ce-2fb2345f50e3)

### Máquina 18

![image](https://github.com/MtAraujo/Wiki-PacketTracker/assets/70243609/da12c0b8-b93b-4f7b-9452-48c26baf1aaa)

### Máquina 19

![image](https://github.com/MtAraujo/Wiki-PacketTracker/assets/70243609/493fda1a-03d3-4b52-ad9d-4af8ba31ae18)

### Máquina 20

![image](https://github.com/MtAraujo/Wiki-PacketTracker/assets/70243609/fdafa4ad-91b8-4165-83c6-69b691e50817)

## Utilizando o comando ping para testar conexão

### Máquina 20 ping na máquina 1(20.0.0.10) 

![image](https://github.com/MtAraujo/Wiki-PacketTracker/assets/70243609/7582eb1e-f4ea-4a65-8642-3e9146a35e0f)

### Máquina 20 ping no servidor(20.0.0.1)

![image](https://github.com/MtAraujo/Wiki-PacketTracker/assets/70243609/6f486752-1d96-41bb-968c-dedea7b63376)

## Construindo a rede sem fio

Pegaremos 2 roteadores wireless e 5 laptops na aba de devices no packet tracker.

![image](https://github.com/MtAraujo/Wiki-PacketTracker/assets/70243609/130afcfb-5b62-4faf-ae8a-e8a267d48c79)

![image](https://github.com/MtAraujo/Wiki-PacketTracker/assets/70243609/21e7025e-cc57-43bc-ba00-dbe889919512)

Nesta imagem os roteadores ja estão conectados, mas ensinarei a configura-los em seguida


