# Autenticação e Autorização

## JWT

O GradeFlow usa JWT para autenticar usuários e proteger rotas da API.

## Fluxo

1. Usuário realiza login.
2. Sistema gera token JWT.
3. Frontend armazena o token.
4. Frontend envia o token nas requisições protegidas.
5. API valida autenticação e permissões.
6. Em login inválido, a API informa quantas tentativas restam.
7. Após 5 tentativas inválidas por email e IP em 1 minuto, o login fica temporariamente bloqueado.

## Senhas

Cadastro e alteração de senha exigem:

- mínimo de 8 caracteres;
- uma letra maiúscula;
- um número;
- um caractere especial.

O login apenas valida a senha cadastrada. A regra de força não é reaplicada ao entrar.

## Perfis

- Admin
- Teacher
- Student

Rotas protegidas retornam `401` quando o token está ausente, inválido ou expirado, e `403` quando o usuário autenticado não possui permissão.

Senha pura, `PasswordHash`, JWT real e senhas de banco nunca devem ser expostos ou versionados.
