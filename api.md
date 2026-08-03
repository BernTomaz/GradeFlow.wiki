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
