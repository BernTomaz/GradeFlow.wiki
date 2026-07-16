# Testes

## Estratégia

Os testes automatizados cobrem regras de negócio, serviços de aplicação, estratégias de correção e fluxos de autenticação.

## Backend

Ferramentas:

- xUnit
- FluentAssertions

Comando:

```powershell
dotnet test GradeFlow.slnx
```

## Frontend

Comando:

```powershell
cd src/GradeFlow.Web
npm test -- --watch=false --browsers=ChromeHeadless
```
