# STOCK.IO — Backend

API RESTful do projeto **STOCK.IO**, responsável por autenticação, cadastro de usuários, lojas, categorias hierárquicas, catálogo de produtos, upload de imagens, avaliações e comentários.

## Stack

- TypeScript e Node.js
- NestJS 12
- Prisma ORM + PostgreSQL
- JWT (`@nestjs/jwt`, `passport-jwt`) e `bcrypt`
- `class-validator` e `class-transformer`

## Instalação

```bash
npm install
```

## Variáveis de ambiente

Copie `.env.example` para `.env` e ajuste os valores locais:

```bash
cp .env.example .env
```

Variáveis esperadas:

- `DATABASE_URL`: string de conexão PostgreSQL
- `JWT_SECRET`: segredo para assinatura/validação de tokens JWT
- `PORT`: porta da API (padrão `3001`)

## Banco de dados e migrations

```bash
npx prisma migrate deploy
npx prisma generate
npm run seed
```

Também há scripts SQL de referência em `database/modelo_bd.sql` e `database/seeds.sql`, além da documentação em `docs/modelagem.md`.

## Execução

```bash
npm run start:dev
```

O servidor sobe por padrão em `http://localhost:3001`.

## Scripts disponíveis

- `npm run start:dev` — inicia em modo desenvolvimento com watch
- `npm run build` — compila o projeto (`nest build`)
- `npm run start:prod` — executa a versão compilada (`node dist/main`)
- `npm run lint` — executa `oxlint --type-aware src/ test/`
- `npm run format` — formata com Prettier
- `npm run seed` — popula o banco via `prisma/seed.js`
- `npm run test` — executa testes unitários com Jest
- `npm run test:e2e` — executa teste e2e em `test/app.e2e-spec.ts`

## Principais módulos e rotas

- `/auth` — login (`POST /auth/login`)
- `/user` — criação, perfil autenticado/público, alteração de senha e gerenciamento de conta
- `/loja` — CRUD de lojas e upload de imagens (`POST /loja/upload`)
- `/produto` — CRUD de produtos, upload e gerenciamento de imagens (`POST /produto/upload`, `/produto/:id/imagens`)
- `/categorias` — CRUD de categorias com suporte a hierarquia (`?raiz=true`, `?categoriaPaiId=...`)
- `/avaliacao-loja` — avaliações de lojas
- `/avaliacao-produto` — avaliações de produtos
- `/comentarios` — comentários vinculados a avaliações de loja ou produto
