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

#### Passo 3: Criar Usuário e Senha da aplicação no Mysql
Para acessar o console do MySQL, digite:

```bash
sudo mysql
```
Uma vez dentro do console do MySQL, use o seguinte comando para alterar a senha:

```sql
USE mysql;
CREATE USER 'pc'@'localhost' IDENTIFIED WITH mysql_native_password BY 'petclinic';
UPDATE user SET plugin='mysql_native_password' WHERE user='pc';
GRANT ALL PRIVILEGES ON *.* TO 'pc'@'localhost';
```

#### Passo 5: Aplicar as Mudanças
Depois de alterar a senha, você precisa recarregar as tabelas de privilégios para que as mudanças entrem em vigor. Faça isso com o seguinte comando:

```sql
FLUSH PRIVILEGES;
```
#### Passo 6: Criar o banco de dados petclinic

```sql
CREATE DATABASE petclinic;
```

#### Passo 7: Sair do MySQL
Agora você pode sair do console do MySQL:

```sql
exit
```

## Instalando e configurando a Aplicação PetClinic

A aplicação PetClinic é um projeto clássico no mundo do desenvolvimento de software, frequentemente usado como um exemplo ou modelo para demonstrar o funcionamento de aplicações com múltiplas camadas. Ela é uma aplicação de gerenciamento de clínica veterinária que permite aos usuários gerenciar informações sobre clientes, pets e visitas ao veterinário. Vamos explorar um pouco mais sobre sua estrutura e como ela se encaixa no contexto do monitoramento com Elastic Observability.

### Estrutura da Aplicação PetClinic

#### Frontend
O frontend da PetClinic é a interface com a qual os usuários interagem. Geralmente é implementado usando tecnologias web como HTML, CSS e JavaScript, e pode também utilizar frameworks modernos de frontend para melhorar a interatividade e a experiência do usuário. O frontend é responsável por apresentar dados ao usuário e capturar as entradas do usuário, que são então enviadas ao backend para processamento.

#### Backend
O backend da PetClinic lida com a lógica de negócios da aplicação. Ele recebe solicitações do frontend, processa essas solicitações (como adicionar um novo cliente, registrar um pet, marcar uma consulta, etc.), interage com o banco de dados para armazenar ou recuperar informações, e envia as respostas de volta para o frontend. O backend é tipicamente construído usando uma linguagem de programação como Java, e pode utilizar frameworks como Spring Boot para facilitar o desenvolvimento.

#### Banco de Dados MySQL
O MySQL é usado como o sistema de gerenciamento de banco de dados para a PetClinic. Ele armazena todos os dados necessários para a aplicação, incluindo informações sobre clientes, pets, visitas, veterinários, etc. O backend interage com o MySQL para realizar operações de CRUD (criar, ler, atualizar, deletar) nos dados.

### Instalação do Backend do PetClinic
#### Passo 1: Instalação do Backend do PetClinic
##### Requisitos Iniciais: 
Java Development Kit (JDK): O backend do PetClinic é uma aplicação Spring Boot, que requer Java. Instale o JDK (versão 17 ou superior). Você pode verificar se o Java está instalado usando java -version no terminal.

Maven: O Maven é usado para gerenciar as dependências do projeto e construir o backend. Instale o Maven se ainda não estiver instalado.

Node.js e npm: O frontend Angular requer Node.js e npm (Node Package Manager). Instale-os para gerenciar as dependências do frontend.

Git: Para clonar o repositório do projeto.

```bash 
sudo apt install git maven openjdk-8-jdk 
``` 

#### Passo 2: Clonando o repositório do git:
```bash
cd ~
git clone https://github.com/elastic/spring-petclinic.git
```

#### Passo 3: Configurando a aplicação para uso do banco Mysql. 
Para isso altere o arquivo `application-mysql.properties` localizado em `spring-petclinic/src/main/resources` e ajuste conforme modelo: 

```bash
cd spring-petclinic/src/main/resources

vi application-mysql.properties

spring.datasource.initialize=true
spring.datasource.schema=classpath*:db/mysql/initDB.sql
spring.datasource.data=classpath*:db/mysql/populateDB.sql

spring.datasource.url = jdbc:mysql://127.0.0.1:3306/petclinic?useUnicode=true
spring.datasource.username=pc
spring.datasource.password=petclinic
spring.datasource.driver-class-name=com.mysql.jdbc.Driver
spring.jpa.database=MYSQL
spring.jpa.database-platform=org.hibernate.dialect.MySQLDialect
spring.jpa.hibernate.ddl-auto=none

```
Agora vamos definir que o banco de dados que aplicação ira utilizar será o Mysql. Para isso edite o arquivo `application.properties` dentro do diretório `spring-petclinic/src/main/resources` e ajuste conforme exemplo:

```bash
vi application.properties 

spring.profiles.active=mysql,spring-data-jpa
```
Agora vamos fazer um pequeno ajuste no arquivo `initDB.sql` localizado em `src/main/resources/db/mysql/` e remover a seguinte linha: 

```bash
vi src/main/resources/db/mysql/initDB.sql

GRANT ALL PRIVILEGES ON petclinic.* TO pc@localhost IDENTIFIED BY 'pc';
```

Salve e volte para o diretório `spring-petclinic`

#### Passo 4: Iniciar a aplicação
Vamos testar a aplicação como seguinte comando: 
```bash
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
./mvnw spring-boot:run
```
O Maven irá baixar as dependências para que a aplicação funcione na totalidade bem como popular as tabelas no banco Mysql

#### Passo 5: Complilando a aplicação PetClinic
Vamos agora complilar a aplicação com o seguinte comando: 
```bash
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
mvn -q -B package -DskipTests
```
O Maven irá baixar as dependências para que a aplicação funcione na totalidade bem como popular as tabelas no banco Mysql

#### Passo 6: Testando se a aplicação esta respondendo
Abra o navegador e digite o endereço abaixo: 

[http://localhost:8080/petclinic/swagger-ui.html](http://localhost:8080/petclinic/swagger-ui.html)


### Instalação do Frontent do PetClinic
#### Passo 1: Instalação do Backend do PetClinic
##### Requisitos Iniciais: 
Node 8+ e nmp 5.6+ 

#### Passo 1: Instalando o NVM 

```bash 
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | bash
``` 
#### Passo 2: Carregando o NVM 

```bash 
source ~/.bashrc 
``` 

#### Passo 3: Instalando o NodeJs pelo NVM 

```bash 
nvm install v8.0.0
``` 
Observação: Para listar as versões de NodeJs disponíveis execute o seguinte comando: 
```bash 
nvm list-remote
``` 





