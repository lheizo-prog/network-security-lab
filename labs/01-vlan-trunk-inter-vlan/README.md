# LAB-01 — VLAN, Trunk e Inter-VLAN Routing

## Sobre o laboratório

Este foi o primeiro laboratório desenvolvido no projeto **Network Security Lab**.

O objetivo foi construir uma rede segmentada no **Cisco Packet Tracer**, utilizando duas VLANs distribuídas entre dois switches e permitindo posteriormente a comunicação entre essas redes através de um roteador.

Durante a implementação, foram colocados em prática conceitos estudados teoricamente, como **Ethernet, MAC Address, ARP, IPv4, VLAN, trunk, IEEE 802.1Q, gateway e roteamento**.

O principal objetivo não foi apenas fazer a rede funcionar, mas entender como cada componente participa do processo de comunicação.

---

## Objetivos

- Criar e configurar VLANs;
- Associar portas de acesso às respectivas VLANs;
- Distribuir as VLANs entre dois switches;
- Configurar um enlace trunk entre os switches;
- Compreender a utilização do IEEE 802.1Q;
- Configurar um enlace trunk entre switch e roteador;
- Configurar subinterfaces no roteador;
- Implementar Router-on-a-Stick;
- Implementar Inter-VLAN Routing;
- Validar a comunicação dentro das VLANs;
- Validar a comunicação entre VLANs;
- Observar a relação entre Layer 2 e Layer 3.

---

## Topologia

A rede foi construída utilizando:

- 8 computadores;
- 2 switches Cisco;
- 1 roteador Cisco;
- conexões Ethernet;
- 2 VLANs.

Cada switch possui 4 computadores conectados.

A topologia completa utilizada no laboratório está disponível em [`topology.png`](topology.png).

O arquivo original da simulação está disponível em [`lab.pkt`](lab.pkt).

---

## Organização da rede

A rede foi dividida em duas VLANs:

| VLAN | Nome     | Rede            |
| ---- | -------- | --------------- |
| 10   | USUARIOS | 192.168.10.0/24 |
| 20   | ADMIN    | 192.168.20.0/24 |

Cada VLAN possui quatro dispositivos finais.

Os endereços utilizados pelos hosts seguem o padrão:

| VLAN    | Hosts                         |
| ------- | ----------------------------- |
| VLAN 10 | 192.168.10.10 — 192.168.10.13 |
| VLAN 20 | 192.168.20.10 — 192.168.20.13 |

A distribuição das VLANs entre os dois switches permite testar tanto a comunicação local quanto o transporte de VLANs através do enlace trunk.

---

## Endereçamento IP

### VLAN 10 — USUARIOS

| Dispositivo | Endereço IP   | Máscara       | Gateway      |
| ----------- | ------------- | ------------- | ------------ |
| Host 1      | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| Host 2      | 192.168.10.11 | 255.255.255.0 | 192.168.10.1 |
| Host 3      | 192.168.10.12 | 255.255.255.0 | 192.168.10.1 |
| Host 4      | 192.168.10.13 | 255.255.255.0 | 192.168.10.1 |
| R1 G0/0.10  | 192.168.10.1  | 255.255.255.0 | —            |

### VLAN 20 — ADMIN

| Dispositivo | Endereço IP   | Máscara       | Gateway      |
| ----------- | ------------- | ------------- | ------------ |
| Host 1      | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |
| Host 2      | 192.168.20.11 | 255.255.255.0 | 192.168.20.1 |
| Host 3      | 192.168.20.12 | 255.255.255.0 | 192.168.20.1 |
| Host 4      | 192.168.20.13 | 255.255.255.0 | 192.168.20.1 |
| R1 G0/0.20  | 192.168.20.1  | 255.255.255.0 | —            |

---

## Configuração das VLANs

As VLANs 10 e 20 foram criadas nos dois switches:

```text
vlan 10
 name USUARIOS

vlan 20
 name ADMIN
```

As interfaces conectadas aos computadores foram configuradas como **access ports**, associando cada porta à VLAN correspondente.

Exemplo:

```text
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
```

```text
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 20
```

A mesma lógica foi aplicada às portas utilizadas pelos demais computadores.

---

## Trunk entre os switches

Como as VLANs precisavam ser transportadas entre os dois switches, o enlace entre **SW1 e SW2** foi configurado como trunk.

```text
interface GigabitEthernet0/1
 switchport mode trunk
```

A configuração foi realizada nos dois lados do enlace.

O trunk permite que as VLANs 10 e 20 compartilhem o mesmo enlace físico sem perder sua separação lógica.

Durante essa etapa foi aplicado o conceito de **IEEE 802.1Q**, utilizado para identificar a VLAN associada aos frames que atravessam o enlace trunk.

Esta foi a principal dificuldade encontrada durante o laboratório, pois a configuração de trunk entre switches ainda era um conceito que não havia sido praticado anteriormente. O processo de investigação e a solução aplicada estão documentados em [`troubleshooting.md`](troubleshooting.md).

---

## Trunk entre SW1 e R1

Depois de estabelecer o transporte das VLANs entre os switches, o enlace entre **SW1 e R1** também foi configurado como trunk.

Isso permite que as VLANs 10 e 20 sejam transportadas até o roteador através de uma única interface física.

---

## Router-on-a-Stick

