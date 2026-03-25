# ☁️ AWS Lab — Criação de Instância EC2 via CLI e Troubleshooting de Servidor Web
![AWS](https://img.shields.io/badge/AWS-EC2%20%7C%20CLI-orange?style=for-the-badge&logo=amazonaws)
![Status](https://img.shields.io/badge/Status-Concluído-success?style=for-the-badge)
![Projeto](https://img.shields.io/badge/Projeto-Lab%20Cloud-blueviolet?style=for-the-badge)

Laboratório prático realizado com foco em **Amazon EC2**, **AWS CLI**, **User Data** e **troubleshooting de conectividade e servidor web**.

Neste projeto, criei uma instância **Bastion Host** manualmente pelo console da AWS e, a partir dela, utilizei a **AWS CLI** para provisionar uma segunda instância, responsável por hospedar uma aplicação web.  
Além disso, resolvi dois desafios adicionais de diagnóstico e correção de falhas em uma instância chamada **Misconfigured Web Server**.

---

## 📌 Sobre o projeto

O objetivo deste laboratório foi praticar, na prática, conceitos importantes de infraestrutura em nuvem, como:

- criação de instâncias EC2
- acesso remoto com **EC2 Instance Connect**
- uso de **AWS CLI** para provisionamento de recursos
- configuração automática de servidor com **User Data**
- identificação e correção de problemas em **Security Groups**
- instalação e ativação de servidor web **Apache (httpd)**

Este lab foi importante para reforçar a diferença entre criar recursos manualmente no console e automatizar a criação por linha de comando, além de desenvolver visão de troubleshooting em ambiente cloud.

---

## 🎯 Objetivos do laboratório

- Criar uma instância EC2 manualmente para atuar como **Bastion Host**
- Conectar à instância com **EC2 Instance Connect**
- Utilizar a **AWS CLI** para criar uma segunda instância EC2
- Provisionar automaticamente um servidor web usando **User Data**
- Validar o funcionamento da aplicação web no navegador
- Diagnosticar e corrigir problemas de acesso SSH e HTTP em uma instância com configuração incorreta

---

## 🧱 Arquitetura e fluxo do laboratório

O fluxo do laboratório foi dividido em três partes principais:

### 1. Bastion Host
A primeira instância foi criada manualmente no console da AWS e utilizada como ponto de acesso seguro para administração do ambiente.

### 2. Web Server criado via CLI
A partir do Bastion Host, utilizei a AWS CLI para:
- recuperar a AMI mais recente
- localizar a subnet pública
- localizar o security group correto
- baixar o script de inicialização
- criar a instância responsável pelo servidor web

### 3. Troubleshooting na instância Misconfigured Web Server
Nos desafios opcionais, identifiquei e corrigi problemas de:
- acesso SSH
- acesso HTTP
- execução do servidor Apache

---

## 🛠️ Tecnologias e serviços utilizados

- **AWS EC2**
- **AWS CLI**
- **Amazon Linux**
- **EC2 Instance Connect**
- **Security Groups**
- **User Data**
- **Apache HTTP Server (httpd)**
- **VPC**
- **Public Subnet**

---

## 🚀 Etapas executadas

### 1. Criação da instância Bastion Host
A primeira etapa do laboratório foi a criação manual de uma instância EC2 no console da AWS para atuar como **Bastion Host**.  
Essa instância foi configurada em uma **sub-rede pública**, com **IP público** e associada a uma **IAM Role**, permitindo o uso da AWS CLI sem necessidade de credenciais manuais.

#### Evidência
![Bastion Host](./images/01-bastion-host-ec2.png)

---

### 2. Recuperação de parâmetros com AWS CLI
Depois de conectar ao Bastion Host via **EC2 Instance Connect**, utilizei comandos na AWS CLI para recuperar dinamicamente:

- a AMI mais recente do Amazon Linux
- a subnet pública
- o security group do servidor web

Esse passo foi importante para automatizar o provisionamento da nova instância sem depender de configuração manual.

#### Evidência
![Comandos CLI e variáveis](./images/02-terminal-variaveis-cli.png)

---

### 3. Download e validação do User Data
Em seguida, baixei o arquivo `UserData.txt`, responsável por automatizar a instalação do Apache e da aplicação web no momento da inicialização da instância.

#### Evidência
![Download do User Data](./images/03-userdata-download.png)

---

### 4. Criação da instância Web Server via AWS CLI
Com as variáveis definidas e o script de inicialização disponível, criei a instância **Web Server** usando o comando `aws ec2 run-instances`.

Esse passo demonstrou, na prática, como provisionar infraestrutura por linha de comando, com mais agilidade e repetibilidade.

#### Evidência
![Instância Web Server criada via CLI](./images/04-web-server-criado-cli.png)

---

### 5. Validação da aplicação web
Após a criação da instância, consultei o **DNS público** e acessei a aplicação no navegador.  
O carregamento do dashboard confirmou que o **User Data** foi executado corretamente e que o servidor web foi configurado com sucesso.

#### Evidência
![Dashboard da aplicação](./images/05-dashboard-web-server.png)

---

## 🧪 Desafios opcionais

Além da execução principal do lab, também resolvi dois desafios de troubleshooting em uma instância chamada **Misconfigured Web Server**.

---

## 🔐 Desafio opcional 1 — Corrigir o acesso à instância via EC2 Instance Connect

### Problema identificado
Ao tentar conectar à instância **Misconfigured Web Server** usando **EC2 Instance Connect**, a conexão falhou.

Após análise, identifiquei que o problema estava no **Security Group**, que não possuía uma regra de entrada liberando o acesso **SSH (porta 22)**.

### Correção aplicada
Adicionei uma regra de entrada no Security Group com a seguinte configuração:

- **Tipo:** SSH
- **Porta:** 22
- **Origem:** `0.0.0.0/0`

Com isso, a conexão via EC2 Instance Connect passou a funcionar corretamente.

### Evidências
Instância Misconfigured Web Server identificada no console:
![Instância Misconfigured Web Server](./images/06-misconfigured-web-server-instancia.png)

Regra SSH adicionada no Security Group:
![Regra SSH no Security Group](./images/07-desafio1-security-group-ssh.png)

Conexão estabelecida com sucesso via EC2 Instance Connect:
![Conexão via EC2 Instance Connect](./images/08-desafio1-conexao-ec2-instance-connect.png)

### Resposta resumida do desafio
**Qual era o problema?**  
A instância não permitia conexão SSH porque o Security Group não tinha a porta 22 liberada.

**O que foi feito para corrigir?**  
Foi adicionada uma regra de entrada liberando SSH na porta 22, permitindo a conexão via EC2 Instance Connect.

---

## 🌐 Desafio opcional 2 — Corrigir a instalação do servidor web

### Problema identificado
Após recuperar o **DNS público** da instância **Misconfigured Web Server** e tentar acessá-lo no navegador, a conexão retornou erro de acesso recusado `ERR_CONNECTION_REFUSED`.

Isso indicava que a instância estava acessível na rede, mas o serviço web não estava respondendo corretamente.

![Erro de conexão HTTP recusada](./images/09-desafio2-erro-http-connection-refused.png)

### Diagnóstico
O problema identificado foi que o **Apache (httpd)** não estava ativo, mesmo com a porta HTTP liberada.

### Correção aplicada
Realizei os seguintes passos na instância:

```bash
sudo yum install -y httpd
sudo systemctl start httpd
sudo systemctl enable httpd
sudo systemctl status httpd
```
### 📸 Evidência  — Serviço Apache em execução
Após iniciar o serviço e validar o status como `active (running)`:

![Status do Apache rodando](./images/10-desafio2-status-httpd-running.png)

Evidência - Servidor web respondendo corretamente
Com o Apache em execução, o acesso ao DNS público no navegador retornou a página padrão do Apache, confirmando a correção:

![Página Apache funcionando](./images/11-desafio2-pagina-apache..png)
---

## 🧪 Resolução do desafio

### ❓ Qual era o problema?

O Apache (`httpd`) estava instalado, mas não havia sido iniciado nem habilitado para execução automática. Por isso, a porta 80 não estava ativa e o navegador recebia erro de conexão recusada.

---

### 🔧 O que foi feito para corrigir?

Foi iniciado o serviço Apache com `systemctl start httpd` e habilitado para execução automática com `systemctl enable httpd`. Após isso, o servidor passou a responder corretamente na porta 80

---

## 📚 Principais aprendizados

Este laboratório reforçou conceitos fundamentais de computação em nuvem e administração de ambientes Linux na AWS, incluindo:

- criação de recursos pelo console e via AWS CLI  
- uso prático de variáveis e comandos na AWS CLI  
- automação de configuração com **User Data**  
- funcionamento de **Security Groups** como firewall de instância  
- distinção entre falhas de rede e falhas de serviço  
- instalação e gerenciamento de serviços com `systemctl`  
- troubleshooting básico em instâncias EC2  

---

## 💼 Aplicação prática

Este laboratório simula cenários comuns encontrados no dia a dia de ambientes cloud, como:

- provisionamento automatizado de servidores  
- validação de conectividade de rede  
- correção de falhas de acesso SSH  
- correção de falhas em serviços web (HTTP)  
- diagnóstico de problemas em instâncias Linux  

Essas práticas são altamente relevantes para áreas como:

- Cloud Computing  
- Infraestrutura  
- Suporte Técnico  
- DevOps  
- Administração de Sistemas Linux  

---

Atualmente estou em transição de carreira para a área de Dados e Cloud, desenvolvendo projetos práticos e compartilhando minha evolução contínua em tecnologia.



## 👩‍💻 Autora

**Katia Barbosa de Souza**  

Projeto desenvolvido como prática de laboratório em AWS, com foco em computação em nuvem, automação e troubleshooting de infraestrutura.

## 🔗 Conecte-se comigo
Atualmente estou em transição de carreira para a área de Dados e Cloud, desenvolvendo projetos práticos e compartilhando minha evolução contínua em tecnologia.

🔗 LinkedIn  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Katia%20Barbosa%20de%20Souza-blue?style=for-the-badge&logo=linkedin)](http://www.linkedin.com/in/katiabarbosasouza)
> “A nuvem não é apenas tecnologia — é a porta de entrada para novas oportunidades.” ☁️