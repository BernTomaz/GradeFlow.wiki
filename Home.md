# GradeFlow Wiki

## Visão Geral

GradeFlow é um sistema web para criação de avaliações, definição de gabaritos estruturados, correção automática de respostas, revisão manual de resultados, dashboard inicial, importação CSV e exportação de relatórios.

## Status Atual

O MVP principal está implementado e validado até a etapa 12.

Próximas etapas:

1. Deploy público final.
2. Recursos futuros, como turmas, upload, OCR e IA assistiva.

## Objetivos

- Demonstrar conhecimentos em .NET e Angular.
- Aplicar arquitetura em camadas.
- Automatizar a correção de respostas estruturadas.
- Permitir revisão manual e auditoria de resultados.
- Servir como projeto de portfólio.

## Tecnologias

### Backend

- .NET 10
- ASP.NET Core Web API
- Entity Framework Core
- SQL Server
- JWT Authentication

### Frontend

- Angular 20
- TypeScript
- Reactive Forms
- Angular Router
- HTTP Interceptors
- PrimeNG Aura
- PrimeIcons

### DevOps

- GitHub Actions
- Docker
- Docker Compose
- Docker Compose local
- Deploy público planejado para depois do fechamento da demonstração

## Segurança Atual

- Senha forte obrigatória na configuração inicial, criação de usuário pelo Admin e alteração de senha.
- Cadastro público fechado; novos usuários são criados pelo Admin.
- Login com mensagem de tentativas restantes e bloqueio temporário.
- `.env` real fora do versionamento.
- SQL Server do Docker sem porta publicada para o host.
- Backup local do banco Docker via script.

## Páginas

- [Arquitetura](arquitetura)
- [Domínio](dominio)
- [Correção Automática](correcao-automatica)
- [API](api)
- [Autenticação e Autorização](autenticacao-autorizacao)
- [Frontend Angular](frontend-angular)
- [Banco de Dados](banco-de-dados)
- [Testes](testes)
- [CI/CD](cicd)
- [Docker](docker)
- [Deploy](deploy)
- [Roadmap](roadmap)
- [Decisões Técnicas](decisoes-tecnicas)
- [Contribuição](contribuicao)
- [Glossário](glossario)
