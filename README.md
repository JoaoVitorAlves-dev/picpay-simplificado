# PicPay Simplificado

API REST inspirada em uma plataforma simplificada de pagamentos digitais, desenvolvida com Java 21 e Spring Boot. O sistema permite cadastro e autenticação de usuários, gerenciamento de contas, depósitos e transferências entre usuários, com autenticação JWT e persistência em PostgreSQL.

## Tecnologias

- Java 21
- Spring Boot 4.1.2
- Spring MVC
- Spring Data JPA
- Spring Security
- JWT (JJWT 0.12.6)
- PostgreSQL
- Maven
- Bean Validation
- BCrypt
- Spring Actuator

## Funcionalidades

- Cadastro de usuários e contas.
- Login com autenticação Spring Security.
- Autenticação stateless utilizando JWT.
- Refresh tokens com persistência, expiração e rotação.
- Senhas protegidas com BCrypt.
- Controle de acesso por roles.
- Consulta paginada de contas.
- Depósitos entre contas.
- Transferências entre usuários.
- Histórico paginado de depósitos e transferências.

## Arquitetura

Aplicação estruturada em camadas para separar responsabilidades:

```
src/main/java/com/alves/picpay
├── config       # Configuração de segurança e filtro JWT
├── controller   # Endpoints REST
├── domain       # Entidades e enums
├── dto
│   ├── request  # DTOs de entrada
│   └── response # DTOs de saída
├── mapper       # Conversão entre entidades e DTOs
├── repository   # Persistência de dados
└── service      # Regras de negócio
```

## Autenticação

A API utiliza JWT Bearer Token. Após realizar login, envie o access token no header das requisições protegidas:

```
Authorization: Bearer <access_token>
```

O sistema também utiliza refresh tokens para renovar sessões.

## Endpoints

### Conta e autenticação — `/conta/auth`

| Método | Endpoint | Descrição | Acesso |
|---|---|---|---|
| POST | `/conta/auth/register` | Cadastro de usuário e conta | Público |
| POST | `/conta/auth/login` | Autenticação | Público |
| POST | `/conta/auth/refresh` | Renovação de tokens | Público |
| GET | `/conta/auth/listar` | Listagem de contas | ADMIN / DESENVOLVEDOR |
| PATCH | `/conta/auth/atualizar/{id}` | Atualização de credenciais | Autenticado |
| DELETE | `/conta/auth/apagarPorToken` | Remoção de refresh token | Configurado como público |

### Depósitos — `/deposito`

| Método | Endpoint | Descrição | Acesso |
|---|---|---|---|
| POST | `/deposito/depositar` | Realizar depósito | Autenticado |
| GET | `/deposito/listar` | Listar depósitos (paginado) | ADMIN / DESENVOLVEDOR |

### Transferências — `/transferencia`

| Método | Endpoint | Descrição | Acesso |
|---|---|---|---|
| POST | `/transferencia/transferir` | Realizar transferência | Autenticado |
| GET | `/transferencia/listar` | Listar transferências (paginado) | ADMIN / DESENVOLVEDOR |

> A tabela representa as rotas e os matchers configurados atualmente. As regras de autorização e validação das operações financeiras precisam ser revisadas antes de qualquer uso em produção.

## Paginação

Os endpoints de listagem utilizam paginação do Spring Data:

```
?page=0&size=10
```

Exemplo:

```
GET /conta/auth/listar?page=0&size=10
```

## Exemplos de requisição

### Cadastro

`POST /conta/auth/register`

```json
{
  "username": "usuario",
  "password": "senhaSegura",
  "saldo": 0,
  "email": "usuario@example.com",
  "telefone": "48999999999",
  "cpf": "12345678900",
  "dataNascimento": "2000-01-01"
}
```

### Login

`POST /conta/auth/login`

```json
{
  "username": "usuario",
  "password": "senhaSegura"
}
```

### Depósito

`POST /deposito/depositar`

```json
{
  "nomeAutor": "usuarioOrigem",
  "cpf": "12345678900",
  "tipoDeposito": "PIX",
  "valor": 100.00
}
```

### Transferência

`POST /transferencia/transferir`

```json
{
  "cpf": "12345678900",
  "valorTransferencia": 50.00,
  "tipoTransferencia": "PIX"
}
```

> Exemplos ilustrativos. Os enums e campos devem corresponder aos valores definidos na aplicação.

## Configuração e execução

### Pré-requisitos

- JDK 21
- PostgreSQL
- Maven ou Maven Wrapper

### Clone o repositório

```bash
git clone https://github.com/JoaoVitorAlves-dev/picpay-simplificado.git
cd picpay-simplificado
```

### Configuração do banco

Crie o banco de dados PostgreSQL e ajuste as configurações de conexão no arquivo `src/main/resources/application.properties`.

Configure os segredos JWT e credenciais do banco por variáveis de ambiente ou arquivos locais não versionados. Não utilize credenciais reais expostas no repositório.

### Execute a aplicação

Linux/macOS:

```bash
./mvnw spring-boot:run
```

Windows:

```bat
mvnw.cmd spring-boot:run
```

## Testes

O projeto possui dependências de teste do Spring Boot para componentes de Actuator, JPA, Security, Validation e MVC. A implementação de testes automatizados de regras de negócio e integração pode ser ampliada.

## Objetivo

Projeto desenvolvido para praticar desenvolvimento backend com Java e Spring Boot, APIs REST, autenticação JWT, Spring Security, persistência relacional e operações financeiras entre contas.

## Autor

João Vitor Alves

[GitHub](https://github.com/JoaoVitorAlves-dev)
