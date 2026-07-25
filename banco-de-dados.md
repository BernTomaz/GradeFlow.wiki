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

## Docker

No Docker Compose, o SQL Server não publica a porta `1433` no host. A API acessa o banco pela rede interna usando o usuário de aplicação configurado por `APP_DB_PASSWORD`.

## Backup

Antes de migrations ou atualizações, gere backup local:

```powershell
.\scripts\database\backup-docker.ps1
```

Os backups ficam em `artifacts/backups/`, pasta ignorada pelo Git.
