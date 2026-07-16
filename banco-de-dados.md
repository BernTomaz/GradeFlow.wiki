# Banco de Dados

## Visao Geral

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

As migrations versionadas criam a estrutura relacional, relacionamentos, indices e evolucoes do modelo.

Para ambientes Docker, homologacao e producao, a estrategia atual e gerar script SQL idempotente e aplicar de forma controlada antes da publicacao da aplicacao.
