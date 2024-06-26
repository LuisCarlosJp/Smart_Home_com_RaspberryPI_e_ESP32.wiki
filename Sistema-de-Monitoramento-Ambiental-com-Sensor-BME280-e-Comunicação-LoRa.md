# **Descrição do Projeto: Sistema de Monitoramento Ambiental com Sensor BME280 e Comunicação LoRa**


Este projeto visa desenvolver um sistema de monitoramento ambiental utilizando o sensor BME280 para captura de dados meteorológicos (temperatura, umidade e pressão atmosférica). Os dados serão transmitidos sem fio para um gateway, Heltec ESP32 LoRa, que os encaminhará para um servidor baseado em Raspberry Pi. A partir daí, os dados serão armazenados em um banco de dados InfluxDB e visualizados em tempo real através do Grafana, utilizando Node-RED para a integração e automação dos processos.


## **Componentes Principais**

- **Sensor BME280**: Responsável pela medição de temperatura, umidade e pressão atmosférica.
- **Heltec ESP32 LoRa**: Atua como o gateway LoRa para transmitir os dados coletados pelo sensor para o Raspberry Pi.
- **Raspberry Pi**: Serve como servidor central onde os dados são recebidos, processados e armazenados.
- **Node-RED**: Facilita a integração entre os dispositivos e a automação de fluxos de dados.
- **InfluxDB**: Banco de dados de séries temporais utilizado para armazenar os dados coletados.
- **Grafana**: Plataforma de visualização que permite criar dashboards interativos para análise dos dados em tempo real.


## Funcionalidades do Projeto
- **Coleta de Dados**: O sensor BME280 realiza medições periódicas de temperatura, umidade e pressão atmosférica.
- **Transmissão via LoRa**: Os dados coletados são enviados pelo Heltec ESP32 LoRa para o Raspberry Pi.
- Armazenamento de Dados: Node-RED recebe os dados do LoRa e os insere no InfluxDB para armazenamento seguro.
- **Visualização em Tempo Real**: Grafana é configurado para acessar o InfluxDB e exibir dashboards com gráficos atualizados das condições ambientais.
- **Alertas e Notificações**: Utilizando Node-RED, podem ser configurados alertas baseados em condições específicas dos dados, como valores extremos de temperatura ou umidade.

## **Arquitetura**

