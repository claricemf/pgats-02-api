# PGATS API

API REST para login, registro de usuários, consulta de usuários e transferência de valores. Utiliza banco de dados em memória e Express.js.

## Instalação

1. Instale as dependências:
   ```powershell
   npm install express swagger-ui-express
   ```

2. Inicie o servidor:
   ```powershell
   node server.js
   ```

## Endpoints

- `POST /register`: Registra novo usuário. Campos obrigatórios: `username`, `password`. Opcional: `favorecido` (boolean).
- `POST /login`: Realiza login. Campos obrigatórios: `username`, `password`.
- `GET /users`: Lista todos os usuários.
- `POST /transfer`: Realiza transferência. Campos obrigatórios: `from`, `to`, `amount` (number).
- `GET /transfers`: Lista todas as transferências.
- `GET /api-docs`: Documentação Swagger interativa.

## Regras de Negócio

- Não é permitido registrar usuários duplicados.
- Login exige usuário e senha.
- Transferências para destinatários não favorecidos só podem ser feitas se o valor for menor que R$ 5.000,00.

## Testes

Para testar a API com Supertest, importe o arquivo `app.js` em seus testes.

## Documentação

Acesse `/api-docs` para visualizar e testar os endpoints via Swagger.

---

API criada para fins educacionais de testes e automação.