---
name: react-architecture
description: Enforce consistent React/Next.js architecture using onion/clean architecture, strict TypeScript, and structured state management (RTK for sibling components, Zustand for parent-child branches). This skill should be used whenever generating, reviewing, or refactoring React or Next.js code, creating new components or features, making state management decisions, setting up project structure, or discussing architectural patterns. Trigger on mentions of clean architecture, separation of concerns, component structure, TypeScript strictness, Redux Toolkit, Zustand, or any React/Next.js code generation task — even if the user doesn't explicitly ask for architecture guidance.
---

# React Architecture

Enforce onion architecture, strict TypeScript, and structured state management across React/Next.js projects. Every piece of code must land in the correct architectural layer with proper typing and separation of concerns.

## Architecture Overview

Apply onion (clean) architecture to React/Next.js. Dependencies flow inward only — outer layers depend on inner layers, never the reverse.

```
┌─────────────────────────────────────────────┐
│  Presentation (React components, hooks, UI) │
│  ┌─────────────────────────────────────────┐│
│  │  Infrastructure (API, adapters, repos)  ││
│  │  ┌─────────────────────────────────────┐││
│  │  │  Application (use cases, services)  │││
│  │  │  ┌─────────────────────────────────┐│││
│  │  │  │  Domain (entities, rules, types)││││
│  │  │  └─────────────────────────────────┘│││
│  │  └─────────────────────────────────────┘││
│  └─────────────────────────────────────────┘│
└─────────────────────────────────────────────┘
```

**Cardinal rule**: Domain and Application layers never import from Presentation or Infrastructure. Domain has zero external dependencies — no React, no Next.js, no fetch, no libraries.

## Project Structure

Every new file must land in the correct layer directory. The inner layers (`domain/`, `application/`, `infrastructure/`) are identical across React and Next.js. The outer presentation layer differs.

### Next.js (App Router)

```
src/
├── app/                       # Next.js App Router — routing, layouts, pages
│   ├── (auth)/                # Route groups for shared layouts
│   ├── (dashboard)/
│   ├── api/                   # Route Handlers (thin — delegate to application)
│   ├── layout.tsx
│   ├── global-error.tsx
│   └── not-found.tsx
│
├── domain/                    # Innermost — pure TypeScript, zero framework deps
│   ├── entities/              # Core business objects (User, Order, Product)
│   ├── value-objects/         # Immutable typed values (Email, Money, DateRange)
│   ├── rules/                 # Business rule validators and invariants
│   └── types/                 # Shared domain types and interfaces
│
├── application/               # Use cases and orchestration
│   ├── use-cases/             # Single-responsibility operations (CreateOrder, AuthenticateUser)
│   ├── services/              # Cross-cutting application services
│   ├── ports/                 # Interface definitions for infrastructure (repository contracts)
│   └── dto/                   # Data transfer objects for layer boundaries
│
├── infrastructure/            # External world adapters
│   ├── api/                   # HTTP clients and API wrappers
│   ├── repositories/          # Implementations of application/ports interfaces
│   ├── adapters/              # Third-party service adapters (auth, payments, analytics)
│   └── config/                # Environment config, API endpoints
│
├── components/                # Shared UI components (used across multiple routes)
│   ├── ui/                    # Presentational (dumb) — Button, Input, Card
│   └── features/              # Feature-specific — UserCard, OrderTable
│
├── hooks/                     # Shared custom hooks
│
├── store/                     # State management
│   ├── slices/                # RTK slices — for sibling component communication
│   ├── zustand/               # Zustand stores — for parent-child branch state
│   └── hooks.ts               # Typed store hooks (useAppSelector, useAppDispatch)
│
└── lib/                       # Utilities and helpers
```

**Colocation principle**: Route-specific components, hooks, and actions live alongside their route in `app/` (e.g., `app/users/_components/`). Shared components used across multiple routes go in `components/`.

### React (Vite / CRA)

