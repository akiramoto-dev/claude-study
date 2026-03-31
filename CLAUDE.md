# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev          # Development server (Turbopack)
npm run dev:daemon   # Dev server in background (logs to logs.txt)
npm run build        # Production build
npm run lint         # ESLint
npm run test         # Vitest tests
npm run setup        # Install deps + Prisma generate + migrate
npm run db:reset     # Reset SQLite database (destructive)
```

Run a single test file: `npx vitest run src/path/to/file.test.ts`

## Architecture

UIGen is a Next.js 15 (App Router) application that lets users generate React components via AI chat with live preview. The key architectural insight is that **no files are written to disk** — everything lives in an in-memory virtual file system.

### Core Data Flow

```
User prompt → /api/chat (POST) → streamText() with Claude Haiku
  → Claude calls tools (str_replace_editor / file_manager)
  → Tools modify VirtualFileSystem
  → onToolCall propagated to client
  → FileSystemContext updates in-browser VFS
  → PreviewFrame re-transpiles JSX via Babel standalone
  → Blob URLs generated → iframe srcdoc refreshed
```

### Key Modules

**`/src/lib/file-system.ts`** — `VirtualFileSystem` class: in-memory tree with JSON serialization. This is the central data structure shared between backend (tool execution) and frontend (preview/editor).

**`/src/lib/contexts/`** — Two React contexts power the app:
- `FileSystemContext` — owns the VFS instance; exposes `handleToolCall()` which Claude tool results flow through
- `ChatContext` — wraps Vercel AI SDK's `useChat`, sends serialized VFS to `/api/chat` on each request

**`/src/app/api/chat/route.ts`** — The streaming POST endpoint. Reconstructs VFS from serialized payload, calls `streamText()`, and saves the project to SQLite on `onFinish` (for authenticated users).

**`/src/lib/tools/`** — Two AI tools:
- `str_replace_editor` — create/edit/view/insert into files in VFS
- `file_manager` — rename/delete files in VFS

**`/src/lib/transform/jsx-transformer.ts`** — Babel standalone runs in-browser. Transpiles JSX/TSX, detects third-party imports (resolved via `esm.sh`), and produces blob URLs for each file. This is what makes the live preview work.

**`/src/lib/provider.ts`** — Returns either the real Anthropic Claude Haiku model or a mock provider (when `ANTHROPIC_API_KEY` is absent) that returns static demo components.

### Auth & Persistence

JWT sessions stored in httpOnly cookies (`auth.ts` + `middleware.ts`). Prisma with SQLite (`prisma/schema.prisma`) stores `User` and `Project` rows. Projects serialize VFS state and chat messages as JSON strings. Anonymous users get no persistence.

### Layout

`MainContent` (`/src/app/main-content.tsx`) renders the 3-panel UI: chat (left) + tabbed preview/editor (right). The preview tab shows the iframe; the code tab shows `FileTree` + Monaco `CodeEditor`.

## Environment Variables

| Variable | Required | Notes |
|---|---|---|
| `ANTHROPIC_API_KEY` | No | Falls back to mock provider |
| `JWT_SECRET` | No | Defaults to `"development-secret-key"` |

## Path Alias

`@/*` maps to `src/*` (configured in `tsconfig.json`).
