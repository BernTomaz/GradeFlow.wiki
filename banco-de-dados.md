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

O script padrão é gerado em `artifacts/database/gradeflow-migrations.sql`. Como `artifacts/` não é versionado, clones limpos precisam gerar o script antes do primeiro `docker compose up`.

Em produção, as migrations devem ser aplicadas por um usuário operacional autorizado a DDL. O usuário da aplicação (`gradeflow_app`) não deve aplicar migrations e deve permanecer restrito às permissões necessárias para operação.

## Docker

No Docker Compose, o SQL Server não publica a porta `1433` no host. A API acessa o banco pela rede interna usando o usuário de aplicação configurado por `APP_DB_PASSWORD`.

O `sqlserver-init` cria ou atualiza o login `gradeflow_app`, aplica o script idempotente de migrations e bloqueia a subida da API se falhar.

## Backup

Antes de migrations ou atualizações, gere backup local:

```powershell
.\scripts\database\backup-docker.ps1
```

Os backups ficam em `artifacts/backups/`, pasta ignorada pelo Git.
