# Configuração de VLANs

## Introdução

VLAN (Virtual Local Area Network) é uma tecnologia utilizada para dividir uma rede física em redes lógicas independentes. Essa segmentação ajuda a organizar os dispositivos e separar o tráfego dos diferentes setores.

## VLANs do projeto

| ID | Nome | Setor |
|----|------|-------|
| 10 | ADMIN | Administração |
| 20 | FINANCEIRO | Financeiro |
| 30 | ATENDIMENTO | Atendimento |
| 40 | TI | Tecnologia da Informação |

## Finalidade da segmentação

A separação por VLAN permite:

- Organizar os computadores por setor.
- Separar logicamente o tráfego da rede.
- Facilitar a administração.
- Melhorar o controle da comunicação.
- Permitir configurações específicas para cada setor.

## Portas dos switches

As portas dos switches serão configuradas como access para conectar os computadores às suas VLANs correspondentes.

As conexões entre switches e os equipamentos responsáveis pelo roteamento poderão utilizar portas trunk, transportando o tráfego de diferentes VLANs.

## Comunicação

A comunicação entre VLANs diferentes depende de uma configuração de roteamento. Neste projeto, essa comunicação será planejada por meio do roteador, utilizando gateways específicos para cada rede.

## Conclusão

A configuração de VLANs é importante para a organização e segmentação da infraestrutura de rede, permitindo separar os setores de uma empresa de forma lógica e facilitar seu gerenciamento.
