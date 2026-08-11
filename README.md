# Network Security Lab

Laboratório prático voltado ao estudo de **Redes de Computadores e Cybersecurity**, utilizando ambientes simulados para desenvolver conhecimentos de infraestrutura, protocolos, segmentação, roteamento, troubleshooting e segurança de redes.

O projeto tem como objetivo transformar conceitos estudados teoricamente em **cenários práticos reproduzíveis e documentados**, utilizando o Cisco Packet Tracer como principal ferramenta de simulação.

---

## Objetivos

* Desenvolver fundamentos sólidos de redes de computadores.
* Compreender o funcionamento do tráfego em diferentes camadas da rede.
* Praticar configuração de dispositivos Cisco.
* Implementar e testar VLANs e segmentação de redes.
* Trabalhar com trunking e IEEE 802.1Q.
* Implementar roteamento entre redes.
* Desenvolver capacidade de troubleshooting.
* Explorar conceitos de segurança aplicados à infraestrutura de redes.
* Criar uma base de conhecimento aplicável a ambientes de SOC e Cybersecurity.

---

## Tecnologias e conceitos

### Networking

* IPv4
* IPv6
* Ethernet
* MAC Address
* ARP
* ICMP
* TCP
* UDP
* HTTP/HTTPS
* NAT
* Subnetting
* Routing
* VLAN
* Trunk
* IEEE 802.1Q
* Inter-VLAN Routing
* Access Control Lists (ACL)
* Static Routing
* OSPF

### Ferramentas

* Cisco Packet Tracer
* Cisco IOS

---

## Estrutura do projeto

```text
network-security-lab/
│
├── README.md
│
└── labs/
    │
    ├── 01-vlan-trunk-inter-vlan/
    │   ├── README.md
    │   ├── topology.png
    │   ├── lab.pkt
    │   └── troubleshooting.md
    │
    ├── 02-static-routing/
    │
    ├── 03-ospf/
    │
    ├── 04-acl/
    │
    └── ...
```

Cada laboratório possui sua própria documentação, contendo o objetivo do cenário, topologia, endereçamento, configurações, testes realizados, problemas encontrados e soluções aplicadas.

---

## Laboratórios

| Lab | Tema                             | Status    |
| --- | -------------------------------- | --------- |
| 01  | VLAN, Trunk e Inter-VLAN Routing | Concluído |
| 02  | Static Routing                   | Planejado |
| 03  | OSPF                             | Planejado |
| 04  | ACL e controle de tráfego        | Planejado |
| 05  | Network Segmentation             | Planejado |
| 06  | Network Troubleshooting          | Planejado |
| 07  | Security Scenarios               | Planejado |

A lista será atualizada conforme novos laboratórios forem desenvolvidos.

---

## Metodologia

Os laboratórios seguem um processo baseado em:

```text
Conceito teórico
      ↓
Implementação
      ↓
Teste
      ↓
Validação
      ↓
Troubleshooting
      ↓
Documentação
```

Além de configurar os equipamentos, os cenários são utilizados para compreender **por que a comunicação funciona ou falha**, analisando aspectos como endereçamento IP, MAC, ARP, VLANs, trunking, gateways e tabelas de roteamento.

Quando possível, falhas são introduzidas deliberadamente para desenvolver habilidades de diagnóstico.

---

## Relação com Cybersecurity

O conhecimento de redes é utilizado como fundamento para estudos posteriores em Cybersecurity.

A evolução planejada do projeto é:

```text
Networking
    ↓
Network Administration
    ↓
Network Security
    ↓
Security Monitoring
    ↓
SOC / SIEM
    ↓
Incident Investigation
```

Os conhecimentos desenvolvidos neste repositório também serão relacionados a outros laboratórios de segurança, incluindo ambientes com **Linux, Kali Linux e Wazuh**, permitindo estudar a relação entre infraestrutura de rede, geração de eventos e monitoramento de segurança.

---

## Objetivo profissional

Este projeto faz parte de uma formação prática direcionada à área de **Cybersecurity**, com interesse especial em:

* Security Operations Center (SOC)
* Security Monitoring
* Network Security
* Incident Detection
* Incident Response
* Digital Investigation

A intenção é construir conhecimento de forma progressiva, documentando não apenas os resultados obtidos, mas também os problemas encontrados durante a implementação e o processo utilizado para solucioná-los.

---

## Status

**Em desenvolvimento.**

Novos laboratórios serão adicionados progressivamente conforme o avanço dos estudos de Redes e Cybersecurity.
