# Comunicação entre VLANs

## 1. Introdução

Cada VLAN representa uma rede lógica separada. Por padrão, dispositivos de VLANs diferentes não se comunicam diretamente por meio de um switch de camada 2.

## 2. Objetivo

Permitir a comunicação entre os setores da rede quando necessário, utilizando um roteador para encaminhar os pacotes entre as redes.

## 3. Método utilizado

O projeto prevê o uso do método Router-on-a-Stick, no qual uma interface física do roteador pode trabalhar com subinterfaces configuradas para diferentes VLANs.

## 4. Gateways

Cada VLAN terá seu próprio gateway:

- VLAN 10: 192.168.10.1
- VLAN 20: 192.168.20.1
- VLAN 30: 192.168.30.1
- VLAN 40: 192.168.40.1

## 5. Funcionamento

Quando um computador precisa enviar dados para outra VLAN, o pacote é encaminhado ao gateway configurado.

O roteador analisa o destino e encaminha o tráfego para a rede correspondente, se houver configuração e permissão adequadas.

## 6. Segurança e organização

A segmentação permite organizar os setores e criar controles para limitar ou permitir a comunicação entre redes.

## 7. Conclusão

A comunicação entre VLANs permite integrar setores distintos da empresa mantendo sua separação lógica, desde que o roteamento esteja configurado corretamente.
