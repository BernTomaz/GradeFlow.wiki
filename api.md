# API

## Visão Geral

A API expõe endpoints REST para avaliações, questões, submissões, correção, revisão manual, auditoria e autenticação.

## Endpoints Principais

| Recurso | Endpoints |
| --- | --- |
| Assignments | GET, POST `/api/assignments` |
| Assignment por Id | GET, PUT, DELETE `/api/assignments/{id}` |
| Questions | GET, POST `/api/assignments/{assignmentId}/questions` |
| Question por Id | GET, PUT, DELETE `/api/questions/{id}` |
| Submissions | GET, POST `/api/assignments/{assignmentId}/submissions` |
| Submission por Id | GET, PUT, DELETE `/api/submissions/{id}` |
| Correção | POST `/api/submissions/{id}/correct` |
| Correção de Questão | POST `/api/submissions/{id}/questions/{questionId}/correct` |
| Revisão Manual | PUT `/api/student-answers/{answerId}/review` |
| Auditoria | GET `/api/submissions/{id}/correction-logs` |
| Relatório | GET `/api/assignments/{assignmentId}/report` |
| Importação CSV | POST `/api/assignments/{assignmentId}/submissions/import` |
| Exportação CSV | GET `/api/assignments/{assignmentId}/export/csv` |
| Exportação Excel | GET `/api/assignments/{assignmentId}/export/excel` |
| Exportação PDF | GET `/api/assignments/{assignmentId}/export/pdf` |
| Status da configuração inicial | GET `/api/setup/status` |
| Criação do primeiro Admin | POST `/api/setup/admin` |
| Criação de usuário pelo Admin | POST `/api/auth/register` |
| Login | POST `/api/auth/login` |
| Alteração de senha | POST `/api/auth/change-password` |
| Alteração de nome | POST `/api/auth/change-name` |
| Reemissão de token | POST `/api/auth/refresh-token` |

`DELETE /api/submissions/{id}` usa exclusão lógica: a submissão recebe `DeletedAt`, sai das listas operacionais e mantém a auditoria vinculada.

## Importação CSV

O endpoint `POST /api/assignments/{assignmentId}/submissions/import` recebe um arquivo de até 5 MB e exige perfil Admin ou Teacher, respeitando as permissões da avaliação.

### Atualização validada localmente

Os ajustes abaixo passaram nos testes locais. A publicação das alterações no repositório principal e no ambiente de execução ainda está pendente.

- Coluna obrigatória `student_name`; `student_email` é opcional.
- Respostas nas colunas `q1`, `q2`, etc., seguindo as questões da avaliação ordenadas por `Order`.
- Separadores aceitos: vírgula, ponto e vírgula, tabulação e `|`, identificados pelo cabeçalho.
- Campos entre aspas podem conter o separador e quebras de linha.
- Aspas dentro de um campo devem ser duplicadas (`""`).
- Cada registro deve ter a mesma quantidade de colunas do cabeçalho, incluindo campos vazios.
- Aspas malformadas ou colunas desalinhadas geram erro de validação antes de preparar as submissões.
- Um erro de validação impede o salvamento da importação.

Exemplo com vírgula no nome e aspas na resposta:

```csv
student_name,student_email,q1
"Silva, Ana",ana@email.com,"Disse ""olá"""
```

O leitor usa `Microsoft.VisualBasic.FileIO.TextFieldParser`, disponível no .NET, sem adicionar biblioteca ao projeto.

A importação continua restrita a CSV. Excel e PDF estão disponíveis para exportação.
