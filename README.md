ï»¿# RF360 - Marketplace de TêÂ©cnicos de EletrêÂ´nica

Plataforma que conecta clientes a têÂ©cnicos especializados em reparo de eletrêÂ´nicos (celulares, notebooks, TVs, videogames, tablets, computadores e mais). Inclui orêÂ§amento automêÂ¡tico via WhatsApp, dashboard para têÂ©cnicos, sistema de avaliaêÂ§êÂµes e gamificaêÂ§êÂ£o.

## Stack TecnolêÂ³gico

- **Frontend:** Next.js 14+ (App Router), React 18, TypeScript
- **Styling:** TailwindCSS, Shadcn/ui
- **Backend:** Next.js API Routes, Prisma ORM
- **Database:** PostgreSQL (Supabase)
- **Auth:** Supabase Auth
- **Realtime:** Supabase Realtime
- **Storage:** Supabase Storage
- **AutomaêÂ§êÂ£o:** n8n Cloud (WhatsApp)
- **Deploy:** Vercel

## Estrutura do Projeto

```
arckhe-RF360/
ê¢âÅê¢ââ¬ê¢ââ¬ apps/
ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ web/                 # Next.js frontend
ê¢ââ       ê¢âÅê¢ââ¬ê¢ââ¬ app/             # App Router pages
ê¢ââ       ê¢âÅê¢ââ¬ê¢ââ¬ components/      # Componentes React
ê¢ââ       ê¢ââê¢ââ¬ê¢ââ¬ lib/             # UtilitêÂ¡rios
ê¢âÅê¢ââ¬ê¢ââ¬ packages/
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ database/            # Prisma schema e client
ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ ui/                  # Componentes UI compartilhados
ê¢âÅê¢ââ¬ê¢ââ¬ docs/                    # DocumentaêÂ§êÂ£o do projeto
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ prd.md               # Product Requirements Document
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ architecture.md      # Arquitetura têÂ©cnica
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ front-end-spec.md    # EspecificaêÂ§êÂ£o de UI
ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ backlog.md           # Backlog priorizado
ê¢ââê¢ââ¬ê¢ââ¬ doc/                     # Documentos originais
```

## PrêÂ©-requisitos

- Node.js 20+
- npm 10+ ou pnpm
- Conta Supabase (gratuita)
- (Opcional) Conta n8n Cloud

## Setup Local

### 1. Clone o repositêÂ³rio

```bash
git clone git@github.com:linnoff88-dev/RF360.git
cd RF360
```

### 2. Instale as dependêÂªncias

```bash
npm install
```

### 3. Configure as variêÂ¡veis de ambiente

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

## Scripts DisponêÂ­veis

| Comando | DescriêÂ§êÂ£o |
|---------|-----------|
| `npm run dev` | Inicia o servidor de desenvolvimento |
| `npm run build` | Gera build de produêÂ§êÂ£o |
| `npm run lint` | Executa o linter |
| `npm run type-check` | Verifica tipos TypeScript |
| `npm run db:generate` | Gera Prisma Client |
| `npm run db:push` | Aplica schema no banco |
| `npm run db:seed` | Popula banco com dados iniciais |

## ConfiguraêÂ§êÂ£o do Supabase

1. Crie um projeto em [supabase.com](https://supabase.com)
2. Habilite Row Level Security (RLS) nas tabelas
3. Configure Storage buckets: `avatars` (pêÂºblico), `documentos` (privado), `os-fotos` (privado)
4. Configure Authentication providers conforme necessêÂ¡rio

## DocumentaêÂ§êÂ£o

- [PRD - Requisitos do Produto](./docs/prd.md)
- [Arquitetura TêÂ©cnica](./docs/architecture.md)
- [EspecificaêÂ§êÂ£o de UI](./docs/front-end-spec.md)
- [Backlog Priorizado](./docs/backlog.md)

## Roadmap MVP

1. **Sprint 1:** FundaêÂ§êÂ£o (Setup, Schema, Auth, Layout)
2. **Sprint 2:** MêÂ³dulo TêÂ©cnico (Cadastro, Perfil, Dashboard)
3. **Sprint 3:** Ordens de ServiêÂ§o (CRUD, Status, Timeline)
4. **Sprint 4:** WhatsApp Core (Webhook, FSM, NotificaêÂ§êÂµes)
5. **Sprint 5:** Matching e OrêÂ§amento AutomêÂ¡tico

## LicenêÂ§a

ProprietêÂ¡rio - Todos os direitos reservados.

---

Desenvolvido com [BMAD Method](https://github.com/bmadcode/bmad-method)

---

Projeto  - ARCKHÉe