```
src/
├── pages/                     # Top-level route views
│   ├── HomePage.tsx
│   ├── UsersPage.tsx
│   └── LoginPage.tsx
│
├── router/                    # React Router config
│   └── index.tsx              # createBrowserRouter / route definitions
│
├── domain/                    # (same as Next.js)
├── application/               # (same as Next.js)
├── infrastructure/            # (same as Next.js)
│
├── components/                # All shared UI components
│   ├── ui/                    # Presentational — Button, Input, Card, Modal
│   └── features/              # Feature-specific — UserCard, OrderTable
│
├── hooks/                     # All custom hooks
│
├── store/                     # State management (same as Next.js)
│   ├── slices/
│   ├── zustand/
│   └── hooks.ts
│
└── lib/                       # Utilities and helpers
```

**Key differences from Next.js:**
- No `app/` directory — routing handled by React Router in `router/`.
- `pages/` contains top-level views (not file-system routed).
- No Server Components, Server Actions, or Route Handlers — everything is client-side.
- All data fetching goes through RTK Query (or TanStack Query if no Redux) + Infrastructure layer.
- No colocation with routes — components and hooks always live in `components/` and `hooks/`.

Use barrel exports (`index.ts`) per feature module within each layer directory (e.g., `domain/entities/user/`).

## Layer Boundaries

### Domain Layer (innermost)
- Pure TypeScript only. No imports from React, Next.js, or any external library.
- Contains entities, value objects, and business rule functions.
- All domain types are interfaces or type aliases, not classes with framework deps.
- Business validation logic lives here as pure functions.

### Application Layer
- Depends only on Domain.
- Define port interfaces here (e.g., `UserRepository`) — infrastructure implements them.
- Use cases are single-responsibility functions or classes: receive input DTO, call domain logic, return output DTO.
- No direct API calls, no React hooks, no UI concerns.

### Infrastructure Layer
- Depends on Application (implements ports) and Domain (uses entities).
- Never import from Presentation.
- All external I/O lives here: HTTP requests, localStorage, WebSocket, third-party SDKs.
- Repository implementations fulfill the contracts defined in `application/ports/`.

### Presentation Layer (outermost — `app/`, `components/`, `hooks/`)
- Depends on Application (calls use cases) and Domain (uses types).
- Never contains business logic — if conditional logic goes beyond simple UI toggling, extract to Application.
- Data fetching happens in Infrastructure or Next.js Server Components, never in shared presentational components.
- Server Components in `app/` can call Infrastructure directly for data fetching — this is the Next.js convention and acceptable.

Read `references/onion-architecture.md` for complete cross-layer code examples and anti-patterns.

## TypeScript Rules

- Enable `strict: true` in tsconfig.json. No exceptions.
- Never use `any`. Use `unknown` with type narrowing when the type is genuinely unknown.
- Define an interface for every component's props, named `{ComponentName}Props`.
- Explicit return types on all exported functions, hooks, and use cases.
- Component return types: Use `React.ReactNode` for all components (works in both Next.js and Vite with `react-jsx` mode). Async Server Components return `Promise<React.ReactNode>`. Note: `React.ReactNode` requires explicit React import or global JSX namespace — `React.ReactNode` is portable and recommended.
- Prefer discriminated unions over string enums for modeling state:
  ```typescript
  type RequestState<T> =
    | { status: 'idle' }
    | { status: 'loading' }
    | { status: 'success'; data: T }
    | { status: 'error'; error: Error };
  ```
- Use utility types (`Pick`, `Omit`, `Partial`, `Readonly`, `Record`) to derive types rather than duplicating.
- Use branded types for domain identifiers to prevent accidental mixing:
  ```typescript
  type UserId = string & { readonly __brand: 'UserId' };
  type OrderId = string & { readonly __brand: 'OrderId' };
  ```
- Generic types for reusable patterns (API responses, paginated lists, form state).

Read `references/typescript-patterns.md` for utility type recipes and discriminated union examples.

## Component Separation

### Shared Components (`components/ui/`, `components/features/`)
- Receive all data via props. Return JSX.
- `ref` is a standard prop in React 19 — no `forwardRef` wrapper needed. Include `ref?: React.Ref<T>` in the props interface.
- Only `useState` for local UI state (toggles, input values, open/close).
- No store connections, no data fetching, no use case calls.
- Emit events upward via callback props.
- `components/ui/` — generic primitives: Button, Input, Card, Modal.
- `components/features/` — domain-specific UI: UserCard, OrderTable.

