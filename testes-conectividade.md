# Testes de Conectividade

## 1. Objetivo

Os testes de conectividade são utilizados para verificar se os dispositivos da rede conseguem se comunicar corretamente.

## 2. Comando Ping

O comando ping permite verificar se um dispositivo consegue alcançar outro através da rede.

O comando envia pacotes de teste e verifica se há respostas do dispositivo de destino.

## 3. Testes planejados

- Verificar a comunicação entre computadores da mesma VLAN.
- Verificar o acesso ao gateway de cada setor.
- Testar a comunicação entre VLANs diferentes.
- Identificar possíveis falhas de conectividade.

## 4. Resultados esperados

Espera-se que os computadores da mesma VLAN consigam se comunicar, desde que estejam corretamente configurados.

A comunicação entre VLANs dependerá da configuração do roteamento no roteador.

## 5. Possíveis problemas

Durante os testes, podem ocorrer problemas como:

- Endereço IP configurado incorretamente.
- Máscara de sub-rede incorreta.
- Gateway padrão incorreto.
- VLAN incorreta na porta do switch.
- Falha na configuração de trunk.
- Interface desativada.

## 6. Solução de problemas

Para identificar problemas, devem ser conferidos os endereços IP, gateways, configurações das VLANs, portas dos switches e interfaces do roteador.

## 7. Conclusão

Os testes de conectividade ajudam a validar o funcionamento da rede e permitem identificar erros de configuração, garantindo que a infraestrutura esteja funcionando conforme planejado.
