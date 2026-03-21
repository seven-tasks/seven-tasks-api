# Como Rodar o Projeto Seven Tasks

Este é um projeto Spring Boot que utiliza PostgreSQL como banco de dados. Siga os passos abaixo para executar o projeto localmente.

## Pré-requisitos

- **Java 21**: Certifique-se de que o Java 21 esteja instalado. Você pode verificar com `java -version`.
- **Maven**: O projeto inclui wrappers Maven (`mvnw` e `mvnw.cmd`), mas você pode usar o Maven instalado globalmente se preferir.
- **Docker**: Necessário para executar o banco de dados PostgreSQL via Docker Compose.

## Passos para Executar

### 1. Clonar ou Baixar o Projeto

Certifique-se de que você tenha o código do projeto em sua máquina.

### 2. Iniciar o Banco de Dados

O projeto utiliza PostgreSQL. Use o Docker Compose para iniciar o banco de dados:

```bash
docker-compose up -d
```

Isso iniciará um container PostgreSQL na porta 5432 com as credenciais configuradas no `application.yml`.

### 3. Executar a Aplicação

Execute o arquivo `mvnw.cmd`.

A aplicação será iniciada na porta 8080 por padrão.

### 4. Verificar se Está Funcionando

Após iniciar, acesse `http://localhost:8080` no seu navegador ou use uma ferramenta como Postman para testar as APIs.

## Configurações Adicionais

- O banco de dados é configurado para `ddl-auto: update`, então as tabelas serão criadas automaticamente.
- O JWT secret está definido como `chave-secreta-desenvolvimento-nao-usar-em-producao` para desenvolvimento. Mude isso para produção.
- Para parar o banco de dados: `docker-compose down`.

## Problemas Comuns

- **Porta 5432 ocupada**: Certifique-se de que nenhum outro PostgreSQL esteja rodando.
- **Java não encontrado**: Instale o Java 21 e configure o PATH.
- **Docker não instalado**: Instale o Docker Desktop.

Para mais informações, consulte a documentação do Spring Boot.
