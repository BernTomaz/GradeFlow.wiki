# Arquitetura

## Visão Geral

O GradeFlow usa arquitetura em camadas para separar regras de negócio, casos de uso, persistência e exposição HTTP.

## Camadas

### Domain

Responsável pelas regras de negócio e entidades principais:

- Assignment
- Question
- AnswerKey
- Submission
- StudentAnswer
- CorrectionResult
- CorrectionLog
- User

### Application

Responsável pelos casos de uso da aplicação:

- Services
- DTOs
- Interfaces
- Strategies de correção
- Regras de aplicação

### Infrastructure

Responsável pelo acesso a dados:

- Entity Framework Core
- Repositories
- Migrations
- Configurações do banco

### API

Responsável pela exposição dos endpoints REST:

- Controllers
- Middlewares
- Autenticação
- Autorização
- Swagger/OpenAPI

### Web

Frontend Angular responsável pela interface do usuário.
