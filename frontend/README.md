# STOCK.IO — Frontend

Interface web do marketplace **STOCK.IO**, construída com Next.js (App Router), React, TypeScript e Tailwind CSS.

## Stack

- Next.js 16 (App Router + Turbopack)
- React 19
- TypeScript
- Tailwind CSS v4
- ESLint (`eslint-config-next`)

## Instalação

```bash
npm install
```

## Variável de ambiente

Copie `.env.example` para `.env.local`:

```bash
cp .env.example .env.local
```

Variável esperada:

- `NEXT_PUBLIC_API_URL`: URL base da API NestJS (padrão `http://localhost:3001`)

## Execução

```bash
npm run dev
```

A aplicação sobe na porta `3000`: `http://localhost:3000`.

## Scripts disponíveis

- `npm run dev` — inicia o servidor de desenvolvimento (`next dev`)
- `npm run build` — gera o build de produção (`next build`)
- `npm run start` — inicia o servidor de produção (`next start`)
- `npm run lint` — executa o ESLint

## Principais telas

- `/` — feed principal com banner, listagem de categorias, barra de pesquisa e grade de produtos
- `/login` e `/cadastro` — autenticação e criação de conta
- `/categoria/[slug]` — listagem de produtos por categoria, filtro por subcategoria, busca e ordenação
- `/produtos` e `/produtos/[id]` — catálogo de produtos e página de detalhes com galeria e avaliações
- `/lojas` e `/lojas/[id]` — busca/paginação de lojas e página individual da loja
- `/comentarios` — visualização e gerenciamento de comentários em avaliações
- `/perfil` — perfil do usuário autenticado, edição de dados, senha, lojas e produtos
