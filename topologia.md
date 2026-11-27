# Topologia da Rede

## 1. Visão geral

A rede foi planejada para representar o ambiente de uma empresa, dividida em setores para facilitar a organização, o gerenciamento e a comunicação dos dispositivos.

A estrutura utiliza um roteador, switches e computadores, com segmentação lógica por VLAN.

## 2. Estrutura dos setores

A rede está dividida nos seguintes setores:

- Administração – VLAN 10
- Financeiro – VLAN 20
- Atendimento – VLAN 30
- Tecnologia da Informação (TI) – VLAN 40

## 3. Equipamentos da topologia

- 1 roteador Cisco 2911
- 2 switches Cisco 2960-24TT
- 16 computadores
- Cabos Ethernet para interconexão

## 4. Organização lógica

O roteador será responsável pelo encaminhamento de tráfego entre as redes.

Os switches serão utilizados para conectar os computadores e organizar as portas de acordo com cada VLAN.

A conexão entre os switches e o roteador permitirá a comunicação entre os diferentes setores, conforme as configurações de rede.

## 5. Segmentação da rede

A utilização de VLANs permite separar os dispositivos em redes lógicas distintas, mesmo que estejam conectados à mesma infraestrutura física.

Essa separação contribui para:

- Melhor organização da rede.
- Redução de tráfego desnecessário.
- Facilidade de administração.
- Maior controle sobre a comunicação entre setores.

## 6. Comunicação entre VLANs

A comunicação entre VLANs será realizada por meio de configuração de roteamento, permitindo que diferentes setores se comuniquem quando necessário.

O roteador será configurado para atender às redes segmentadas, utilizando gateways específicos para cada VLAN.

## 7. Testes

Após a configuração, serão realizados testes de conectividade utilizando o comando ping para verificar:

- Comunicação entre computadores da mesma VLAN.
- Comunicação entre setores diferentes.
- Conectividade com os gateways.
- Funcionamento da segmentação de rede.

## 8. Conclusão

A topologia proposta permite visualizar a estrutura de uma rede empresarial segmentada, utilizando equipamentos Cisco e VLANs.

O projeto auxilia na compreensão de conceitos de infraestrutura de redes, organização lógica, endereçamento IP e comunicação entre dispositivos.
