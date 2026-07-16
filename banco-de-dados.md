# Banco de Dados

## Visão Geral

O GradeFlow usa SQL Server com Entity Framework Core Migrations.

## Tabelas Principais

- Assignments
- Questions
- AnswerKeys
- Submissions
- StudentAnswers
- CorrectionResults
- CorrectionLogs
- Users

## Migrations

As migrations versionadas criam a estrutura relacional, relacionamentos, índices e evoluções do modelo.

Para ambientes Docker, homologação e produção, a estratégia atual é gerar script SQL idempotente e aplicar de forma controlada antes da publicação da aplicação.
