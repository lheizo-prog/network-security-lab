# LAB-02 — Roteamento Dinâmico com OSPF

## Sobre o laboratório

Este foi o segundo laboratório desenvolvido no projeto **Network Security Lab**.

O objetivo foi construir uma rede com três roteadores no **Cisco Packet Tracer**, cada um responsável por uma LAN própria, e interligá-los utilizando o protocolo de roteamento dinâmico **OSPF (Open Shortest Path First)**.

Diferente do primeiro laboratório, focado em segmentação de rede em Layer 2 (VLAN, trunk e Inter-VLAN Routing), este experimento avançou para o Layer 3, explorando como roteadores trocam informações de rota entre si automaticamente, sem a necessidade de rotas estáticas.

O principal objetivo não foi apenas fazer os roteadores se comunicarem, mas entender como o OSPF descobre vizinhos, troca informações de topologia e calcula o melhor caminho até cada rede.

---

## Objetivos

- Configurar três roteadores em uma topologia serial ponto a ponto;
- Configurar endereçamento IP nas interfaces LAN e WAN de cada roteador;
- Configurar DHCP para atribuição automática de endereços nas LANs;
- Habilitar o processo OSPF em cada roteador;
- Anunciar redes conectadas através do comando `network`;
- Compreender o conceito de área OSPF (`area 0`);
- Validar a formação de vizinhança OSPF entre os roteadores;
- Observar o aprendizado dinâmico de rotas na tabela de roteamento;
- Validar a comunicação entre hosts de LANs diferentes;
- Praticar o diagnóstico de problemas comuns em redes OSPF.

---

## Topologia

A rede foi construída utilizando:

- 3 roteadores Cisco (Router-PT);
- 3 switches PT, um conectado à LAN de cada roteador;
- 3 switches convencionais, um por LAN, cada um com múltiplos dispositivos finais;
- conexões seriais entre os roteadores;
- conexões Ethernet entre roteador, switch PT e switch convencional.

Os três roteadores estão conectados em **linha reta** (R1 — R2 — R3), com R2 posicionado no meio da topologia, possuindo dois links seriais (um para R1 e outro para R3) além de sua própria LAN.

```
                 [Switch conv. + hosts]
                          |
                    [Switch PT]
                          |
                     Fa0/0 (LAN)
                         R1
                      S2/0 |
                           | 10.0.1.0/30
                      S2/0 |
                         R2
                      S3/0 |
                           | 10.0.2.0/30
                      S2/0 |
                         R3
                     Fa0/0 (LAN)
                          |
                    [Switch PT]
                          |
                 [Switch conv. + hosts]
```

A topologia completa utilizada no laboratório está disponível em [`topology.png`](topology.png).

O arquivo original da simulação está disponível em [`lab2.pkt`](lab2.pkt).

---

## Organização da rede

A rede foi dividida em três LANs, uma por roteador:

| Roteador | Rede            | Interface LAN |
| -------- | --------------- | ------------- |
| R1       | 192.168.10.0/24 | Fa0/0         |
| R2       | 192.168.30.0/24 | Fa0/0         |
| R3       | 192.168.20.0/24 | Fa0/0         |

Os links entre roteadores utilizam sub-redes ponto a ponto `/30`:

| Link    | Rede        |
| ------- | ----------- |
| R1 ↔ R2 | 10.0.1.0/30 |
| R2 ↔ R3 | 10.0.2.0/30 |

---

## Endereçamento IP

| Roteador | Interface | Endereço IP  | Máscara         | Descrição    |
| -------- | --------- | ------------ | --------------- | ------------ |
| R1       | Fa0/0     | 192.168.10.1 | 255.255.255.0   | LAN de R1    |
| R1       | S2/0      | 10.0.1.1     | 255.255.255.252 | Link R1 ↔ R2 |
| R2       | S2/0      | 10.0.1.2     | 255.255.255.252 | Link R2 ↔ R1 |
| R2       | S3/0      | 10.0.2.2     | 255.255.255.252 | Link R2 ↔ R3 |
| R2       | Fa0/0     | 192.168.30.1 | 255.255.255.0   | LAN de R2    |
| R3       | S2/0      | 10.0.2.1     | 255.255.255.252 | Link R3 ↔ R2 |
| R3       | Fa0/0     | 192.168.20.1 | 255.255.255.0   | LAN de R3    |

Os hosts de cada LAN recebem endereço via **DHCP**, com gateway padrão apontando para a interface Fa0/0 do respectivo roteador.

---

## Configuração do DHCP

Cada roteador atua como servidor DHCP local para sua própria LAN, distribuindo endereços dentro da faixa da rede correspondente e definindo o gateway padrão como o IP da interface Fa0/0.

Exemplo de estrutura utilizada (replicada com os valores de cada roteador):

```text
ip dhcp pool LAN
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
```

A mesma lógica foi aplicada em R2 (`192.168.30.0/24`) e R3 (`192.168.20.0/24`).

---

## Configuração do OSPF

O processo OSPF foi configurado em **área única (`area 0`)** nos três roteadores, com o mesmo _process ID_ (`1`) — valor local a cada roteador, sem necessidade de coincidir entre eles.

### R1

```text
router ospf 1
 network 192.168.10.0 0.0.0.255 area 0
 network 10.0.1.0 0.0.0.3 area 0
```

### R2

```text
router ospf 1
 network 192.168.30.0 0.0.0.255 area 0
 network 10.0.1.0 0.0.0.3 area 0
 network 10.0.2.0 0.0.0.3 area 0
```

### R3

```text
router ospf 1
 network 192.168.20.0 0.0.0.255 area 0
 network 10.0.2.0 0.0.0.3 area 0
```

