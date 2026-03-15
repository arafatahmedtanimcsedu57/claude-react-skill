# Next.js App Router Patterns

## Server vs Client Component Decision Tree

```
Does the component need...
├── Event handlers (onClick, onChange, onSubmit)?  → Client
├── React hooks (useState, useEffect, useContext)? → Client
├── Browser APIs (window, localStorage, navigator)?→ Client
├── State from RTK or Zustand stores?              → Client
├── None of the above?                             → Server (default)
```

Keep Server Components as the default. Move the smallest possible subtree to `'use client'` — push client boundaries down to leaf components.

```typescript
// GOOD — Server Component fetches, Client Component handles interaction
// src/app/users/page.tsx (Server Component — no 'use client')
import { UserApiRepository } from '@/infrastructure/repositories/user-api-repository';
import { UserListClient } from '@/app/users/_components/UserListClient';

export default async function UsersPage(): Promise<React.ReactNode> {
  const userRepo = new UserApiRepository();
  const users = await userRepo.findAll();

  return (
    <main>
      <h1>Users</h1>
      <UserListClient initialUsers={users} />
    </main>
  );
}

// src/app/users/_components/UserListClient.tsx (colocated with route)
'use client';
// Only this component is client-side — minimal client boundary
```

## Data Fetching Patterns

### Server Component with async fetch

```typescript
// src/app/products/page.tsx
import { ProductApiRepository } from '@/infrastructure/repositories/product-api-repository';
import { ProductGrid } from '@/components/features/ProductGrid';

export default async function ProductsPage(): Promise<React.ReactNode> {
  const productRepo = new ProductApiRepository();
  const products = await productRepo.findAll();

  return <ProductGrid products={products} />;
}
```

### Parallel data loading

```typescript
// Load multiple resources in parallel — don't waterfall
export default async function DashboardPage(): Promise<React.ReactNode> {
  const userRepo = new UserApiRepository();
  const orderRepo = new OrderApiRepository();

  // Parallel fetch — both start immediately
  const [user, recentOrders] = await Promise.all([
    userRepo.findById(userId),
    orderRepo.findRecent(userId),
  ]);

  return (
    <Dashboard>
      <UserSummary user={user} />
      <OrderList orders={recentOrders} />
    </Dashboard>
  );
}
```

### Streaming with Suspense

```typescript
// src/app/dashboard/page.tsx
import { Suspense } from 'react';

export default function DashboardPage(): React.ReactNode {
  return (
    <div>
      <h1>Dashboard</h1>

      {/* Fast — renders immediately */}
      <Suspense fallback={<StatsSkeleton />}>
        <DashboardStats />
      </Suspense>

      {/* Slow — streams in when ready */}
      <Suspense fallback={<ChartSkeleton />}>
        <AnalyticsChart />
      </Suspense>
    </div>
  );
}

// Each async component streams independently
async function DashboardStats(): Promise<React.ReactNode> {
  const stats = await statsRepo.getSummary(); // fast query
  return <StatsGrid stats={stats} />;
}

async function AnalyticsChart(): Promise<React.ReactNode> {
  const data = await analyticsRepo.getMonthlyData(); // slow query
  return <Chart data={data} />;
}
```

## Form Actions (React 19 + Next.js)

### Server Actions with `useActionState`

```typescript
// src/app/posts/actions.ts
'use server';

import { CreatePost } from '@/application/use-cases/create-post';
import { PostApiRepository } from '@/infrastructure/repositories/post-api-repository';

interface FormState {
  error: string | null;
  success: boolean;
}

export async function createPost(prevState: FormState, formData: FormData): Promise<FormState> {
  const title = formData.get('title') as string;
  const content = formData.get('content') as string;

  try {
    const postRepo = new PostApiRepository();
    const useCase = new CreatePost(postRepo);
    await useCase.execute({ title, content });
    return { error: null, success: true };
  } catch (err) {
    return { error: err instanceof Error ? err.message : 'Failed to create post', success: false };
  }
}
```

```typescript
// src/app/posts/_components/CreatePostForm.tsx
'use client';

import { useActionState } from 'react';
import { useFormStatus } from 'react-dom';
import { createPost } from '@/app/posts/actions';

function SubmitButton(): React.ReactNode {
  const { pending } = useFormStatus();
  return <button disabled={pending}>{pending ? 'Creating…' : 'Create Post'}</button>;
}

export function CreatePostForm(): React.ReactNode {
  const [state, formAction] = useActionState(createPost, { error: null, success: false });

  return (
    <form action={formAction}>
      <input name="title" required />
      <textarea name="content" required />
      {state.error && <p role="alert">{state.error}</p>}
      {state.success && <p>Post created!</p>}
      <SubmitButton />
    </form>
  );
}
```

## Error Handling

### Route-level error boundary

```typescript
// src/app/users/error.tsx
'use client';

interface ErrorProps {
  error: Error & { digest?: string };
  reset: () => void;
}

export default function UsersError({ error, reset }: ErrorProps): React.ReactNode {
  return (
    <div role="alert">
      <h2>Something went wrong</h2>
      <p>{error.message}</p>
      <button onClick={reset}>Try again</button>
    </div>
  );
}
```

### Global error boundary

```typescript
// src/app/global-error.tsx
'use client';

interface GlobalErrorProps {
  error: Error & { digest?: string };
  reset: () => void;
}

export default function GlobalError({ error, reset }: GlobalErrorProps): React.ReactNode {
  return (
    <html>
      <body>
        <h2>Something went wrong</h2>
        <button onClick={reset}>Try again</button>
      </body>
    </html>
  );
}
```