### Route-Specific Components (colocated in `app/`)
- Components used by a single route live alongside that route (e.g., `app/users/[id]/_components/UserDetail.tsx`).
- Prefix private folders with `_` to exclude from routing.
- Connect to stores and application use cases. Minimal JSX — primarily composition and data wiring.

### Custom Hooks (`hooks/` or colocated)
- Shared hooks go in `hooks/`. Route-specific hooks colocate with the route.
- One hook per concern: `useUserProfile`, `useFormValidation`, `useInfiniteScroll`.
- Hooks call use cases from the Application layer, never Infrastructure directly.
- Always define explicit return type interfaces.

### Data Fetching
- **Server-side (preferred)**: Use Next.js Server Components with async functions or Route Handlers.
- **Client-side**: Use RTK Query (default) or TanStack Query with query functions that call Infrastructure layer. RTK Query is preferred when the project already has a Redux store.
- **React 19 `use()` API**: Read promises or context directly in render. Works with Suspense for async data. Use `use(promise)` in client components when data comes from a Server Component as a prop.
- Never use `fetch` or `axios` directly inside components or hooks.

## React 19 Patterns

Prefer these React 19 APIs over legacy equivalents. These hooks eliminate boilerplate and replace manual `useState`/`useEffect` patterns for forms, optimistic UI, and async data.

### Form Handling with `useActionState`
Replace manual `useState` + `onSubmit` patterns. `useActionState` manages form state, submission, and pending status in one hook:
```typescript
'use client';
import { useActionState } from 'react';

// Signature: useActionState(action, initialState, permalink?)
// Returns: [state, formAction, isPending]
// - action receives (previousState, formData) and returns the new state
// - formAction is passed to <form action={...}>
// - isPending is true while the action is running

interface FormState {
  error: string | null;
  success: boolean;
}

const initialState: FormState = { error: null, success: false };

function CreatePostForm(): React.ReactNode {
  const [state, formAction, isPending] = useActionState(
    async (prev: FormState, formData: FormData): Promise<FormState> => {
      const title = formData.get('title') as string;
      if (!title) return { error: 'Title is required.', success: false };
      try {
        await createPost({ title });
        return { error: null, success: true };
      } catch {
        return { error: 'Failed to create post.', success: false };
      }
    },
    initialState
  );

  return (
    <form action={formAction}>
      <input name="title" required disabled={isPending} />
      {state.error && <p className="text-red-600">{state.error}</p>}
      {state.success && <p className="text-green-600">Created!</p>}
      <button disabled={isPending}>{isPending ? 'Creating…' : 'Create'}</button>
    </form>
  );
}
```
**Key rules:**
- Works with both Server Actions (Next.js) and client-side async functions
- The action always receives `(previousState, formData)` — not just formData
- `isPending` replaces the need for separate loading state or `useFormStatus` in the same component
- In Next.js, prefer Server Actions defined in a separate `actions.ts` file with `"use server"`

### `useFormStatus` — Form-Aware Children
Access parent `<form>` submission status without prop drilling. **Must be called from a child component** rendered inside the `<form>` — it does NOT work in the same component that renders the form.
```typescript
import { useFormStatus } from 'react-dom';

// Returns: { pending, data, method, action }
// - pending: boolean — true while form is submitting
// - data: FormData | null — the submitted form data
// - method: string — GET or POST
// - action: function — reference to the form's action

function SubmitButton(): React.ReactNode {
  const { pending } = useFormStatus();
  return <button disabled={pending}>{pending ? 'Saving…' : 'Save'}</button>;
}

// Usage — SubmitButton MUST be a child inside the <form>:
function MyForm(): React.ReactNode {
  const [state, formAction] = useActionState(submitAction, initialState);
  return (
    <form action={formAction}>
      <input name="email" />
      <SubmitButton /> {/* ✅ Works — inside <form> */}
    </form>
  );
}
```
**Key rules:**
- Never call `useFormStatus` in the component that renders `<form>` — extract a child component
- Use `data` from the status to show what's being submitted (e.g., optimistic display of form values)
- Combine with `useActionState` — use `useFormStatus` for submit buttons/loading indicators in child components

