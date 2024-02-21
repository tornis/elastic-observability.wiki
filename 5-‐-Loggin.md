### Instalação e Configuração do Filebeat

Filebeat é um shipper de logs leve, parte do Elastic Stack, usado para enviar logs de arquivos para o Elasticsearch ou Logstash. Ele é projetado para ser eficiente, confiável e fácil de configurar. O Filebeat monitora os arquivos de log ou locais que você especifica, coleta os logs e os encaminha para o Elasticsearch ou Logstash para indexação. Uma das principais vantagens do Filebeat é a sua capacidade de gerenciar backpressure, ou seja, ele regula a velocidade com que envia os logs, baseando-se na capacidade do destino em processá-los.

#### Pré-requisitos
- Um sistema Ubuntu (versão recomendada: 20.04 ou mais recente).
- Elasticsearch já configurado e em execução.

#### Passo 1: Download e Instalação do Filebeat

1. **Baixe o pacote do Filebeat**:
   Primeiro, vá até a [página de downloads do Elastic](https://www.elastic.co/downloads/beats/filebeat) para encontrar a URL do pacote mais recente. Substitua a URL no comando `wget` abaixo com a versão mais recente.
   ```bash
   wget https://artifacts.elastic.co/downloads/beats/filebeat/filebeat-8.12.1-amd64.deb
   ```

2. **Instale o pacote baixado**:
   ```bash
   sudo dpkg -i filebeat-8.12.1-amd64.deb
   ```

   Substitua `filebeat-8.12.1-amd64.deb` pelo nome do arquivo baixado.

#### Passo 2: Configuração do Filebeat

1. **Edite o arquivo de configuração do Filebeat** (`/etc/filebeat/filebeat.yml`):
   ```bash
   sudo nano /etc/filebeat/filebeat.yml
   ```

2. **Configure a saída para o Elasticsearch**:
   ```yaml
   output.elasticsearch:
     hosts: ["localhost:9200"]
     username: "seu_usuario"
     password: "sua_senha"
   ```

3. **Salve e feche o arquivo**.

#### Passo 3: Habilitar e Configurar o Módulo System

1. **Habilite o módulo system**:
   ```bash
   sudo filebeat modules enable system
   ```

#### Passo 4: Teste de Configuração e Saída

1. **Teste a configuração do Filebeat**:
   ```bash
   sudo filebeat test config
   ```

2. **Teste a conectividade com o Elasticsearch**:
   ```bash
   sudo filebeat test output
   ```

   Estes comandos ajudam a verificar se há erros na configuração e se o Filebeat pode se conectar ao Elasticsearch.

#### Passo 5: Carregar Templates no Elasticsearch

1. **Carregue o template do Filebeat no Elasticsearch**:
   ```bash
   sudo filebeat setup
   ```

#### Passo 6: Iniciar o Filebeat

1. **Inicie e habilite o Filebeat para iniciar na inicialização**:
   ```bash
   sudo systemctl start filebeat
   sudo systemctl enable filebeat
   ```

#### Verificação e Testes

1. **Verifique o status do Filebeat**:
   ```bash
   sudo systemctl status filebeat
   ```

2. **Verifique os logs do Filebeat para erros**:
   ```bash
   sudo journalctl -u filebeat
   ```

3. **Acesse o Kibana e verifique se os logs do sistema estão aparecendo no Elasticsearch**.

Lembre-se de substituir os endereços, usuários e senhas conforme necessário para corresponder à sua configuração do Elasticsearch.
