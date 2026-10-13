# Bem Vindo ao Tiot

Olá! Esse é um projeto de TCC do curso de Engenharia da Computação - UNOESC.

O objetivo foi desenvolver um dispositivo para monitorar as etapas de fermentação e maturação da cerveja, auxiliando o cervejeiro artesanal para poder tomar ações e visualizar o estado da produção remotamente através de um celular android. Esse recurso trouxe a possibilidade do cervejeiro visualizar o gráfico de uma produção já feita.

## Organização do Projeto

Foi separado em 3 repositórios, sendo eles:
  - O primeiro para o desenvolvimento mobile que foi desenvolvido para a plataforma Android.
  - O segundo para o desenvolvimento da placa onde contém o firmware e os arquivos shc da placa.
  - O terceiro para os servidores, sendo um servidor express usado como api para os dados e outro um broker MQTT.

| # | Repositório |
| ------ | ------ |
| Mobile | https://github.com/WillianAgostini/Tiot-app |
| Hardware | https://github.com/WillianAgostini/Tiot-hardware |
| Servidor | https://github.com/WillianAgostini/Tiot-server |


# Tiot-hardware

Diagrama do desenvolvimento.

![](https://github.com/WillianAgostini/Tiot-hardware/blob/master/diagram.png)

## Organização do Projeto

- Tiot-firmware
    -  Desenvolvido com platformio
- shc
    -  Desenvolvido com Kicad
- mqtt-node
    - Desenvolvido como uma plataforma de teste, simulando o comportamento do hardware
    