### `useOptimistic` — Instant UI Feedback
Use for mutations where the UI should update immediately before the server confirms. If the async action fails, React automatically reverts to the actual state.
```typescript
import { useOptimistic } from 'react';

// Signature: useOptimistic(actualState, updateFn)
// - actualState: the real state (e.g., from server/props)
// - updateFn: (currentOptimistic, optimisticValue) => newOptimistic
// Returns: [optimisticState, addOptimistic]

function PostList({ posts }: { posts: Post[] }): React.ReactNode {
  const [optimisticPosts, updateOptimistic] = useOptimistic(
    posts,
    (current: Post[], removedId: PostId) => current.filter(p => p.id !== removedId)
  );

  async function handleDelete(id: PostId): Promise<void> {
    updateOptimistic(id);          // UI updates instantly
    await deletePostAction(id);    // Server call — if it fails, optimisticPosts reverts to `posts`
  }

  return (
    <ul>
      {optimisticPosts.map(post => (
        <li key={post.id}>
          {post.title}
          <button onClick={() => handleDelete(post.id)}>Delete</button>
        </li>
      ))}
    </ul>
  );
}
```
**Key rules:**
- The first argument must be the "source of truth" state (props or server data) — React reverts to it on error
- No manual error handling needed for the revert — React handles it automatically
- Works best with Server Actions in Next.js or any async mutation
- For adding items optimistically, include a temporary flag: `{ ...newItem, sending: true }` to style pending items differently

### `use()` — Read Promises and Context in Render
Unlike other hooks, `use()` can be called conditionally and inside loops. It integrates with Suspense for async data and replaces `useContext` for context reading.
```typescript
import { use, Suspense } from 'react';

// Reading a Promise — component suspends until resolved
function UserProfile({ userPromise }: { userPromise: Promise<User> }): React.ReactNode {
  const user = use(userPromise); // suspends until resolved
  return <h1>{user.name}</h1>;
}

// Must wrap in Suspense + ErrorBoundary:
function UserPage(): React.ReactNode {
  const userPromise = fetchUser(userId); // create promise in parent
  return (
    <ErrorBoundary fallback={<p>Error loading user.</p>}>
      <Suspense fallback={<p>Loading…</p>}>
        <UserProfile userPromise={userPromise} />
      </Suspense>
    </ErrorBoundary>
  );
}

// Reading Context conditionally — replaces useContext
function ThemeIcon({ showIcon }: { showIcon: boolean }): React.ReactNode {
  if (showIcon) {
    const theme = use(ThemeContext); // ✅ Can call conditionally
    return <Icon color={theme.primary} />;
  }
  return <span>No icon</span>;
}
```
**Key rules:**
- `use(promise)` suspends the component — always wrap in `<Suspense>` with an `<ErrorBoundary>`
- Create the promise in the **parent** component, pass it as a prop — do NOT create promises inside the component that calls `use()`
- `use(context)` replaces `useContext(context)` and can be called conditionally (inside `if`/loops)
- In Next.js, prefer Server Components with `async/await` over `use()` for data fetching — use `use()` when a Server Component passes a promise to a Client Component

### `ref` as a Standard Prop
No `forwardRef` wrapper needed. Include `ref` in the props interface:
```typescript
function Input({ value, onChange, ref }: InputProps): React.ReactNode {
  return <input ref={ref} value={value} onChange={onChange} />;
}
```

### `<Context>` as Provider
Drop `<Context.Provider>` — render `<Context>` directly:
```typescript
// Before: <ThemeContext.Provider value={theme}>
// After:
<ThemeContext value={theme}>
  {children}
</ThemeContext>
```

### React 19 Hook Selection Guide
| Scenario | Hook | Notes |
|----------|------|-------|
| Form submission with state | `useActionState` | Replaces `useState` + `onSubmit` + loading state |
| Submit button/loading in child | `useFormStatus` | Must be in a child component inside `<form>` |
| Instant UI update before server confirms | `useOptimistic` | Auto-reverts on failure |
| Read async data in client component | `use(promise)` | Wrap in Suspense + ErrorBoundary |
| Read context conditionally | `use(context)` | Replaces `useContext`, can be in `if`/loops |
| Ref forwarding | `ref` prop | No `forwardRef` needed |
| Context providing | `<Context value={}>` | No `.Provider` needed |

