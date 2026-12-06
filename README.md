[![arckhe-rf360 — ARCKHÉ AI](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-rf360/guia/)

# RF360 - Marketplace de Técnicos de Eletrônica

Plataforma que conecta clientes a técnicos especializados em reparo de eletrônicos (celulares, notebooks, TVs, videogames, tablets, computadores e mais). Inclui orçamento automático via WhatsApp, dashboard para técnicos, sistema de avaliações e gamificação.

## Stack Tecnológico

- **Frontend:** Next.js 14+ (App Router), React 18, TypeScript
- **Styling:** TailwindCSS, Shadcn/ui
- **Backend:** Next.js API Routes, Prisma ORM
- **Database:** PostgreSQL (Supabase)
- **Auth:** Supabase Auth
- **Realtime:** Supabase Realtime
- **Storage:** Supabase Storage
- **Automação:** n8n Cloud (WhatsApp)
- **Deploy:** Vercel

## Estrutura do Projeto

```
RF360/
├── apps/
│   └── web/                 # Next.js frontend
│       ├── app/             # App Router pages
│       ├── components/      # Componentes React
│       └── lib/             # Utilitários
├── packages/
│   ├── database/            # Prisma schema e client
│   └── ui/                  # Componentes UI compartilhados
├── docs/                    # Documentação do projeto
│   ├── prd.md               # Product Requirements Document
│   ├── architecture.md      # Arquitetura técnica
│   ├── front-end-spec.md    # Especificação de UI
│   └── backlog.md           # Backlog priorizado
└── doc/                     # Documentos originais
```

## Pré-requisitos

- Node.js 20+
- npm 10+ ou pnpm
- Conta Supabase (gratuita)
- (Opcional) Conta n8n Cloud

## Setup Local

### 1. Clone o repositório

```bash
git clone git@github.com:linnoff88-dev/RF360.git
cd RF360
```

### 2. Instale as dependências

```bash
npm install
```

### 3. Configure as variáveis de ambiente

```bash
cp .env.example .env.local
```

Edite `.env.local` com suas credenciais do Supabase:
- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`
- `DATABASE_URL`
- `DIRECT_URL`

### 4. Configure o banco de dados

```bash
# Gerar o Prisma Client
npm run db:generate

# Aplicar o schema no banco (push)
npm run db:push

# Rodar seed com dados iniciais
npm run db:seed
```

### 5. Inicie o servidor de desenvolvimento

```bash
npm run dev
```

Acesse [http://localhost:3000](http://localhost:3000)

## Scripts Disponíveis

| Comando | Descrição |
|---------|-----------|
| `npm run dev` | Inicia o servidor de desenvolvimento |
| `npm run build` | Gera build de produção |
| `npm run lint` | Executa o linter |
| `npm run type-check` | Verifica tipos TypeScript |
| `npm run db:generate` | Gera Prisma Client |
| `npm run db:push` | Aplica schema no banco |
| `npm run db:seed` | Popula banco com dados iniciais |

## Configuração do Supabase

1. Crie um projeto em [supabase.com](https://supabase.com)
2. Habilite Row Level Security (RLS) nas tabelas
3. Configure Storage buckets: `avatars` (público), `documentos` (privado), `os-fotos` (privado)
4. Configure Authentication providers conforme necessário

## Documentação

- [PRD - Requisitos do Produto](./docs/prd.md)
- [Arquitetura Técnica](./docs/architecture.md)
- [Especificação de UI](./docs/front-end-spec.md)
- [Backlog Priorizado](./docs/backlog.md)

## Roadmap MVP

1. **Sprint 1:** Fundação (Setup, Schema, Auth, Layout)
2. **Sprint 2:** Módulo Técnico (Cadastro, Perfil, Dashboard)
3. **Sprint 3:** Ordens de Serviço (CRUD, Status, Timeline)
4. **Sprint 4:** WhatsApp Core (Webhook, FSM, Notificações)
5. **Sprint 5:** Matching e Orçamento Automático

## Licença

Proprietário - Todos os direitos reservados.

---

Desenvolvido com [BMAD Method](https://github.com/bmadcode/bmad-method)
