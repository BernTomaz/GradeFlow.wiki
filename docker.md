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

```powershell
docker compose build
docker compose up -d
```

Ou, para reconstruir e iniciar em um único comando:

```powershell
docker compose up -d --build
```

`-d` executa os containers em segundo plano e libera o terminal.

O Compose prepara o banco local e aplica `artifacts/database/gradeflow-migrations.sql` pelo serviço `sqlserver-init`. Ao criar uma migration nova, gere o script antes de subir o Docker:

```powershell
.\scripts\database\generate-migration-script.ps1
docker compose up -d --build
```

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
