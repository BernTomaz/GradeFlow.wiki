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

Na validação de 04/11/2026, passaram 86 testes do backend e 13 testes do frontend. O build do frontend concluiu com aviso de tamanho do pacote inicial: aproximadamente 641 kB para a meta de 600 kB.

As alterações estão publicadas na main e executando no Docker local. Os fluxos principais foram exercitados pela interface; a troca de senha de contas reais e uma revisão visual completa de todas as telas não foram realizadas.

## Segurança e dependências — 04/11/2026

- Testes cobrem bloqueio de leitura e escrita antes da troca obrigatória, substituição da sessão após alteração de senha, revogação após redefinição, usuário removido, perfil alterado e neutralização de fórmulas CSV.
- Angular atualizado para `20.3.35`, CLI e build para `20.3.42`, e `System.Security.Cryptography.Pkcs` para `9.0.21`.
- Auditoria .NET: nenhum pacote vulnerável apontado. `npm audit --omit=dev`: nenhum alerta.
- Audit completo do npm: 22 alertas moderados em ferramentas de desenvolvimento, sem altos ou críticos. Não foram aplicados downgrades incompatíveis, correções forçadas nem supressões. Os alertas continuam pendentes e essas ferramentas devem processar somente fontes confiáveis.
- Docker reconstruído: token anterior rejeitado com `401`; conta com troca pendente e sua renovação bloqueadas com `403`; Admin com nova sessão acessa normalmente (`200`).

[Relatório completo dos ajustes de segurança](https://github.com/BernTomaz/GradeFlow/blob/main/docs/operacao/ajustes-seguranca-2026-11-04.md).
## Validação de perfis — 05/11/2026

Passaram 90 testes backend e 20 frontend. Docker reconstruído e três serviços saudáveis. Usuário concluiu a troca obrigatória das duas contas fictícias; Aluno sem atalho de criação e com mensagens de bloqueio; Professor sem acesso à avaliação sem responsável; Admin manteve os dados e a nota 3,5. Código publicado na main.

Falta validar pela interface uma submissão pertencente ao próprio Aluno. Deploy público e testes de carga não foram realizados. Build mantém aviso de aproximadamente 646 kB para meta de 600 kB; auditorias de dependências não foram repetidas nesta rodada.

[Relatório de permissões](https://github.com/BernTomaz/GradeFlow/blob/main/docs/operacao/validacao-permissoes-2026-11-05.md).

