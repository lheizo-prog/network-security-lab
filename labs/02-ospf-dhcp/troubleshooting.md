# Troubleshooting — LAB-02

Durante este laboratório, a principal dificuldade encontrada foi a configuração do **OSPF entre os três roteadores**, mais especificamente o cálculo das **wildcard masks** e a formação da vizinhança entre eles. Até esse momento, eu já havia trabalhado com endereçamento IP e roteamento entre VLANs em um único roteador, mas ainda não tinha colocado em prática um protocolo de roteamento dinâmico entre múltiplos roteadores.

## Problema — Vizinhança OSPF não formava entre os roteadores

### O que aconteceu

Depois de configurar o endereçamento IP nas interfaces LAN e WAN dos três roteadores, tentei habilitar o OSPF e anunciar as redes conectadas em cada um deles.

Ao verificar a vizinhança, os roteadores não apareciam como conectados entre si — a tabela de rotas não trazia as redes remotas, apenas as redes diretamente conectadas a cada roteador.

Naquele momento, o endereçamento IP das interfaces estava correto, mas eu ainda não havia trabalhado anteriormente com o conceito de **wildcard mask** nem com a formação de adjacência entre roteadores OSPF.

### Investigação

A primeira etapa foi verificar se as interfaces dos roteadores estavam ativas, usando:

```text
show ip interface brief
```

Depois de confirmar que todas as interfaces estavam `up/up`, percebi que o problema não estava na camada física, e sim na configuração do processo OSPF em si.

Revisando os comandos `network` que eu havia digitado, notei que estava usando a **máscara de sub-rede normal** em vez da wildcard mask — por exemplo, `255.255.255.252` em vez de `0.0.0.3` nos links seriais entre os roteadores.

Foi nesse momento que estudei e apliquei o conceito de **wildcard mask**, entendendo que ela funciona como o inverso da máscara de sub-rede.

### Solução

Cada linha `network` do OSPF precisava usar a wildcard mask correta, correspondente à rede que estava sendo anunciada:

```text
router ospf 1
 network 10.0.1.0 0.0.0.3 area 0
```

Também confirmei que a mesma **área** (`area 0`) estava configurada nos dois lados de cada link, já que uma diferença de área impede a formação da vizinhança mesmo com o endereçamento correto.

Depois de corrigir as wildcard masks nos três roteadores, utilizei:

```text
show ip ospf neighbor
```

para verificar se a vizinhança havia sido formada.

### Resultado

Após a correção, os roteadores passaram a se reconhecer como vizinhos, com o estado `FULL` aparecendo entre R1↔R2 e R2↔R3.

A tabela de rotas passou a exibir as redes remotas, marcadas com a letra `O`, confirmando que o OSPF estava aprendendo dinamicamente as rotas para as LANs dos outros roteadores.

### O que aprendi

Essa foi a principal aprendizagem prática deste laboratório.

Eu já entendia teoricamente que o OSPF anuncia redes conectadas entre roteadores, mas ainda não havia trabalhado com a necessidade de calcular corretamente a wildcard mask nem com o processo de formação de adjacência.

Na prática, percebi que:

- a wildcard mask é o inverso da máscara de sub-rede, e não a mesma máscara usada no endereçamento IP;
- dois roteadores só formam vizinhança OSPF se estiverem na mesma área;
- interfaces `up/up` e endereçamento correto não garantem, sozinhos, que o OSPF vá funcionar — o processo de roteamento tem sua própria configuração;
- o comando `show ip ospf neighbor` é o ponto de partida para confirmar se a adjacência foi formada;
- rotas aprendidas dinamicamente só aparecem na tabela de roteamento depois que a vizinhança está `FULL`.

A partir desse laboratório, o conceito de wildcard mask e de adjacência OSPF deixou de ser apenas teórico e passou a fazer parte da minha experiência prática com configuração de redes Cisco.
