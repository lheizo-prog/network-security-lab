# Troubleshooting — LAB-01

Durante este laboratório, a principal dificuldade encontrada foi a configuração do **trunk entre os switches**. Até esse momento, eu já havia trabalhado com VLANs em um único switch, mas ainda não tinha colocado em prática a comunicação das mesmas VLANs através de dois switches.

## Problema — Configuração do trunk entre os switches

### O que aconteceu

Depois de configurar as VLANs nos dois switches, tentei estabelecer comunicação entre dispositivos que pertenciam à mesma VLAN, mas estavam conectados a switches diferentes.

A comunicação não funcionava como esperado.

Naquele momento, a configuração das VLANs nos switches estava correta, mas eu ainda não havia trabalhado anteriormente com a configuração de um enlace trunk.

### Investigação

A primeira etapa foi verificar se as VLANs estavam criadas nos dois switches e se as portas dos computadores estavam associadas às VLANs corretas.

Depois de confirmar essas configurações, percebi que o problema estava no enlace responsável por conectar os dois switches.

Foi nesse momento que estudei e apliquei o conceito de **trunking**.

### Solução

O enlace entre os switches precisava ser configurado como uma porta trunk para que pudesse transportar mais de uma VLAN pelo mesmo enlace físico.

A configuração utilizada foi:

```text
interface GigabitEthernet0/1
 switchport mode trunk
```

A configuração foi realizada nos dois lados do enlace.

Depois disso, utilizei:

```text
show interfaces trunk
```

para verificar se a interface estava operando como trunk.

### Resultado

Após a configuração do trunk, os dispositivos pertencentes à mesma VLAN, mesmo estando conectados a switches diferentes, conseguiram se comunicar normalmente.

Também foi possível manter a separação entre as VLANs durante o transporte pelo enlace.

### O que aprendi

Essa foi a principal aprendizagem prática deste laboratório.

Eu já entendia teoricamente que uma VLAN representa um segmento lógico de Layer 2, mas ainda não havia trabalhado com a necessidade de transportar essa mesma VLAN entre diferentes switches.

Na prática, percebi que:

- uma VLAN pode existir em mais de um switch;
- os switches precisam de um enlace adequado para transportar essas VLANs;
- uma porta access está associada a uma VLAN específica;
- uma porta trunk pode transportar múltiplas VLANs;
- o trunk é fundamental para manter a segmentação das VLANs quando elas precisam atravessar diferentes switches.

A partir desse laboratório, o conceito de trunk deixou de ser apenas teórico e passou a fazer parte da minha experiência prática com configuração de redes Cisco.
