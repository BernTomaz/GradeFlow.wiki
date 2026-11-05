# Autenticação e Autorização

## JWT

O GradeFlow usa JWT para autenticar usuários e proteger rotas da API.

## Fluxo

1. Se o banco ainda não possui usuários, o sistema libera a configuração do primeiro Admin.
2. Depois da configuração inicial, o cadastro público fica fechado.
3. Usuário realiza login.
4. Sistema gera token JWT.
5. Frontend armazena o token.
6. Frontend envia o token nas requisições protegidas.
7. API valida autenticação e permissões.
8. Em login inválido, a API informa quantas tentativas restam.
9. Após 5 tentativas inválidas por email e IP em 1 minuto, o login fica temporariamente bloqueado.

## Senhas

Configuração inicial, criação de usuário pelo Admin e alteração de senha exigem:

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

## Validação de sessões — 04/11/2026

A API consulta o usuário atual e confere a marca da senha e o perfil do token. A marca é um resumo SHA-256 de `PasswordHash`; o hash armazenado não é exposto ao cliente.

Troca ou redefinição de senha revoga tokens anteriores, inclusive para reemissão. Remoção de usuário e mudança de perfil também invalidam o acesso anterior. A reemissão usa o usuário validado naquele pedido, evitando promover uma sessão antiga durante uma redefinição concorrente.

A troca obrigatória é aplicada no backend: somente a alteração de senha fica disponível entre as rotas protegidas. A resposta da alteração traz uma nova sessão, salva pelo Angular.

Não houve migration nem mudança no esquema do banco. Sessões antigas precisam de novo login após a atualização. Refresh token persistente e rotacionado continua sendo recurso futuro.
## Permissões — 05/11/2026

Professor precisa estar explicitamente vinculado à avaliação. Avaliações sem TeacherUserId ficam restritas ao Admin, inclusive questões, submissões e correção. Dados anteriores foram preservados, sem atribuição automática nem migration.

A interface oculta atalhos de criação para Aluno e ações administrativas no detalhe de submissão. Páginas de avaliação, submissão e relatório exibem mensagem e retorno em falhas de acesso.