O roteador foi configurado utilizando a técnica **Router-on-a-Stick**.

Foram criadas duas subinterfaces na interface física:

### VLAN 10

```text
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
```

### VLAN 20

```text
interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
```

Cada subinterface funciona como gateway da respectiva VLAN:

- `192.168.10.1` → VLAN 10;
- `192.168.20.1` → VLAN 20.

---

## Inter-VLAN Routing

Com o roteador configurado, foi possível estabelecer comunicação entre as redes:

- `192.168.10.0/24`;
- `192.168.20.0/24`.

Quando um host da VLAN 10 tenta acessar um host da VLAN 20, o dispositivo identifica que o destino está fora de sua própria rede e encaminha o tráfego para o gateway.

Por exemplo:

```text
Origem: 192.168.10.10
Destino: 192.168.20.10
Gateway: 192.168.10.1
```

O host utiliza ARP para descobrir o endereço MAC do gateway. O tráfego então atravessa o switch e o enlace trunk até chegar ao roteador.

O roteador identifica a rede de destino e encaminha o pacote através da subinterface correspondente à VLAN 20.

No segmento de destino, ocorre a resolução necessária para que o pacote seja entregue ao host correto.

Esse processo permitiu observar na prática como **MAC, ARP, VLAN, 802.1Q, IP e roteamento** trabalham em conjunto.

---

## Validação

Após concluir a configuração, foram realizados testes de conectividade em diferentes pontos da rede.

### Comunicação dentro da mesma VLAN

Foram realizados testes entre hosts pertencentes à VLAN 10 e entre hosts pertencentes à VLAN 20.

Esses testes permitiram validar:

- configuração das VLANs;
- associação das portas;
- transporte das VLANs entre os switches;
- funcionamento do trunk.

### Comunicação entre VLANs

Também foram realizados testes entre dispositivos pertencentes a VLANs diferentes.

Exemplo:

```text
192.168.10.10 → 192.168.20.10
```

O teste foi concluído com sucesso, confirmando o funcionamento do **Inter-VLAN Routing**.

---

## Verificação através do Cisco IOS

Durante a implementação, foram utilizados comandos de diagnóstico para validar a configuração dos equipamentos.

### VLANs

```text
show vlan brief
```

Utilizado para verificar as VLANs criadas e as portas associadas.

### Trunks

```text
show interfaces trunk
```

Utilizado para verificar o funcionamento dos enlaces trunk.

### Interfaces

```text
show ip interface brief
```

Utilizado para verificar o estado das interfaces e subinterfaces do roteador.

### Tabela de roteamento

```text
show ip route
```

Utilizado para verificar as redes conhecidas pelo roteador.

### Testes de conectividade

```text
ping <endereço-IP>
```

Utilizado para validar a comunicação entre os dispositivos.

---

## O que foi aprendido

Este laboratório permitiu transformar conceitos estudados teoricamente em uma implementação funcional.

A utilização de dois switches tornou necessário trabalhar com o transporte de VLANs através de um enlace trunk. Isso permitiu compreender melhor a diferença entre uma **access port**, utilizada pelos dispositivos finais, e uma **trunk port**, utilizada para transportar múltiplas VLANs.

A configuração do Router-on-a-Stick também permitiu compreender como uma única interface física pode atender diferentes redes através de subinterfaces e como o roteador atua como gateway e realiza o encaminhamento entre VLANs.

Outro ponto importante foi observar a relação entre Layer 2 e Layer 3 durante a comunicação:

- VLANs realizam a segmentação lógica em Layer 2;
- Ethernet utiliza endereços MAC para a comunicação local;
- ARP permite descobrir o endereço MAC correspondente a um endereço IPv4;
- trunk transporta múltiplas VLANs;
- 802.1Q identifica as VLANs no trunk;
- o gateway representa a saída de uma rede para outras redes;
- o roteador realiza o encaminhamento entre diferentes redes IP.

---

## Conceitos praticados

- IPv4;
- Ethernet;
- MAC Address;
- ARP;
- VLAN;
- Access Port;
- Trunk;
- IEEE 802.1Q;
- Default Gateway;
- Routing;
- Inter-VLAN Routing;
- Router-on-a-Stick;
- ICMP;
- Cisco IOS;
- Network Troubleshooting.

---

## Conclusão

O laboratório foi concluído com sucesso.

A infraestrutura possui duas VLANs distribuídas entre dois switches, com quatro hosts em cada VLAN. O enlace trunk permitiu transportar as VLANs entre os switches, enquanto o roteador foi utilizado para realizar o Inter-VLAN Routing.

Além de configurar os equipamentos, o laboratório ajudou a consolidar a compreensão do caminho percorrido pelos dados e da interação entre os protocolos e dispositivos envolvidos.

Este laboratório servirá como base para os próximos experimentos do projeto, que irão aumentar gradualmente a complexidade da rede e introduzir novos conceitos de **roteamento, controle de tráfego, troubleshooting e segurança de redes**.

---

## Arquivos

- [`VLAN.pkz`](lab.pkt) — arquivo da simulação no Cisco Packet Tracer.
- [`topology.png`](topology.png) — imagem da topologia utilizada.
- [`troubleshooting.md`](troubleshooting.md) — documentação da dificuldade encontrada durante a configuração do trunk e do processo utilizado para solucioná-la.
