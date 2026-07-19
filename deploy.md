# Deploy

## Status

Pendente para a etapa 13.

Antes do deploy, a etapa 12 deve fechar o MVP para demonstração.

## Ambiente de Produção

A infraestrutura de produção ainda será definida depois que o fluxo de demonstração estiver validado.

Escolher apenas uma arquitetura de hospedagem para a primeira publicação.

Possibilidades:

- backend em Azure App Service, Render, Railway ou serviço de containers;
- frontend em Azure Static Web Apps, Vercel, Netlify ou container Nginx;
- banco em Azure SQL ou SQL Server gerenciado compatível.

## Itens a Documentar

- Variáveis de ambiente
- Banco de dados
- URLs públicas
- Processo de publicação
- Estratégia de rollback
- Smoke tests pós-deploy

## Validação Pública

Validar depois da publicação:

- `/health`
- login
- rota protegida
- criação de avaliação
- criação de questão
- submissão
- correção automática
- revisão manual
- importação CSV
- exportações
- CORS
- HTTPS

## Observação

CI, Docker local e estratégia de migrations já estão preparados.

O deploy público depende do fechamento da demonstração, da escolha de hospedagem e da avaliação de custo.
