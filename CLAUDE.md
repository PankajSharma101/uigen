# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.
## Commands

```bash
# Initial setup (install deps + generate Prisma client + run migrations)
npm run setup

# Development server (with Turbopack)
npm run dev

# Build for production
npm run build

# Lint
npm run lint

# Run all tests
npm test

# Run a single test file
npx vitest run src/components/chat/__tests__/ChatInterface.test.tsx

# Reset the database
npm run db:reset
```

## Environment

Copy `.env` and set `ANTHROPIC_API_KEY`. Without it, a mock provider returns static code instead of calling Claude.

The `JWT_SECRET` env var defaults to `"development-secret-key"` — set it in production.

## Architecture

UIGen is a Next.js 15 (App Router) application where users describe React components in a chat interface and see them rendered live.

### Core data flow

1. User sends a message → `POST /api/chat` (`src/app/api/chat/route.ts`)
2. The API reconstructs a `VirtualFileSystem` from serialized client state, then calls Claude via Vercel AI SDK (`streamText`) with two tools: `str_replace_editor` and `file_manager`
3. Claude's tool calls stream back to the client; `ChatContext` passes each tool call to `FileSystemContext.handleToolCall`, which mutates the in-memory `VirtualFileSystem`
4. `PreviewFrame` re-renders whenever `refreshTrigger` changes — it builds an ES module import map using `@babel/standalone` to transpile JSX→JS (client-side), creates blob URLs, and injects them into an `<iframe srcdoc>`
5. For authenticated users, the completed conversation and serialized file system are persisted to SQLite via Prisma on `onFinish`

### Virtual file system

`VirtualFileSystem` (`src/lib/file-system.ts`) is the central in-memory store. It is:
- Instantiated on the server for each chat request (reconstructed from the serialized `Record<string, FileNode>` sent in the request body)
- Maintained on the client via `FileSystemContext` (a React context wrapping a stable `VirtualFileSystem` instance)
- Serialized to JSON for persistence in the `Project.data` DB column

The two AI tools (`str_replace_editor`, `file_manager`) operate on the server-side instance. The client receives the tool calls as stream events and mirrors the mutations locally via `handleToolCall`.

### Preview pipeline (`src/lib/transform/jsx-transformer.ts`)

`createImportMap` transforms all files in the virtual FS using Babel, generates blob URLs, and builds an ES import map. Third-party packages resolve to `https://esm.sh/<package>`. Missing local imports get placeholder stub modules. `createPreviewHTML` wraps the result in an HTML document with React + ReactDOM loaded from esm.sh and injects it into the iframe.

### Auth

JWT-based, stored in an httpOnly cookie (`auth-token`). `src/lib/auth.ts` is server-only. Middleware (`src/middleware.ts`) runs on protected routes. Anonymous users can work without signing in; their session state (messages + file system) is tracked in `sessionStorage` via `anon-work-tracker.ts` and can be migrated to an account on sign-up.

### DB schema

Two models: `User` (email + bcrypt password) and `Project` (name, `messages` as JSON string, `data` as JSON string of serialized VFS nodes). Prisma client is generated to `src/generated/prisma`.

### Key contexts

- `FileSystemContext` — owns the `VirtualFileSystem`, exposes file CRUD, `refreshTrigger`, and `handleToolCall`
- `ChatContext` — wraps `useChat` from `@ai-sdk/react`, wires tool calls to `FileSystemContext`, serializes the VFS into each request body

### Testing

Vitest + jsdom + React Testing Library. Tests live in `__tests__` directories co-located with their source. The `@/` path alias works in tests via `vite-tsconfig-paths`.
