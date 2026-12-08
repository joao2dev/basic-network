# Lab 02 - Roteador sem fio doméstico

Configuração completa de uma rede doméstica no Cisco Packet Tracer: da entrada do cabo da operadora até os clientes com e sem fio acessando a internet.

![Topologia](topology.png.PNG)

## Cenário

Uma residência recebe internet e TV por cabo coaxial. O objetivo é montar a rede, configurar o roteador sem fio com segurança básica e garantir que todos os dispositivos acessem a internet.

## Dispositivos

| Dispositivo | Função | Conexão |
|---|---|---|
| Cable Splitter | Separa o sinal de internet do sinal de TV | Coaxial |
| Cable Modem | Recebe o serviço de internet da operadora | Coaxial / Ethernet |
| TV | Recebe o serviço de vídeo | Coaxial |
| Home Wireless Router | Gateway, servidor DHCP, switch e ponto de acesso | Ethernet / Wi-Fi |
| Office PC | Cliente com fio | Ethernet (Gi1) |
| Bedroom PC | Cliente com fio | Ethernet (Gi2) |
| Laptop | Cliente sem fio | Wi-Fi 2,4 GHz |

## O que foi feito

### 1. Infraestrutura física
- Divisor de cabo ligado ao modem (internet) e à TV (vídeo) via coaxial
- Modem conectado à porta Internet do roteador com cabo straight-through
- PCs conectados às portas do switch integrado do roteador

### 2. Configuração do roteador
- Acesso à interface web pelo gateway padrão, obtido via DHCP no Office PC
- Troca da senha padrão de administrador
- Limite do pool DHCP para 10 clientes

### 3. Rede sem fio
- Rádio de 2,4 GHz ativado
- SSID personalizado
- Segurança WPA2 Personal com senha forte

### 4. Testes de conectividade
- Laptop conectado ao Wi-Fi e recebendo IP via DHCP
- PCs configurados em DHCP
- Acesso a um servidor web externo validado a partir de todos os dispositivos

## Decisões de segurança

- **Troca da senha padrão:** credenciais de fábrica são públicas e estão entre as primeiras tentativas de um atacante.
- **Pool DHCP limitado:** a casa tem poucos dispositivos. Restringir a quantidade de IPs disponíveis reduz o número de clientes que podem entrar na rede, o que importa numa área com muitas redes vizinhas.
- **WPA2 Personal:** a opção de criptografia mais forte disponível nesse roteador. Rede aberta permite que qualquer pessoa próxima se conecte e intercepte tráfego.

## Aprendizados

- Como o DHCP entrega IP, máscara e gateway automaticamente aos clientes
- O papel do gateway padrão como saída da rede local para a internet
- Que um roteador doméstico acumula várias funções: roteador, switch, servidor DHCP e ponto de acesso
- Que segurança básica de rede depende de ações simples que muitas redes ainda ignoram

## Como abrir

Abra o arquivo `lab.pkt` no Cisco Packet Tracer.
