## Instalando e configurando a Aplicação Find Search

### Instalação da Aplicação Find Search
##### Passo 1: Requisitos Iniciais: 
Instalando pacotes iniciais: 

```bash 
sudo apt install git python3-venv 
``` 

#### Passo 2: Baixando a aplicação Find Search:
```bash
cd ~
wget https://github.com/tornis/datasets/raw/master/find_search.tar.gz 
tar zxfv find_search.tar.gz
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