Cada linha `network` declara uma rede diretamente conectada ao roteador e a área OSPF à qual ela pertence. A _wildcard mask_ funciona como o inverso da máscara de sub-rede (`0.0.0.255` para `/24`, `0.0.0.3` para `/30`).

Esta foi a principal dificuldade encontrada durante o laboratório, especialmente no cálculo correto das wildcard masks e na garantia de que a mesma área estivesse configurada nas duas pontas de cada link. O processo de investigação e a solução aplicada estão documentados em [`troubleshooting.md`](troubleshooting.md).

---

## Formação de vizinhança e aprendizado de rotas

Após a configuração do OSPF nos três roteadores, cada um passou a anunciar suas redes conectadas e a descobrir dinamicamente as redes anunciadas pelos vizinhos.

Por exemplo, ao consultar a tabela de rotas em R1, as redes `192.168.30.0/24` (LAN de R2) e `192.168.20.0/24` (LAN de R3) passaram a aparecer automaticamente, marcadas com a letra `O` (rota aprendida via OSPF) — mesmo sem qualquer rota estática configurada manualmente.

Esse processo permitiu observar na prática como o OSPF forma adjacências (vizinhança), troca informações de estado de enlace (_link-state_) e calcula o melhor caminho (SPF — Shortest Path First) até cada rede da topologia.

---

## Validação

Após concluir a configuração, foram realizados testes de conectividade em diferentes pontos da rede.

### Vizinhança OSPF

Foi verificado se os roteadores formaram adjacência entre si, confirmando o estado `FULL` entre vizinhos diretamente conectados (R1↔R2 e R2↔R3).

### Comunicação dentro da mesma LAN

Foram realizados testes entre hosts pertencentes à mesma LAN, validando a configuração de DHCP e o endereçamento local.

### Comunicação entre LANs

Também foram realizados testes entre dispositivos pertencentes a LANs diferentes, atravessando os três roteadores.

Exemplo:

```text
192.168.10.10 → 192.168.20.10
```

O teste foi concluído com sucesso, confirmando o funcionamento do roteamento dinâmico via OSPF entre as três redes.

---

## Verificação através do Cisco IOS

Durante a implementação, foram utilizados comandos de diagnóstico para validar a configuração dos equipamentos.

### Vizinhança OSPF

```text
show ip ospf neighbor
```

Utilizado para verificar se os roteadores formaram adjacência (estado `FULL`) com seus vizinhos diretamente conectados.

### Processo OSPF

```text
show ip protocols
```

Utilizado para verificar um resumo do processo OSPF em execução, incluindo redes anunciadas e Router ID.

### Tabela de roteamento

```text
show ip route ospf
```

Utilizado para verificar as redes aprendidas dinamicamente via OSPF.

### Interfaces

```text
show ip interface brief
```

Utilizado para verificar o estado das interfaces de cada roteador.

### Testes de conectividade

```text
ping <endereço-IP>
```

Utilizado para validar a comunicação entre os dispositivos.

---

## O que foi aprendido

Este laboratório permitiu avançar do roteamento estático/local (praticado no LAB-01 com Inter-VLAN Routing) para o roteamento dinâmico entre múltiplos roteadores.

A configuração do OSPF em três roteadores tornou necessário compreender como o protocolo identifica vizinhos, troca informações de topologia e converge automaticamente para uma tabela de rotas consistente entre todos os dispositivos da rede.

Outro ponto importante foi observar a diferença entre configurar rotas manualmente e permitir que o protocolo de roteamento descubra e mantenha as rotas de forma automática — o que se torna essencial à medida que a rede cresce em número de dispositivos e redes.

Também foi possível consolidar conceitos como:

- área OSPF e sua importância na organização da topologia;
- wildcard mask e sua relação inversa com a máscara de sub-rede;
- adjacência (vizinhança) e os estados de formação (`FULL`, `2WAY`, `EXSTART`);
- diferença entre rotas conectadas, estáticas e dinâmicas;
- o papel do DHCP na atribuição automática de endereços em cada LAN.

---

## Conceitos praticados

- IPv4;
- Sub-redes ponto a ponto (/30);
- Wildcard Mask;
- DHCP;
- Roteamento dinâmico;
- OSPF (Open Shortest Path First);
- Área OSPF (Single-Area OSPF);
- Adjacência / Vizinhança OSPF;
- Link-State Routing;
- Shortest Path First (SPF);
- Default Gateway;
- ICMP;
- Cisco IOS;
- Network Troubleshooting.

---

## Conclusão

O laboratório foi concluído com sucesso.

A infraestrutura possui três roteadores interligados em linha, cada um com sua própria LAN e servidor DHCP local. O protocolo OSPF, configurado em área única, permitiu que os roteadores aprendessem dinamicamente as rotas para todas as redes da topologia, dispensando o uso de rotas estáticas.

Além de configurar os equipamentos, o laboratório ajudou a consolidar a compreensão do processo de formação de vizinhança OSPF e do cálculo automático do melhor caminho entre redes.

Este laboratório dá continuidade à progressão iniciada no LAB-01, avançando de uma rede segmentada em Layer 2 para uma rede roteada dinamicamente em Layer 3, servindo de base para os próximos experimentos do projeto, que irão aumentar gradualmente a complexidade da rede e introduzir novos conceitos de **múltiplas áreas OSPF, autenticação de roteamento, listas de acesso e segurança de redes**.

---

## Arquivos

- [`OSPF.pkz`](lab2.pkt) — arquivo da simulação no Cisco Packet Tracer.
- [`topology.png`](topology.png) — imagem da topologia utilizada.
- [`troubleshooting.md`](troubleshooting.md) — documentação das dificuldades encontradas durante a configuração do OSPF e o processo utilizado para solucioná-las.
