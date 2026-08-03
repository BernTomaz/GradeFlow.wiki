# Domínio

## Assignment

Representa uma avaliação.

Responsabilidades:

- Agrupar questões.
- Permitir submissões.
- Definir propriedade da avaliação.

Relacionamentos:

- Questions
- Submissions
- User

## Question

Representa uma questão dentro de uma avaliação.

Tipos suportados:

- Múltipla escolha
- Verdadeiro ou falso
- Numérica
- Texto curto

## AnswerKey

Representa o gabarito usado pelo motor de correção.

## Submission

Representa o envio de respostas de um aluno.

Submissões excluídas recebem `DeletedAt` e deixam de aparecer nas telas operacionais, preservando o vínculo com a auditoria.

Fluxo:

1. Aluno envia respostas.
2. Sistema executa correção automática.
3. Resultado é armazenado.
4. Respostas podem passar por revisão manual.

## StudentAnswer

Representa uma resposta individual dentro de uma submissão.

## CorrectionResult

Armazena a nota e o resultado consolidado da correção.

## CorrectionLog

Registra eventos relevantes da correção para auditoria.

## User

Representa um usuário autenticado.

Perfis:

- Admin
- Teacher
- Student