### Error Root Options (React 19)

React 19 adds `onCaughtError`, `onUncaughtError`, and `onRecoverableError` to `createRoot`/`hydrateRoot` for centralized error reporting:

```typescript
// In Next.js, configure via instrumentation or custom app setup.
// For non-Next.js React 19 apps:
import { hydrateRoot } from 'react-dom/client';

hydrateRoot(document.getElementById('root')!, <App />, {
  onCaughtError(error, errorInfo) {
    // Logged when an error boundary catches an error
    reportToErrorService('caught', error, errorInfo.componentStack);
  },
  onUncaughtError(error, errorInfo) {
    // Logged when an error is thrown and NOT caught by an error boundary
    reportToErrorService('uncaught', error, errorInfo.componentStack);
  },
  onRecoverableError(error, errorInfo) {
    // Logged when React recovers from an error automatically
    reportToErrorService('recoverable', error, errorInfo.componentStack);
  },
});
```

### Loading states

```typescript
// src/app/users/loading.tsx
export default function UsersLoading(): React.ReactNode {
  return (
    <div className="animate-pulse">
      <div className="h-8 w-48 bg-gray-200 rounded mb-4" />
      <div className="space-y-3">
        {Array.from({ length: 5 }).map((_, i) => (
          <div key={i} className="h-16 bg-gray-200 rounded" />
        ))}
      </div>
    </div>
  );
}
```

## Route Organization

### Feature-based route groups

```
src/app/
├── (auth)/                    # Route group — no URL segment
│   ├── login/page.tsx
│   ├── register/page.tsx
│   └── layout.tsx             # Auth-specific layout (no nav)
├── (dashboard)/               # Route group
│   ├── overview/page.tsx
│   ├── analytics/page.tsx
│   └── layout.tsx             # Dashboard layout (sidebar + nav)
├── users/
│   ├── page.tsx               # /users — list
│   ├── [id]/
│   │   ├── page.tsx           # /users/:id — detail
│   │   ├── edit/page.tsx      # /users/:id/edit
│   │   ├── loading.tsx
│   │   └── error.tsx
│   └── loading.tsx
├── layout.tsx                 # Root layout
├── not-found.tsx              # 404 page
└── global-error.tsx           # Global error boundary
```

### Route Handlers (API endpoints)

```typescript
// src/app/api/users/route.ts
import { NextResponse, type NextRequest } from 'next/server';
import { CreateUser } from '@/application/use-cases/create-user';
import { UserApiRepository } from '@/infrastructure/repositories/user-api-repository';

const userRepo = new UserApiRepository();
const createUser = new CreateUser(userRepo);

export async function POST(request: NextRequest): Promise<NextResponse> {
  const body = await request.json();

  try {
    const result = await createUser.execute(body);
    return NextResponse.json(result, { status: 201 });
  } catch (error) {
    return NextResponse.json(
      { error: error instanceof Error ? error.message : 'Internal error' },
      { status: 400 }
    );
  }
}
```

Route Handlers are thin — delegate all logic to Application use cases. They belong conceptually in the Infrastructure layer.

## Metadata

### Next.js `generateMetadata` (preferred for SSR/SEO)

```typescript
// Static metadata
export const metadata = {
  title: 'Users',
  description: 'Manage users',
};

// Dynamic metadata
export async function generateMetadata({ params }: { params: { id: string } }) {
  const userRepo = new UserApiRepository();
  const user = await userRepo.findById(params.id as UserId);

  return {
    title: user ? user.name : 'User not found',
  };
}
```

### React 19 Built-in Metadata

React 19 supports `<title>`, `<meta>`, and `<link>` directly in component render output — React hoists them to `<head>` automatically. Use for client-rendered or component-scoped metadata. Next.js `generateMetadata` remains preferred for SSR/SEO.

```typescript
function SettingsPage(): React.ReactNode {
  return (
    <>
      <title>Settings</title>
      <meta name="description" content="User settings" />
      <link rel="stylesheet" href="/settings.css" precedence="default" />
      <div>{/* page content */}</div>
    </>
  );
}
```

The `precedence` prop on `<link rel="stylesheet">` controls stylesheet insertion order and deduplication — React 19 manages loading and ordering automatically.

## Middleware

```typescript
// src/middleware.ts
import { NextResponse, type NextRequest } from 'next/server';

export function middleware(request: NextRequest): NextResponse {
  const token = request.cookies.get('auth-token');

  if (!token && request.nextUrl.pathname.startsWith('/dashboard')) {
    return NextResponse.redirect(new URL('/login', request.url));
  }

  return NextResponse.next();
}

export const config = {
  matcher: ['/dashboard/:path*', '/users/:path*'],
};
```

## Performance Patterns

### Dynamic imports for heavy client components

```typescript
import dynamic from 'next/dynamic';

const HeavyChart = dynamic(() => import('@/components/features/HeavyChart'), {
  loading: () => <ChartSkeleton />,
  ssr: false, // skip server rendering for browser-only components
});
```

### Image and font optimization

```typescript
import Image from 'next/image';
import { Inter } from 'next/font/google';

const inter = Inter({ subsets: ['latin'] });

// Always use next/image for images — automatic optimization
<Image src="/hero.png" alt="Hero" width={1200} height={600} priority />

// Always use next/font — no layout shift, self-hosted
<body className={inter.className}>
```
