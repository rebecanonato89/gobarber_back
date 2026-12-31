# GoBarber: backend

API de agendamento para barbearias, feita como projeto de bootcamp em 2021.

> Projeto de estudo, sem manutenção. As dependências são de 2021 e têm vulnerabilidades conhecidas, e o segredo do JWT está fixo no código. Não use em produção.

## O que faz

- Cadastra usuários e autentica com JWT.
- Troca o avatar do usuário por upload de arquivo.
- Cria e lista agendamentos. Cada um é arredondado para o início da hora, e dois não podem ocupar o mesmo horário.

## Como faz

Node.js, TypeScript, Express, TypeORM e PostgreSQL. O código é separado por domínio (`src/modules/users`, `src/modules/appointments`): a rota recebe a requisição e o service aplica a regra de negócio. O que é comum fica em `src/shared`.

| Método | Rota | Autenticação |
| --- | --- | --- |
| POST | `/users` | não |
| PATCH | `/users/avatar` | sim |
| POST | `/sessions` | não |
| GET | `/appointments` | sim |
| POST | `/appointments` | sim |

## Rodando

Precisa de um PostgreSQL local com o banco `gostack_gobarber`. Ajuste `ormconfig.json`.

```bash
yarn
yarn typeorm migration:run
yarn dev:server
```

A API sobe em `http://localhost:3333`.

## Uso de IA

Código escrito **sem IA generativa**, em 2021, antes do ChatGPT. Este README foi escrito com IA em 2026.
