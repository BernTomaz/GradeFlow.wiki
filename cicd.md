# CI/CD

## Status

CI implementado.

Deploy público fica para a etapa 13, depois do fechamento para demonstração do MVP.

## Pipeline Atual

O workflow `CI` roda em push para `main` e pull requests para `main`.

Valida:

1. Restore, build e testes do backend.
2. `npm ci`, build e testes do frontend.

## Ferramenta

- GitHub Actions

## Arquivo

```text
.github/workflows/ci.yml
```
