# STOCK.IO

Marketplace web para divulgação de lojas, catálogo de produtos, categorias hierárquicas, avaliações e comentários.

Projeto desenvolvido durante o processo trainee da **CJR** (empresa júnior de computação da Universidade de Brasília), a partir de uma especificação comum às equipes participantes; este repositório reúne a versão construída pela nossa equipe (backend e frontend integrados em uma vitrine única). Para consultar o histórico completo de commits, branches e desenvolvimento original, acesse os dois repositórios originais:

- **Backend original:** [cauamc2006-sketch/back-PT-2026-2](https://github.com/cauamc2006-sketch/back-PT-2026-2)
- **Frontend original:** [cauamc2006-sketch/front-PT-2026-2](https://github.com/cauamc2006-sketch/front-PT-2026-2)

## Equipe

- Caua Mendes Coelho — [@cauamc2006-sketch](https://github.com/cauamc2006-sketch)
- Igor Dantas Araújo — [@IgorDARAUJO](https://github.com/IgorDARAUJO)
- Lucas Nunes — [@lucastnunes06](https://github.com/lucastnunes06)
- Matheus Moretti Soares — [@Boynic3](https://github.com/Boynic3)

## Minha atuação

Minha atuação principal foi no desenvolvimento do **backend** com **TypeScript**, **NestJS**, **Prisma ORM** e **PostgreSQL**, além do apoio à integração com o **frontend** em **Next.js** e **Tailwind CSS**. Entre as frentes implementadas no código do repositório estão:

- Estruturação da API RESTful em módulos NestJS (`auth`, `user`, `loja`, `produto`, `categorias`, `avaliacao-loja`, `avaliacao-produto`, `comentarios` e `prisma`), com validação global de DTOs via `class-validator` e `ValidationPipe`.
- Modelagem relacional no Prisma (`prisma/schema.prisma`) e scripts SQL de referência (`database/modelo_bd.sql`), cobrindo usuários, lojas, categorias com hierarquia pai/filho, produtos, galeria de imagens ordenadas, avaliações e comentários.
- Autenticação com **JWT** (`@nestjs/jwt` e `passport-jwt`) e hash de senhas com **bcrypt**, além de regras de autorização por propriedade nas rotas protegidas (edição/remoção restrita ao dono da conta, loja, produto, avaliação ou comentário).
- Apoio à integração entre os endpoints REST do backend e os clientes HTTP do frontend em `frontend/lib/`.

## Funcionalidades

- **Cadastro e autenticação de usuários:** registro de conta (`POST /user`), login com emissão de token JWT (`POST /auth/login`), consulta e atualização de perfil (`GET /user/me/profile`, `PATCH /user/:id`) e alteração de senha (`PATCH /user/me/password`).
- **Gestão de lojas:** criação, listagem, visualização, edição, remoção e upload de imagens de lojas (`/loja` e `/loja/upload`).
- **Catálogo de produtos e galeria de imagens:** cadastro, listagem (com filtro opcional por `lojaId`), edição, remoção, upload de múltiplas imagens e reordenação de galeria (`/produto`, `/produto/upload`, `/produto/:id/imagens`).
- **Categorias hierárquicas:** listagem de categorias raiz e subcategorias (`GET /categorias?raiz=true` e `GET /categorias?categoriaPaiId=...`), com páginas dedicadas por slug no frontend (`/categoria/[slug]`), busca e ordenação.
- **Avaliações e comentários:** avaliações com nota e comentário para lojas (`/avaliacao-loja`) e produtos (`/avaliacao-produto`), com restrição de uma avaliação por usuário e bloqueio de autoavaliação, além de comentários vinculados às avaliações (`/comentarios`).
- **Interface web:** feed principal (`/`), páginas de login (`/login`) e cadastro (`/cadastro`), listagem e detalhes de produtos (`/produtos`, `/produtos/[id]`), listagem e página de lojas (`/lojas`, `/lojas/[id]`), tela de comentários (`/comentarios`) e área de perfil (`/perfil`).

## Stack

### Backend
- Node.js e TypeScript
- NestJS 12 (`@nestjs/core`, `@nestjs/common`, `@nestjs/platform-express`)
- Prisma ORM (`@prisma/client` e `prisma`)
- Autenticação: `@nestjs/jwt`, `@nestjs/passport`, `passport-jwt`, `bcrypt`
- Validação: `class-validator` e `class-transformer`
- Qualidade e testes configurados: `oxlint`, `prettier`, `jest` e `supertest`

### Frontend
- Next.js 16 (App Router) e React 19
- TypeScript
- Tailwind CSS v4
- ESLint (`eslint-config-next`)

### Banco de dados
- PostgreSQL (schema Prisma com 9 modelos e migration inicial)

## Arquitetura

O fluxo principal da aplicação segue a separação entre interface web e API REST:

```text
Frontend (Next.js / React - porta 3000)
   └─► Clientes HTTP (fetch + Bearer JWT em frontend/lib/)
          └─► Backend REST API (NestJS - porta 3001)
                 └─► Prisma ORM (backend/prisma/schema.prisma)
                        └─► PostgreSQL (porta 5432)
```

Arquivos enviados pelos endpoints de upload de loja e produto são armazenados localmente em `backend/uploads/` e servidos estaticamente pelo Express em `/uploads/`.

## Estrutura do repositório

```text
stockio-vitrine/
├── backend/                  # API REST NestJS + Prisma ORM
│   ├── database/             # Scripts SQL de referência e modelagem
│   ├── docs/                 # Documentação de modelagem do banco
│   ├── prisma/               # schema.prisma, migrations e seed.js
│   ├── src/                  # Módulos, controllers, services e DTOs
│   ├── test/                 # Configuração e spec e2e
│   └── testes_insomnia/      # Evidências de testes manuais de API
├── frontend/                 # Aplicação Next.js (App Router + Tailwind)
│   ├── app/                  # Páginas e componentes React
│   ├── lib/                  # Configuração e clientes de consumo da API
│   └── public/               # Ícones, ilustrações e assets estáticos
├── docs/
│   └── screenshots/          # Capturas de tela da aplicação
├── docker-compose.yml        # Serviço PostgreSQL local (credenciais fictícias)
└── .gitignore
```

## Como rodar localmente

### Pré-requisitos
- Node.js (v22+ recomendado) e `npm`
- **Docker Desktop** (forma mais rápida) **ou** **PostgreSQL** instalado localmente

### 1. Banco de dados

Escolha **uma** das opções abaixo:

#### Opção A — Com Docker (recomendado)
Certifique-se de que o **Docker Desktop** esteja aberto e em execução (`Engine running`), e execute na raiz do repositório:

```bash
docker compose up -d
```

Isso sobe um container PostgreSQL local na porta `5432` com usuário, senha e banco fictícios definidos em `docker-compose.yml` (os mesmos usados no `backend/.env.example`).

> **Atenção se você já tiver PostgreSQL instalado na máquina:** se outro PostgreSQL já estiver usando a porta `5432`, o Prisma pode conectar no banco local errado e falhar com `P1000: Authentication failed`. Nesse caso, pare o serviço local do PostgreSQL antes de usar o Docker, ou siga pela **Opção B**.

#### Opção B — Sem Docker (PostgreSQL local)
1. Crie um banco vazio no seu PostgreSQL local (ex.: `CREATE DATABASE stockio;`).
2. Ao configurar o `backend/.env` no passo seguinte, ajuste `DATABASE_URL` com o seu usuário, senha, porta e nome do banco local:

```env
DATABASE_URL="postgresql://SEU_USUARIO:SUA_SENHA@localhost:5432/stockio?schema=public"
```

*(Opcionalmente, os scripts SQL de referência também estão disponíveis em `backend/database/modelo_bd.sql` e `backend/database/seeds.sql`.)*

### 2. Backend (`http://localhost:3001`)

```bash
cd backend
npm install
```

Crie o arquivo `backend/.env` a partir do modelo:

```bash
# Linux/macOS/Git Bash/PowerShell
cp .env.example .env
```

*(No Prompt de Comando do Windows / CMD, use `copy .env.example .env`.)*

Gere o cliente Prisma, aplique as migrations, popule o banco com dados iniciais (opcional, mas recomendado para ver categorias, lojas e produtos) e inicie a API:

```bash
npx prisma generate
npx prisma migrate deploy
npm run seed
npm run start:dev
```

A API ficará disponível em `http://localhost:3001`.

### 3. Frontend (`http://localhost:3000`)

Em outro terminal:

```bash
cd frontend
npm install
cp .env.example .env.local
npm run dev
```

*(No CMD do Windows, use `copy .env.example .env.local`.)*

A aplicação web ficará disponível em `http://localhost:3000`.

### Solução de problemas comuns

- **`failed to connect to the docker API` / `dockerDesktopLinuxEngine`:** o Docker Desktop está fechado ou ainda iniciando. Abra o Docker Desktop, aguarde o status `Engine running` e rode `docker compose up -d` novamente.
- **`Error: P1000: Authentication failed` no `prisma migrate deploy`:**
  - Se estiver usando **Docker**, provavelmente já existe um PostgreSQL local ocupando a porta `5432` (no Windows, ex.: `Stop-Service postgresql-x64-18` em PowerShell como Administrador) ou você subiu o container com outro usuário/volume antigo.
  - Se estiver usando **PostgreSQL local (Opção B)**, confira usuário, senha e nome do banco na `DATABASE_URL` do arquivo `backend/.env`.
- **Frontend carrega, mas não lista produtos:** confirme que o backend está rodando em `http://localhost:3001`, que `frontend/.env.local` aponta para `NEXT_PUBLIC_API_URL=http://localhost:3001` e que o comando `npm run seed` foi executado no backend.

## Variáveis de ambiente

| Variável | Onde é usada | Finalidade | Exemplo fictício |
|---|---|---|---|
| `DATABASE_URL` | `backend/.env` | String de conexão do PostgreSQL para o Prisma | `postgresql://stockio:stockio@localhost:5432/stockio?schema=public` |
| `JWT_SECRET` | `backend/.env` | Chave secreta usada na assinatura e validação de tokens JWT | `troque-esta-chave-em-ambiente-local` |
| `PORT` | `backend/.env` | Porta HTTP do servidor NestJS | `3001` |
| `NEXT_PUBLIC_API_URL` | `frontend/.env.local` | URL base da API consumida pelo frontend | `http://localhost:3001` |

## Testes, lint e build

### Backend (`backend/`)
- Lint: `npm run lint` (`oxlint --type-aware src/ test/`)
- Build: `npm run build` (`nest build`)
- Testes unitários: `npm run test` (`jest`) — o projeto possui arquivos `.spec.ts` gerados pelo NestJS CLI e um teste e2e básico (`npm run test:e2e`), sem suíte completa de testes de integração automatizados.

### Frontend (`frontend/`)
- Lint: `npm run lint` (`eslint`)
- Build: `npm run build` (`next build`)
- Testes automatizados: não há suíte de testes automatizados configurada em `frontend/package.json`.

## Prints

### Tela de login
![Tela de login do STOCK.IO](docs/screenshots/login.png)

### Tela de cadastro
![Tela de cadastro do STOCK.IO](docs/screenshots/cadastro.png)

> Os prints das telas dinâmicas com dados do catálogo (feed principal, produtos, lojas e perfil autenticado) serão adicionados em [`docs/screenshots/`](docs/screenshots/) após execução local completa com banco PostgreSQL populado.

## Repositórios originais

Para consultar o histórico original de commits, branches e pull requests da equipe durante o processo trainee da CJR:

- **Backend:** [cauamc2006-sketch/back-PT-2026-2](https://github.com/cauamc2006-sketch/back-PT-2026-2)
- **Frontend:** [cauamc2006-sketch/front-PT-2026-2](https://github.com/cauamc2006-sketch/front-PT-2026-2)

## Contexto e aprendizados

O STOCK.IO foi desenvolvido ao longo do processo trainee da CJR em formato de projeto em equipe com repositórios separados para backend e frontend. A experiência envolveu modelagem relacional em PostgreSQL, construção de APIs REST com NestJS e Prisma, controle de acesso com JWT, integração contínua entre branches da equipe e consumo dos endpoints no frontend em Next.js.

## Licença

Não foi definida uma licença open source formal para este repositório; o projeto foi desenvolvido para fins acadêmicos durante o processo trainee da CJR.
