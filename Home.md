# Treinamento de Elastic Observability

## Introdução a Observabilidade 
* O que é Observabilidade

## Instalando e Configurando Elastic Observability

* Instalação e Configuração Elasticsearch 
* Instalação e Configuração do Kibana 
* Habilitando a autenticação e segurança no Elasticsearch e Kibana 
* Instalação e Configuração da aplicação de exemplo (Standalone e Docker) 

## Logging 

* Instalação e configuração do Filebeat 
* Módulos do Filebeat 
* Configuração de coleta de logs do sistema operacional 
* Configuração de coleta de logs de aplicações 
* Habilitar e configurar módulos Filebeat para coletar as logs de um serviço específico 
* Configure e execute o Filebeat para coletar um determinado arquivo de log 
* Multiline no Filebeat para consolidar multiplas linhas e um único evento de log 
* Entendendo o módulo Logs no Kibana para analisar e responder perguntas sobre eventos de log coletados no Elasticsearch

## Processamento de Dados 

* Configurando um nó de ingestão 
* Configurando o Metricbeat ou Filebeat para usar um pipeline de ingestão 
* Entendendo Pipelines Ingest Node e processors como append, convert, date, dissect, dot expander, geoip, grok, fail, json, remove, rename, set, and split 
* Defina um pipeline de nó de ingestão que carregue dados de eventos de um índice Elasticsearch existente 
* Instalando e configurando o Logstash
* Definido pipelines de processamento no Logstash 

## Elastic APM 

* Introdução ao Elastic APM 
* Elastic APM e Sizing 
* Instalando e configurando APM para enviar dados a um cluster Elasticsearch 
* Habilitar RUM em um servidor APM 
* Entendendo o módulo APM em Kibana para analisar e responder perguntas sobre os dados APM coletados no Elasticsearch 
* Configurando o Elastic Agent APM em nossa aplicação exemplo 
* Analisando os dados da aplicação exemplo no Elastic APM 


## Trabalhando com Dados de Observabilidade 

* Detectando anomalias nos dados de observabilidade usando jobs de machine learning predefinidos 
* Criando Jobs de Machine Learning com Kibana em dados de observabilidade 
* Criando política de gerenciamento do ciclo de vida do índice para índices 
* Configurando alertas usando Kibana Alerts e Watcher 


## Kibana Extras
* Visão Observability
* Criando Dashboards 
* Queries