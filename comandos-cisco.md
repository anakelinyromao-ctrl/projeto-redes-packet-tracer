# Comandos Cisco

## 1. Acessar o modo privilegiado

enable

## 2. Acessar o modo de configuração

configure terminal

## 3. Criar VLANs

vlan 10
name ADMIN

vlan 20
name FINANCEIRO

vlan 30
name ATENDIMENTO

vlan 40
name TI

## 4. Configurar porta de acesso

interface fastEthernet 0/1
switchport mode access
switchport access vlan 10

## 5. Configurar porta trunk

interface gigabitEthernet 0/1
switchport mode trunk

## 6. Verificar VLANs

show vlan brief

## 7. Verificar interfaces

show ip interface brief

## 8. Salvar configurações

copy running-config startup-config
