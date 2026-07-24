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
docker compose up
```

## URLs locais

- Frontend: `http://localhost:4200`
- API: `http://localhost:8080`
- Health check: `http://localhost:8080/health`

O SQL Server fica acessível apenas pela rede interna do Docker. A porta `1433` não é publicada no host.
