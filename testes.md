# Testes

## Estratégia

Os testes automatizados cobrem regras de negócio, serviços de aplicação, estratégias de correção e fluxos de autenticação.

## Backend

Ferramentas:

- xUnit
- FluentAssertions

Comando:

```powershell
dotnet clean GradeFlow.slnx -m:1
dotnet restore GradeFlow.slnx
dotnet build GradeFlow.slnx --no-restore -m:1
dotnet test GradeFlow.slnx --no-build -m:1
```

## Frontend

Comando:

```powershell
cd src/GradeFlow.Web
npm test -- --watch=false --browsers=ChromeHeadless
```
