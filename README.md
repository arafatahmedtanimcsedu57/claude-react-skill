# React Architecture Skill for Claude Code

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill that enforces consistent, production-grade React/Next.js architecture. It guides code generation, reviews, and refactoring toward clean architecture, strict TypeScript, and structured state management — automatically.

## What It Does

When you write React or Next.js code with Claude Code, this skill activates and ensures:

- **Clean (onion) architecture** — Business logic stays in `domain/` and `application/`, UI stays in the presentation layer. Dependencies always flow inward.
- **Strict TypeScript** — No `any`, explicit return types, branded IDs, discriminated unions. Every prop gets a typed interface.
- **Right state tool for the job** — RTK Query for server data, RTK for cross-branch state, Zustand for parent-child branches, `useState` for local UI.
- **Framework-appropriate structure** — Next.js gets `app/` with colocated route components; React (Vite) gets `pages/` + React Router.
- **React 19 patterns** — `useActionState`, `useOptimistic`, `useFormStatus`, `use()`, ref-as-prop, `<Context>` as provider.

## When It Triggers

The skill activates automatically when you:

- Generate, review, or refactor any React/Next.js code
- Create new components or features
- Ask about state management, component structure, or architecture
- Mention clean architecture, separation of concerns, Redux Toolkit, Zustand, or TypeScript strictness

You don't need to invoke it manually — Claude Code picks it up from context.

## Installation

### Option 1: Clone into Claude Code skills directory

```bash
git clone https://github.com/<your-username>/react-architecture-skill.git ~/.claude/skills/react-architecture
```

### Option 2: Copy manually

```bash
git clone https://github.com/<your-username>/react-architecture-skill.git
cp -r react-architecture-skill ~/.claude/skills/react-architecture
```

### Option 3: Add as a Git submodule (team projects)

```bash
# In your project root
git submodule add https://github.com/<your-username>/react-architecture-skill.git .claude/skills/react-architecture
```

After installation, restart Claude Code. The skill will automatically activate when working on React/Next.js code.

## Project Structure

The skill enforces this architecture. Inner layers (`domain/`, `application/`, `infrastructure/`) are identical across React and Next.js. The outer presentation layer differs by framework.

### Next.js (App Router)

```
src/
├── app/                    # App Router (routes, layouts, pages)
│   ├── users/
│   │   ├── _components/    # Route-specific components (colocated)
│   │   ├── page.tsx
│   │   └── loading.tsx
│   └── layout.tsx
├── domain/                 # Pure business logic (zero dependencies)
├── application/            # Use cases, ports, DTOs
├── infrastructure/         # API clients, repositories
├── components/             # Shared UI (ui/ + features/)
├── hooks/                  # Shared custom hooks
├── store/                  # RTK slices + Zustand stores
└── lib/                    # Utilities
```

### React (Vite / CRA)

```
src/
├── pages/                  # Top-level route views (HomePage, UsersPage)
├── router/                 # React Router config
├── domain/                 # Pure business logic (same as Next.js)
├── application/            # Use cases, ports, DTOs (same as Next.js)
├── infrastructure/         # API clients, repositories (same as Next.js)
├── components/             # All shared UI (ui/ + features/)
├── hooks/                  # All custom hooks
├── store/                  # RTK slices + Zustand stores
└── lib/                    # Utilities
```

## State Management

State management follows a strict decision tree. Every piece of state must go through this flow:

```
Is the state derived from server data?
├── YES → RTK Query (default) or TanStack Query (if no Redux)
│
└── NO → Is the state shared between sibling components?
         (Components in different branches of the tree)
         ├── YES → Redux Toolkit (RTK)
         │
         └── NO → Is the state shared within a parent-child branch?
                  ├── YES → Zustand
                  │
                  └── NO → useState / useReducer
```

### RTK Query — Server & Cached Data

For all data fetched from APIs. Preferred when Redux is already in the project.

- Define API slices with `createApi` and `fetchBaseQuery`
- Auto-generated hooks: `useGetUsersQuery`, `useCreatePostMutation`, etc.
- Tag-based cache invalidation — mutations invalidate related query tags
- Co-locate API slices with the infrastructure layer (`infrastructure/api/`)
- In Next.js, prefer Server Components for initial data fetching; use RTK Query for client-side mutations and refetching
- For optimistic updates during mutations, pair with `useOptimistic`

### Redux Toolkit (RTK) — Sibling Component Communication

For client state shared across components in **different branches** of the component tree.

- One `createSlice` per domain feature with typed initial state
- Async operations via `createAsyncThunk` with proper typing
- Define selectors in the slice file
- Export typed hooks (`useAppSelector`, `useAppDispatch`) from `store/hooks.ts`
- Never put server-cached data in plain RTK slices — use RTK Query instead

### Zustand — Parent-Child Branch State

For client state shared within a **single parent-child branch** of the component tree.

- One store per feature branch with explicit TypeScript interface
- Use middleware sparingly: `persist` for local storage, `devtools` for debugging
- Derive computed values via selectors, not stored state
- Stores should not depend on each other

### Local State — useState / useReducer

For state scoped to a single component (toggles, input values, open/close).

### Store Directory Structure

```
store/
├── slices/                # RTK slices — one per domain feature
├── zustand/               # Zustand stores — one per feature branch
└── hooks.ts               # Typed store hooks (useAppSelector, useAppDispatch)
```

## React 19 Hook Selection Guide

| Scenario | Hook | Notes |
|----------|------|-------|
| Form submission with state | `useActionState` | Replaces `useState` + `onSubmit` + loading state |
| Submit button/loading in child | `useFormStatus` | Must be in a child component inside `<form>` |
| Instant UI update before server confirms | `useOptimistic` | Auto-reverts on failure |
| Read async data in client component | `use(promise)` | Wrap in Suspense + ErrorBoundary |
| Read context conditionally | `use(context)` | Replaces `useContext`, can be in `if`/loops |
| Ref forwarding | `ref` prop | No `forwardRef` needed |
| Context providing | `<Context value={}>` | No `.Provider` needed |

## Skill Files

| File | What It Covers |
|------|---------------|
| `SKILL.md` | Core rules — architecture layers, component separation, React 19 patterns, state management decision tree, code review checklist |
| `references/typescript-patterns.md` | Props interfaces, discriminated unions, branded types, ref-as-prop, ref cleanup, utility types, generic forms |
| `references/nextjs-patterns.md` | Server/Client component decisions, data fetching, Form Actions, streaming, error handling, metadata, route organization |
| `references/state-management.md` | RTK Query API slice template, RTK slice template, Zustand store template, `useOptimistic` pattern, anti-patterns |
| `references/onion-architecture.md` | Full cross-layer code example (User feature), port/adapter pattern, common anti-patterns |

## Examples

**"Create a form component"** — Claude will use `useActionState` + `<form action={fn}>` with `useFormStatus` for the submit button, not manual `useState` + `onSubmit`.

**"Add optimistic update to this mutation"** — Claude will use `useOptimistic` paired with a Server Action (Next.js) or mutation callback (React), not manual loading state.

**"Where should I put this API call?"** — Claude will put it in `infrastructure/repositories/`, expose it through an `application/ports/` interface, and consume it via a hook or Server Component.

**"Set up a new React Vite project"** — Claude will use `pages/` + `router/` instead of `app/`, skip Server Components, and wire data fetching through TanStack Query or RTK Query.

## Requirements

- [Claude Code CLI](https://docs.anthropic.com/en/docs/claude-code)
- React 19+
- Next.js 15+ (App Router) **or** React with Vite/CRA
- TypeScript with `strict: true`

## License

MIT
# claude-react-skill
