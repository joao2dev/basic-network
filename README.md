# Lab: Rede local básica no Cisco Packet Tracer

## Objetivo

Montar uma rede local no Cisco Packet Tracer, configurar o endereçamento IP e validar a conectividade entre os dispositivos.

## Topologia

![Topologia da rede](imagens/topologia-certa.PNG)

## Equipamentos

- 1 router (modelo: ISR4331)
- 1 switch (modelo: 2960 IOS15)
- 1 servidor
- 1 PC
- 1 laptop

Versão do Packet Tracer: 9.0.1

## Endereçamento IP

| Dispositivo | Interface | IP | Máscara | Gateway |
|---|---|---|---|---|
| Router R1 | GigabitEthernet0/0/0 | 192.168.1.1 | 255.255.255.0 | - |
| Servidor | Switch Fa0/4 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| PC | Switch Fa0/1 | 192.168.1.20 | 255.255.255.0 | 192.168.1.1 |
| Laptop | Switch Fa0/2 | 192.168.1.21 | 255.255.255.0 | 192.168.1.1 |

## Configuração

- [Configuração do router](configs/router.txt)
- [Configuração do switch](configs/switch.txt)

## Testes e resultados

### Interfaces do router

A interface GigabitEthernet0/0/0 está `up/up`. As demais não são usadas e permanecem desligadas.

![Saída do show ip interface brief](imagens/show-ip-interface-brief.PNG)

### Ping do PC para o servidor

Confirma a conectividade com o servidor na rede local.

![Ping do PC para o servidor](imagens/ping-pc-servidor.PNG)

### Ping do laptop para o servidor

![Ping do laptop para o servidor](imagens/ping-laptop-servidor.PNG)

### Ping do PC para o router
Confirma a conectividade com o gateway.

![Ping do PC para o router](imagens/ping-pc-router.PNG)

### Acesso HTTP pelo navegador

Confirma que o serviço web do servidor responde.

![Acesso ao servidor pelo navegador](imagens/navegador-servidor.PNG)

### Router desligado
![Ping para o servidor com o router desligado](imagens/ping-router-desligado.PNG)

| Destino | Resultado | Conclusão |
|---|---|---|
| 192.168.1.1 (router) | 100% de perda | O gateway está fora do ar |
| 192.168.1.10 (servidor) | 0% de perda | O tráfego local não passa pelo router |

![Ping para o gateway com o router desligado](imagens/ping-router-desligado-gateway.PNG)

O servidor continuou respondendo porque está na mesma rede do computador de origem. A comunicação passa apenas pelo switch, e o router só é necessário para alcançar outras redes.


## Problemas e soluções

**Problema:** a aula era uma introdução ao programa e mostrava apenas os equipamentos e o cabeamento, sem a configuração de IP.

**Solução:** fui além da aula, configurei o endereçamento dos dispositivos e testei a conectividade.

## O que aprendi

- Camada física: equipamentos, cabos e portas
- Configuração de IP, máscara e gateway
- Uso da CLI do router
- Verificação das interfaces com `show ip interface brief`
- Salvamento da configuração de inicialização com `copy running-config startup-config`
- Diferença entre comunicação na rede local e dependência do gateway

## Como reproduzir

1. Abra o arquivo [lab.pkt](topologia/lab.pkt) no Cisco Packet Tracer.
2. Aguarde os links ficarem verdes.
3. No PC, abra o Command Prompt e execute `ping 192.168.1.10`.
4. No Web Browser, acesse `http://192.168.1.10`.

## Próximos passos

- Configurar `enable secret` e senha no console
- Configurar acesso remoto com SSH
- Mover o servidor para outra rede e testar o roteamento
