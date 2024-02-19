## Instalando e configurando o Docker 
### Instalado usando o repositório APT
##### Passo 1: Requisitos Iniciais:

Vamos instalar os repositórios do Docker e configurar as chave gpg

```bash
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
``` 

##### Passo 2: Adicionando as entradas dos repositórios

```bash 
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
```

##### Passo 3: Instalando o Docker 
```bash
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
``` 
##### Passo 4: Habilitado e iniciando o Docker
```bash
sudo systemctl enable docker
sudo systemctl start docker
``` 





