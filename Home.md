# **Descrição do Projeto: Smart home com Raspberry Pi, ESP32**


Este projeto visa desenvolver um sistema de monitoramento utilizando o sensor BMP280 para captura de dados meteorológicos (temperatura,pressão). Os dados serão transmitidos sem fio para um gateway, Heltec ESP32 LoRa, que os encaminhará para um servidor baseado em Raspberry Pi. A partir daí, os dados serão armazenados em um banco de dados InfluxDB e visualizados em tempo real através do Grafana, utilizando Node-RED para a integração e automação dos processos.


## **Componentes Principais**

- **Sensores**: Responsável pela medição de temperatura, umidade e pressão atmosférica.
- **Controle led**: Representa um disposito que pode ser ligado ou desligado por aplicativo
- **ESP32**: Serve para transmitir os dados coletados pelo sensor para o Raspberry Pi.
- **Raspberry Pi**: Serve como servidor central onde os dados são recebidos, processados e armazenados.
- **Node-RED**: Facilita a integração entre os dispositivos e a automação de fluxos de dados.
- **InfluxDB**: Banco de dados de séries temporais utilizado para armazenar os dados coletados.
- **Grafana**: Plataforma de visualização que permite criar dashboards interativos para análise dos dados em tempo real.
- **Aplicativo**: Controle e consulta dos dados dos sensores.


## Funcionalidades do Projeto
- **Coleta de Dados**: O sensor BMP180 realiza medições periódicas de temperatura e pressão.
- **Transmissão via MQTT**: Os dados coletados são enviados pelo Heltec ESP32 para o Raspberry Pi.
- Armazenamento de Dados: Node-RED recebe os dados do LoRa e os insere no InfluxDB para armazenamento seguro.
- **Visualização em Tempo Real**: Grafana é configurado para acessar o InfluxDB e exibir dashboards com gráficos atualizados das condições ambientais.
- **Alertas e Notificações**: Utilizando Node-RED, podem ser configurados alertas baseados em condições específicas dos dados, como valores extremos de temperatura.

## **Arquitetura**
![Smart-Home-Project-Overview](https://github.com/LuisCarlosJp/Smart_Home_com_RaspberryPI_e_ESP32/assets/95140960/2e743c86-9401-47d5-97aa-436e1c465660)
