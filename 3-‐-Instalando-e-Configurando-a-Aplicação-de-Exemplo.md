## Instalando e configurando o Banco de Dados
Para o nosso exemplo iremos instalar e configurar o Mysql como banco de dados de nossa aplicação de exemplo. Para isso siga os passos abaixo: 
  
#### Passo 1: Instale o MySQL Server
Agora, instale o pacote MySQL Server com o seguinte comando:

```bash
sudo apt install mysql-server
```

Durante a instalação, você pode ser solicitado a definir uma senha para o usuário root do MySQL. No entanto, algumas versões mais recentes do MySQL usam um plugin de autenticação que não requer uma senha.

#### Passo 2: Verifique o Serviço MySQL
Verifique se o serviço MySQL está ativo com o seguinte comando:

```bash
sudo systemctl status mysql.service
```

Você deve ver uma saída indicando que o serviço está ativo e em execução.

#### Passo 3: Criar o banco de dados Car Rental System
Para acessar o console do MySQL, digite:

```bash
sudo mysql
```
Uma vez dentro do console do MySQL, use o seguinte comando para alterar a senha:

```sql
CREATE DATABASE nmt_fleet_manager CHARACTER SET 'utf8mb4' COLLATE 'utf8mb4_general_ci';
CREATE DATABASE nmt_fleet_manager_test CHARACTER SET 'utf8mb4' COLLATE 'utf8mb4_general_ci';
```

#### Passo 5: Criar Usuário, Senha e atribuindo Permissão da aplicação no Mysql

```sql
CREATE USER 'nmt_fleet_manager'@'localhost' IDENTIFIED WITH mysql_native_password BY 'Fleet2019S2'; 

GRANT ALL PRIVILEGES ON nmt_fleet_manager.* TO 'nmt_fleet_manager'@'localhost';

GRANT ALL PRIVILEGES ON nmt_fleet_manager_test.* TO 'nmt_fleet_manager'@'localhost';

GRANT USAGE ON *.* TO 'nmt_fleet_manager'@'localhost';
```

#### Passo 6: Aplicar as Mudanças
Depois de alterar a senha, você precisa recarregar as tabelas de privilégios para que as mudanças entrem em vigor. Faça isso com o seguinte comando:

```sql
FLUSH PRIVILEGES;
```

#### Passo 7: Sair do MySQL
Agora você pode sair do console do MySQL:

```sql
exit
```

## Instalando e configurando a Aplicação Find Search

### Instalação da Aplicação Find Search
#### Passo 1: Instalação do Backend do PetClinic
##### Passo 1: Requisitos Iniciais: 
Instalando pacotes iniciais: 

```bash 
sudo apt install git python3-venv 
``` 

#### Passo 2: Baixando a aplicação Find Search:
```bash
cd ~
curl -O find_search.tar.gz https://github.com/tornis/datasets/raw/master/find_search.tar.gz 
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