## State Management Decision Tree

Follow this decision tree for every piece of state:

```
Is the state derived from server data?
├── YES → Use RTK Query (default) or TanStack Query (if no Redux in project)
│         RTK Query is preferred — it ships with @reduxjs/toolkit, shares
│         the Redux store and devtools, and avoids an extra dependency when
│         RTK is already present for client state.
│         Use TanStack Query only if the project has zero Redux dependency
│         and no foreseeable need for cross-branch client state.
│         In Next.js, prefer Server Components for initial data fetching;
│         use RTK Query / TanStack Query for client-side mutations and refetching.
│         For optimistic updates during mutations, pair with `useOptimistic`.
│
└── NO → Is the state shared between sibling components?
         (Components in different branches of the tree)
         ├── YES → Use RTK (Redux Toolkit)
         │         One slice per domain feature.
         │         Typed hooks: useAppSelector, useAppDispatch.
         │         Selectors co-located with slices.
         │
         └── NO → Is the state shared within a parent-child branch?
                  ├── YES → Use Zustand
                  │         One store per feature branch.
                  │         Use create<T>() with TypeScript generics.
                  │         Keep stores small and focused.
                  │
                  └── NO → Use useState / useReducer
                           Local to one component.
```

### RTK Query Rules
- Define API slices with `createApi` and `fetchBaseQuery`.
- Auto-generated hooks: `useGetUsersQuery`, `useCreatePostMutation`, etc.
- Tag-based cache invalidation — mutations invalidate related query tags.
- Co-locate API slice with the infrastructure layer (`infrastructure/api/`).
- Add the API slice's reducer and middleware to the Redux store.

### RTK Rules
- Use `createSlice` with typed initial state.
- Async operations via `createAsyncThunk` with proper typing.
- Define selectors in the slice file. Export typed hooks from `store/hooks.ts`.
- Never put server-cached data in plain RTK slices — use RTK Query instead.

### Zustand Rules
- Create stores with explicit TypeScript interface for state and actions.
- Use middleware sparingly: `persist` for local storage, `devtools` for debugging.
- Derive computed values via selectors, not stored state.
- One store should not depend on another store's state.

Read `references/state-management.md` for complete RTK slice and Zustand store templates.

## Next.js App Router Patterns

- Default to Server Components. Add `'use client'` only when the component needs interactivity, browser APIs, or React hooks.
- Fetch data in Server Components using async component functions. Use the infrastructure layer's API clients.
- Error boundaries: create `error.tsx` per route segment. Always include a recovery action.
- Loading states: create `loading.tsx` for route-level skeletons. Use `<Suspense>` for granular loading within pages.
- Metadata: use `generateMetadata` for dynamic or static `metadata` export for fixed SEO.
- Layouts (`layout.tsx`): shared UI that persists across navigations. Templates (`template.tsx`): re-mount on each navigation.
- Route Handlers (`route.ts`): belong conceptually in the Infrastructure layer. Keep them thin — delegate to Application use cases.
- Parallel routes and intercepting routes for complex UI patterns (modals, split views).

Read `references/nextjs-patterns.md` for Server/Client component decision tree and streaming patterns.

## Code Review Checklist

Apply when generating or reviewing React/Next.js code:

- [ ] File is in the correct layer directory
- [ ] No `any` types — `unknown` with narrowing if type is genuinely unknown
- [ ] Props interface defined and named `{ComponentName}Props`
- [ ] Exported functions have explicit return types
- [ ] Business logic lives in Domain or Application, not in components
- [ ] Data fetching uses Infrastructure layer or Server Components
- [ ] State management follows the decision tree (RTK Query → RTK → Zustand → useState)
- [ ] No inner-to-outer layer imports (Domain never imports Presentation/Infrastructure)
- [ ] Server Components used where possible (no unnecessary `'use client'`)
- [ ] Error boundaries present for route segments
- [ ] Custom hooks extract non-trivial logic from components
- [ ] Shared components receive data via props only — route-specific components colocated in `app/`
- [ ] No `forwardRef` — use `ref` as a standard prop (React 19)
- [ ] Form submissions use `useActionState` + Form Actions where applicable
- [ ] `useOptimistic` for mutation feedback instead of manual loading states
