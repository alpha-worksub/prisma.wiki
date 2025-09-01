
# Setup

> Template for a **Setup** Wiki page for `prisma/prisma`. Copy–paste and customize for your repository.

---

## Table of Contents
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Installation](#installation)
- [Project Initialization](#project-initialization)
- [Database Configuration](#database-configuration)
- [Prisma Schema](#prisma-schema)
- [Migrations](#migrations)
- [Generating & Using Prisma Client](#generating--using-prisma-client)
- [Seeding (Optional)](#seeding-optional)
- [Development Workflow](#development-workflow)
- [CI/CD Notes](#cicd-notes)
- [Troubleshooting](#troubleshooting)
- [External Integration](#external-integration)
- [Resources](#resources)

## Prerequisites
- Node.js: `>=18.x`
- Package manager: `npm`, `yarn`, or `pnpm`
- Database: <!-- e.g., PostgreSQL 14, MySQL 8, SQLite, SQL Server, MongoDB -->
- Access to environment variables/secrets manager

> **Tip:** Confirm compatibility: Node/DB versions and Prisma CLI version should align across dev and CI.

---

## Quick Start
```bash
# Choose your package manager
npm i -D prisma
npm i @prisma/client

# Initialize Prisma in your project
npx prisma init

# Create your first migration (after editing schema)
npx prisma migrate dev --name init

# Generate the Prisma Client
npx prisma generate
````

---

## Installation

Choose one:

```bash
# npm
npm i -D prisma && npm i @prisma/client

# yarn
yarn add -D prisma && yarn add @prisma/client

# pnpm
pnpm add -D prisma && pnpm add @prisma/client
```

---

## Project Initialization

```bash
npx prisma init
```

This creates:

* `prisma/schema.prisma`
* `.env` with `DATABASE_URL` placeholder

> **TODO:** Link your project’s “Folder Structure” wiki page here if available: `[Folder Structure](../Folder-Structure)`.

---

## Database Configuration

1. Create a database in your chosen engine.
2. Set `DATABASE_URL` in `.env`:

```env
# Example: PostgreSQL
DATABASE_URL="postgresql://USER:PASSWORD@HOST:PORT/DBNAME?schema=public"
```

3. (Optional) Add shadow DB for safe migrations in CI:

```env
SHADOW_DATABASE_URL="postgresql://USER:PASSWORD@HOST:PORT/SHADOW_DB?schema=public"
```

> **Security:** Never commit `.env`. Use `.gitignore` and secrets in CI.

---

## Prisma Schema

Edit `prisma/schema.prisma`:

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql" // mysql | sqlite | sqlserver | mongodb
  url      = env("DATABASE_URL")
}

// Example model
model User {
  id        String   @id @default(cuid())
  email     String   @unique
  createdAt DateTime @default(now())
}
```

> **TODO:** Add your domain models and relation notes here.

---

## Migrations

Create and apply migrations in development:

```bash
npx prisma migrate dev --name init
```

Apply in staging/production:

```bash
# Run during deploy/CI
npx prisma migrate deploy
```

View database:

```bash
npx prisma studio
```

---

## Generating & Using Prisma Client

Generate client (auto-runs on `postinstall` by default):

```bash
npx prisma generate
```

Use in code:

```ts
// src/db.ts
import { PrismaClient } from '@prisma/client'
export const prisma = new PrismaClient()
```

```ts
// example usage
import { prisma } from './db'
const users = await prisma.user.findMany()
```

---

## Seeding (Optional)

Configure a seed script in `package.json`:

```json
{
  "prisma": {
    "seed": "tsx prisma/seed.ts"
  },
  "scripts": {
    "seed": "prisma db seed"
  }
}
```

`prisma/seed.ts`:

```ts
import { PrismaClient } from '@prisma/client'
const prisma = new PrismaClient()

async function main() {
  await prisma.user.create({ data: { email: 'admin@example.com' } })
}

main().finally(async () => await prisma.$disconnect())
```

Run:

```bash
npx prisma db seed
```

---

## Development Workflow

* Edit `schema.prisma`
* `npx prisma migrate dev --name <change>`
* `npx prisma generate`
* Use `npx prisma studio` to inspect data
* Keep `.env` out of VCS; sync env with teammates via secrets manager

> **TODO:** Link to your team’s coding standards or migration policy.

---

## CI/CD Notes

* Install dependencies
* Ensure `DATABASE_URL` (and `SHADOW_DATABASE_URL` if needed) set in CI secrets
* Run:

  ```bash
  npx prisma generate
  npx prisma migrate deploy
  ```
* (Optional) Run seeds only in non-production:

  ```bash
  if [ "$ENV" != "prod" ]; then npx prisma db seed; fi
  ```

> **TODO:** Add your pipeline YAML snippet (GitHub Actions/GitLab CI/etc.).

---

## Troubleshooting

* **`P1001: Can’t reach database`**
  Check `DATABASE_URL`, network rules, and SSL params.
* **Migration conflicts**
  Rebase pending branches, run `prisma migrate dev` locally, avoid editing history in shared envs.
* **Client not updated**
  Run `npx prisma generate` after schema changes.
* **Long-running queries**
  Enable query logs and review indexes.

> **TODO:** Add project-specific known issues.

---

### With Web Frameworks
- **Next.js**: Create a singleton Prisma Client to avoid hot-reload issues.  
- **Express / Fastify**: Attach Prisma Client to the request context for easy access.

### With GraphQL
- Use **Apollo Server** or **Nexus** with Prisma Client to resolve queries and mutations.  
- Map GraphQL schema fields to Prisma model operations.

### With tRPC / REST
- Call Prisma Client methods directly inside routers or controllers.  
- Handle errors with middleware or error boundaries.

### With Authentication
- Combine with **NextAuth.js** or custom JWT strategy.  
- Store user sessions and roles in Prisma models.

### With Observability
- Enable Prisma query logging.  
- Integrate with **OpenTelemetry** for tracing DB performance.

### With Testing
- Use **SQLite in-memory** or a dedicated test DB.  
- Run migrations in CI before test execution.

---

## External Integration 
This section covers how to integrate **Prisma** with common frameworks and tools.

### With Web Frameworks
- **Next.js**: Create a singleton Prisma Client to avoid hot-reload issues.  
- **Express / Fastify**: Attach Prisma Client to the request context for easy access.

### With GraphQL
- Use **Apollo Server** or **Nexus** with Prisma Client to resolve queries and mutations.  
- Map GraphQL schema fields to Prisma model operations.

### With tRPC / REST
- Call Prisma Client methods directly inside routers or controllers.  
- Handle errors with middleware or error boundaries.

### With Authentication
- Combine with **NextAuth.js** or custom JWT strategy.  
- Store user sessions and roles in Prisma models.

### With Observability
- Enable Prisma query logging.  
- Integrate with **OpenTelemetry** for tracing DB performance.

### With Testing
- Use **SQLite in-memory** or a dedicated test DB.  
- Run migrations in CI before test execution.

---

## Resources

* [[Prisma Schema Reference](https://www.prisma.io/docs/reference/api-reference/prisma-schema-reference)](https://www.prisma.io/docs/reference/api-reference/prisma-schema-reference)
* [[Migrate](https://www.prisma.io/docs/orm/migrate)](https://www.prisma.io/docs/orm/migrate)
* [[Prisma Client](https://www.prisma.io/docs/orm/prisma-client)](https://www.prisma.io/docs/orm/prisma-client)
* [[Prisma Studio](https://www.prisma.io/docs/orm/tools/prisma-studio)](https://www.prisma.io/docs/orm/tools/prisma-studio)
* [[Best Practices](https://www.prisma.io/docs/guides)](https://www.prisma.io/docs/guides)
