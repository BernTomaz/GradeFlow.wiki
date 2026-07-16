# Autenticação e Autorização

## JWT

O GradeFlow usa JWT para autenticar usuários e proteger rotas da API.

## Fluxo

1. Usuário realiza login.
2. Sistema gera token JWT.
3. Frontend armazena o token.
4. Frontend envia o token nas requisições protegidas.
5. API valida autenticação e permissões.

## Perfis

- Admin
- Teacher
- Student

Rotas protegidas retornam `401` quando o token está ausente, inválido ou expirado, e `403` quando o usuário autenticado não possui permissão.
