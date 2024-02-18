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

#### Passo 3: Definir a Senha do Root do MySQL
Para acessar o console do MySQL, digite:

```bash
sudo mysql
```

Para definir ou alterar a senha do usuário root do MySQL via linha de comando, você pode seguir os seguintes passos. Este processo é útil se você não definiu uma senha durante a instalação ou se deseja alterá-la posteriormente.

#### Passo 4: Alterar a Senha
Uma vez dentro do console do MySQL, use o seguinte comando para alterar a senha. Certifique-se de substituir `nova_senha` pela senha que você deseja usar:

```sql
ALTER USER 'root'@'localhost' IDENTIFIED BY 'nova_senha'; # Coloque 123456
```

Este comando atualiza a senha para o usuário root no host `localhost`.

#### Passo 5: Aplicar as Mudanças
Depois de alterar a senha, você precisa recarregar as tabelas de privilégios para que as mudanças entrem em vigor. Faça isso com o seguinte comando:

```sql
FLUSH PRIVILEGES;
```

#### Passo 6: Sair do MySQL
Agora você pode sair do console do MySQL:

```sql
exit
```
