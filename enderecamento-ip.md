# Plano de Endereçamento IP

## 1. Introdução

O endereçamento IP é utilizado para identificar os dispositivos conectados à rede e permitir a comunicação entre eles.

Neste projeto, cada setor possui uma rede específica, relacionada à sua VLAN.

## 2. Redes utilizadas

| Setor | VLAN | Rede IP | Gateway |
|---|---:|---|---|
| Administração | 10 | 192.168.10.0/24 | 192.168.10.1 |
| Financeiro | 20 | 192.168.20.0/24 | 192.168.20.1 |
| Atendimento | 30 | 192.168.30.0/24 | 192.168.30.1 |
| TI | 40 | 192.168.40.0/24 | 192.168.40.1 |

## 3. Endereços dos computadores

Os computadores receberão endereços IP de acordo com o setor ao qual pertencem.

- Administração: 192.168.10.x
- Financeiro: 192.168.20.x
- Atendimento: 192.168.30.x
- TI: 192.168.40.x

## 4. Máscara de sub-rede

A máscara utilizada será:

255.255.255.0

Essa máscara corresponde ao prefixo /24, permitindo endereços de host dentro de cada rede.

## 5. Gateways

Cada VLAN possuirá um gateway próprio, configurado no roteador, para possibilitar a comunicação com outras redes quando permitido.

## 6. Conclusão

O planejamento de endereçamento IP facilita a organização dos dispositivos, evita conflitos de endereços e permite identificar a rede de cada setor.
