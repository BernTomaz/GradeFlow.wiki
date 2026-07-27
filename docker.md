# Docker

## Status

Implementado para desenvolvimento e demonstração local.

## Containers

- API ASP.NET Core
- Frontend Angular servido por Nginx
- SQL Server

## Objetivo

Permitir execução local padronizada e facilitar deploy futuro.

## Comandos

Crie um `.env` local a partir do `.env.example` do projeto principal e ajuste:

- `MSSQL_SA_PASSWORD`
- `APP_DB_PASSWORD`
- `JWT_KEY`

O `.env` real não deve ser versionado.

```powershell
docker compose build
docker compose up -d
```

Ou, para reconstruir e iniciar em um único comando:

```powershell
docker compose up -d --build
```

`-d` executa os containers em segundo plano e libera o terminal.

O Compose prepara o banco local e aplica `artifacts/database/gradeflow-migrations.sql` pelo serviço `sqlserver-init`. Veja [Estratégia de migrations](banco-de-dados#migrations). Como `artifacts/` não é versionado, gere o script antes do primeiro Docker em um clone limpo ou ao criar uma migration nova:

```powershell
.\scripts\database\generate-migration-script.ps1
docker compose up -d --build
```

Se o script de migrations não existir, o `sqlserver-init` falha e a API não sobe.

Para parar mantendo os dados do banco:

```powershell
docker compose down
```

Para parar e apagar também o volume do banco:

```powershell
docker compose down -v
```

`-v` remove volumes. Use com cuidado, porque apaga os dados locais do SQL Server.

## URLs locais

- Frontend: `http://localhost:4200`
- API: `http://localhost:8080`
- Health check: `http://localhost:8080/health`

O SQL Server fica acessível apenas pela rede interna do Docker. A porta `1433` não é publicada no host.

A rede Docker padrão do Compose é nomeada como `gradeflow-network`.
