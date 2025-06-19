# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

### Core Commands
- `npm run dev` - Start development server with Turbopack
- `npm run build` - Build for production
- `npm run preview` - Build and preview production locally
- `npm run deploy` - Deploy to Cloudflare Workers (runs type check first)
- `npm run types` - TypeScript type checking without emitting files
- `npm test` - Run type checking and linting
- `npm run validate` - Run tests and build for production

### Database Commands
- `npm run reset-db` - Reset local D1 database using drop-and-create-tables.sql
- `npm run reset-db:prod` - Reset production D1 database

### Code Quality Commands
- `npm run lint` - Run ESLint with auto-fix
- `npm run lint:check` - Run ESLint without auto-fix
- `npm run pretty` - Format code with Prettier
- `npm run pretty:check` - Check code formatting with Prettier
- `npm run test:format` - Run types, linting, and formatting checks
- `npm run test:fix` - Run types, linting, and formatting with auto-fix

## Architecture Overview

### Technology Stack
- **Next.js 15.2.3** with App Router - Server-side rendering framework
- **React 19.0.0** - UI library with concurrent features
- **TypeScript 5.5.2** - Strict type safety throughout
- **Cloudflare Workers** - Serverless execution environment
- **Cloudflare D1** - SQL database with local dev support via Wrangler
- **Clerk** - Authentication and user management
- **TailwindCSS** - Utility-first styling with custom design system
- **OpenAI GPT-4** - AI recipe generation from ingredients

### Project Structure & Code Placement
ESLint boundaries plugin enforces clean architecture:

```
src/
├── app/              # Next.js App Router (can import shared + features)
│   ├── api/          # API routes (can only import shared modules)
│   └── core/         # Authenticated routes (protected by middleware)
├── components/       # Shared UI components
├── db/               # Database layer with migrations and types
├── features/         # Feature-specific modules (isolated from each other)
├── lib/              # Shared utilities, hooks, and types
└── server/           # Server-side utilities
```

**Import Rules:**
- **Shared modules** (`components/`, `db/`, `lib/`, `server/`) can only import other shared modules
- **Feature modules** can import shared modules and same-feature modules only
- **App routes** can import shared and feature modules
- **API routes** can ONLY import shared modules and must use Zod schemas

### Authentication & Routes
- **Clerk middleware** protects `/core/*` and `/auth/*` routes
- **Public routes:** Homepage, marketing pages
- **Protected routes:** All routes under `/core/*` require authentication
- **Dynamic params** in Next.js 15 are async - always `await params` in API routes and server components

### Database Schema
- **Recipes:** userId, title, description, preparationTime, complexity, ingredients (JSON), instructions (JSON)
- **Photos:** creatorId, filename, imageId, contentType, size, metadata
- Uses Zod schemas for validation (`src/db/types.ts`)

### API Route Requirements
- Must define method-specific Zod schemas: `PostSchema`, `PutSchema`, `PatchSchema`, `DeleteSchema`
- Must validate request bodies using `.parse()` or `.safeParse()`
- Enforced by custom ESLint plugin (`eslint-plugin-api-schema`)

### Design System
- **Primary Colors:** Warm Orange (#F28C38), Soft Green (#A8D5BA)
- **Supporting:** Charcoal Black (#1A1A1A), Clean White (#FFFFFF), Warm Gray (#D3D3D3)
- **Typography:** Inter font with semibold headings, readable body text
- **Components:** Rounded corners, subtle shadows, mobile-first responsive design

### Important Technical Notes
- **Never use `<Image/>` components** - use native `<img>` tags (OpenNext on Cloudflare requirement)
- **URL management:** Define all paths as functions in `src/lib/constants.ts` (e.g., `pathToRecipe(id)`)
- **Async dynamic APIs:** Always await `params`, `cookies()`, `headers()` in Next.js 15
- **Client Components:** Use `React.use(params)` instead of direct access

### AI Features
- Recipe generation from ingredient lists using OpenAI GPT-4
- Image analysis for ingredient recognition
- Recipe recommendations based on dietary preferences and complexity