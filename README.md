# Next.js + Hono + NextAuth + Drizzle + Neon + TanStack Query Starter

A modern, type-safe full-stack starter using **Hono** for the API layer.

## Learning Through Git History

**This repository is designed to teach.** Each commit represents a step:

```bash
git log --oneline --reverse  # See all steps
git show <commit-hash>        # View step details
```

## Tech Stack

| Technology | Purpose |
|------------|---------|
| [Next.js 15](https://nextjs.org/) | React framework with App Router |
| [Hono](https://hono.dev/) | Lightweight, edge-ready API framework |
| [NextAuth v5](https://authjs.dev/) | Authentication |
| [Drizzle ORM](https://orm.drizzle.team/) | Type-safe database access |
| [Neon](https://neon.tech/) | Serverless Postgres |
| [TanStack Query](https://tanstack.com/query) | Data fetching and caching |
| [Tailwind CSS](https://tailwindcss.com/) | Utility-first styling |
| [shadcn/ui](https://ui.shadcn.com/) | UI components |

## Hono vs tRPC

This starter uses **Hono** instead of tRPC. Key differences:

| Aspect | Hono | tRPC |
|--------|------|------|
| Style | REST-style routes | RPC-style procedures |
| Type safety | Manual types or hono/client | Automatic inference |
| HTTP methods | Explicit (GET, POST, etc.) | Abstracted |
| Edge support | Native | Via adapters |
| Learning curve | Lower (familiar REST) | Higher (new paradigm) |
| Bundle size | Smaller | Larger |

### Code Comparison

**Server-side route definition:**
```typescript
// tRPC
const userRouter = router({
  getMe: protectedProcedure.query(async ({ ctx }) => {
    return ctx.db.query.users.findFirst(...)
  })
})

// Hono
app.get("/user/me", async (c) => {
  const session = c.get("session")
  if (!session) return c.json({ error: "Unauthorized" }, 401)
  return c.json(await db.query.users.findFirst(...))
})
```

**Client-side data fetching:**
```typescript
// tRPC
const { data } = api.user.getMe.useQuery()

// Hono
const { data } = useQuery({
  queryKey: ["user", "me"],
  queryFn: () => fetch("/api/user/me").then(r => r.json()),
})
```

## Getting Started

### Prerequisites

- Node.js 18+
- A [Neon](https://neon.tech/) database
- OAuth credentials (Google, GitHub)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repo-url>
   cd nextjs-hono-nextauth-drizzle-neon-tanstack
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   ```bash
   cp .env.example .env.local
   ```

   ```env
   DATABASE_URL="postgres://..."
   AUTH_SECRET="openssl rand -base64 32"
   AUTH_URL="http://localhost:3000"
   AUTH_GOOGLE_ID="..."
   AUTH_GOOGLE_SECRET="..."
   AUTH_GITHUB_ID="..."
   AUTH_GITHUB_SECRET="..."
   ```

4. **Push database schema**
   ```bash
   npm run db:push
   ```

5. **Start development server**
   ```bash
   npm run dev
   ```

## Project Structure

```
src/
├── app/
│   ├── api/
│   │   ├── [[...route]]/    # Hono catch-all route
│   │   └── auth/[...nextauth]/ # NextAuth handler
│   ├── login/               # Login page
│   ├── layout.tsx
│   └── page.tsx
├── components/
│   ├── header.tsx
│   └── providers.tsx
└── lib/
    ├── api/
    │   └── client.ts        # API client with types
    └── db/
        ├── index.ts
        └── schema.ts
```

## API Routes

| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/health` | Health check |
| GET | `/api/user/me` | Get current user |

## Tutorial Steps

| Step | Description |
|------|-------------|
| 1 | Environment variables |
| 2 | Next.js + Tailwind + shadcn/ui |
| 3 | Install dependencies (Hono, NextAuth, etc.) |
| 4 | Drizzle schema and config |
| 5 | NextAuth configuration |
| 6 | **Hono API routes** (key difference!) |
| 7 | Providers (simpler without tRPC) |
| 8 | Login page |
| 9 | Home page with Hono API calls |
| 10 | README documentation |

## When to Choose Hono Over tRPC

**Choose Hono when:**
- You prefer REST-style APIs
- You need edge/serverless optimization
- You want a smaller bundle
- You're building a public API
- Team is familiar with REST patterns

**Choose tRPC when:**
- You want automatic type inference
- Frontend and backend are tightly coupled
- You don't need a public API
- You prefer RPC-style calls

## License

MIT
