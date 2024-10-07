## Instalando e configurando a Aplicação Find Search

### Instalação da Aplicação Elasticflix
##### Passo 1: Requisitos Iniciais: 
Instalando pacotes iniciais: 

```bash 
sudo apt install git
``` 

#### Passo 2: Baixando o repositório Elasticflix:
```bash
cd /opt/elastic
git clone https://github.com/elastic/observability-examples.git
cd observability-examples/Elastiflix/
ls -la
```

#### Passo 3: Criando o ambiente virtual Python

```bash
python3 -m venv venv 
source venv/bin/activate
```

#### Passo 4: Instalando as Dependências: 

```bash
cd find_search 
pip install -r requirements.txt 
```

#### Passo 5: Iniciando a Aplicação 

```bash
python manage.py runserver 0.0.0.0:8080
```

#### Passo 6: Testando a aplicação 

Abra o navegador e acesso o endereço do servidor: 

[http://<seu_ip>:8080](http://<seu_ip>:8080)


