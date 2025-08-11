# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

### Development
- `pnpm dev` - Start development server with Turbopack
- `pnpm build` - Build for production
- `pnpm start` - Start production server

### Database
- Seed database: Make a POST request to `/seed` API route
- Database queries are in `app/lib/data.ts` using raw SQL with the `postgres` library

## Architecture Overview

This is a Next.js 15 dashboard application using the App Router pattern. It's a financial dashboard for managing invoices and customers.

### Key Architectural Decisions

1. **App Router with Server Components**: All components are Server Components by default. Use `"use client"` directive only when needed for interactivity.

2. **Database Layer**: Direct PostgreSQL queries without an ORM. All database functions are in `app/lib/data.ts` with corresponding TypeScript types in `app/lib/definitions.ts`.

3. **Authentication**: NextAuth v5 (beta) is configured. Authentication logic is handled through NextAuth's built-in providers.

4. **Styling**: Tailwind CSS with utility classes. Use `clsx` for conditional styling. Custom design tokens are defined in `tailwind.config.ts`.

5. **Component Organization**:
   - `app/ui/` contains all reusable components
   - Components are organized by feature (dashboard/, invoices/, customers/)
   - Shared components live at the root of `app/ui/`

### Important Patterns

- **Data Fetching**: Always fetch data in Server Components. Use parallel queries with `Promise.all()` when possible.
- **Error Handling**: Use Next.js error boundaries (`error.tsx` files) for route-level error handling.
- **Loading States**: Use `loading.tsx` files for route-level loading states, and skeleton components for granular loading UI.
- **Forms**: Server Actions are used for form submissions. Form components should use the `action` prop with async server functions.
- **Routing**: File-based routing in the `app/` directory. Dynamic routes use `[param]` syntax.

### Environment Variables

Required environment variables (see `.env.example`):
- `POSTGRES_URL`, `POSTGRES_PRISMA_URL`, `POSTGRES_URL_NO_SSL`, `POSTGRES_URL_NON_POOLING` - Database connections
- `AUTH_SECRET`, `AUTH_URL` - NextAuth configuration

### Notes

- This is a learning project from the Next.js tutorial, so it lacks typical production tooling (tests, linting)
- The codebase uses TypeScript throughout with strict mode enabled
- Path aliases are configured: `@/` maps to the project root