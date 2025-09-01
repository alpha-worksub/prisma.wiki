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
- [External Integration](#external-integration) <!-- leave as placeholder to fill later -->
- [CI/CD Notes](#cicd-notes)
- [Troubleshooting](#troubleshooting)
- [Resources](#resources)

---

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

