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

## Cobertura dos ajustes recentes

Os testes de regressão acrescentados cobrem:

- Importação CSV com vírgula, ponto e vírgula, tabulação e `|`.
- Separadores dentro de campos entre aspas, aspas duplicadas e respostas em várias linhas.
- Rejeição de aspas malformadas e de registros com colunas extras ou faltantes, antes de preparar submissões e sem salvar a importação.
- Mensagens de validação por campo e mensagens amigáveis para falhas de conexão no frontend.
- Datas da API com e sem fuso horário explícito.

Na validação local destes ajustes, passaram 67 testes do backend e 10 testes do frontend. O build do frontend concluiu com aviso de tamanho do pacote inicial: aproximadamente 641 kB para a meta de 600 kB.

Esses resultados se referem às alterações locais, cuja publicação no repositório principal ainda está pendente. A validação manual completa pela interface não foi realizada.
