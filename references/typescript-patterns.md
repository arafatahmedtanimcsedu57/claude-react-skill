# TypeScript Patterns — Strict Typing Reference

## Props Interface Convention

Always name props `{ComponentName}Props` and define as an interface:

```typescript
interface UserCardProps {
  user: User;
  onEdit: (id: UserId) => void;
  isHighlighted?: boolean;
}

export function UserCard({ user, onEdit, isHighlighted = false }: UserCardProps): JSX.Element {
  // ...
}
```

**React 19: `ref` as a standard prop** — `forwardRef` is no longer needed. Include `ref` directly in the props interface:

```typescript
interface InputProps {
  value: string;
  onChange: (value: string) => void;
  ref?: React.Ref<HTMLInputElement>;  // ref is now a regular prop
}

export function Input({ value, onChange, ref }: InputProps): JSX.Element {
  return <input ref={ref} value={value} onChange={(e) => onChange(e.target.value)} />;
}
```

For components that extend HTML elements:

```typescript
interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  variant: 'primary' | 'secondary' | 'danger';
  isLoading?: boolean;
  ref?: React.Ref<HTMLButtonElement>;
}

export function Button({ variant, isLoading, children, ref, ...rest }: ButtonProps): JSX.Element {
  // ...
}
```

## Discriminated Unions

Model state machines with discriminated unions instead of boolean flags or string enums:

```typescript
// BAD — ambiguous state combinations
interface RequestState {
  isLoading: boolean;
  isError: boolean;
  data: User | null;
  error: Error | null;
}

// GOOD — each state is explicit and impossible to misuse
type RequestState<T> =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'success'; data: T }
  | { status: 'error'; error: Error };

// Usage with narrowing
function renderState(state: RequestState<User>): JSX.Element {
  switch (state.status) {
    case 'idle':
      return <p>Ready</p>;
    case 'loading':
      return <Spinner />;
    case 'success':
      return <UserCard user={state.data} />;  // TypeScript knows data exists
    case 'error':
      return <ErrorMessage error={state.error} />;  // TypeScript knows error exists
  }
}
```

Model domain states:

```typescript
type OrderStatus =
  | { type: 'draft' }
  | { type: 'submitted'; submittedAt: Date }
  | { type: 'processing'; estimatedCompletion: Date }
  | { type: 'shipped'; trackingNumber: string }
  | { type: 'delivered'; deliveredAt: Date }
  | { type: 'cancelled'; reason: string; cancelledAt: Date };
```

## Branded Types for Domain IDs

Prevent accidental ID mixing at compile time:

```typescript
// src/domain/types/branded.ts
declare const __brand: unique symbol;
type Brand<T, B extends string> = T & { readonly [__brand]: B };

export type UserId = Brand<string, 'UserId'>;
export type OrderId = Brand<string, 'OrderId'>;
export type ProductId = Brand<string, 'ProductId'>;

// Factory functions
export function toUserId(id: string): UserId {
  return id as UserId;
}

export function toOrderId(id: string): OrderId {
  return id as OrderId;
}

// Compile-time safety
function getOrder(id: OrderId): Promise<Order> { ... }

const userId = toUserId('123');
getOrder(userId); // TypeScript ERROR — UserId is not assignable to OrderId
```

## Utility Type Recipes

### Deriving types instead of duplicating

```typescript
// Full entity
interface User {
  id: UserId;
  email: Email;
  name: string;
  role: UserRole;
  createdAt: Date;
  updatedAt: Date;
}

// Derive create input — omit auto-generated fields
type CreateUserInput = Omit<User, 'id' | 'createdAt' | 'updatedAt'>;

// Derive update input — all fields optional except id
type UpdateUserInput = Pick<User, 'id'> & Partial<Omit<User, 'id'>>;

// Derive display model — pick only what UI needs
type UserSummary = Pick<User, 'id' | 'name' | 'email'>;

// Derive immutable version for domain entities
type ImmutableUser = Readonly<User>;
```

### Record for dictionaries

```typescript
// Map of entities by ID
type UserMap = Record<UserId, User>;

// Configuration objects
type FeatureFlags = Record<string, boolean>;

// Permission matrix
type PermissionMap = Record<UserRole, ReadonlyArray<Permission>>;
```

### Generic API response wrapper

```typescript
interface ApiResponse<T> {
  data: T;
  meta?: {
    page: number;
    totalPages: number;
    totalItems: number;
  };
}

interface PaginatedResponse<T> extends ApiResponse<T[]> {
  meta: {
    page: number;
    totalPages: number;
    totalItems: number;
  };
}
```

## `unknown` vs `any` — Migration Pattern

```typescript
// BAD
function parseResponse(data: any) {
  return data.user.name; // no safety
}

// GOOD — unknown with type guard
function isUser(value: unknown): value is User {
  return (
    typeof value === 'object' &&
    value !== null &&
    'id' in value &&
    'name' in value &&
    'email' in value
  );
}

function parseResponse(data: unknown): User {
  if (!isUser(data)) {
    throw new Error('Invalid user data');
  }
  return data; // TypeScript knows this is User
}
```

## Custom Hook Return Types

Always define an explicit return type interface:

```typescript
interface UseAuthReturn {
  user: User | null;
  isAuthenticated: boolean;
  login: (credentials: LoginCredentials) => Promise<void>;
  logout: () => Promise<void>;
  error: string | null;
}

export function useAuth(): UseAuthReturn {
  // implementation
}
```

## Ref Cleanup Functions (React 19)

React 19 ref callbacks can return a cleanup function, similar to `useEffect`:

```typescript
function MeasuredDiv({ onResize }: { onResize: (width: number) => void }): JSX.Element {
  return (
    <div
      ref={(node: HTMLDivElement | null): (() => void) | undefined => {
        if (!node) return undefined;

        const observer = new ResizeObserver(([entry]) => {
          onResize(entry.contentRect.width);
        });
        observer.observe(node);

        // Cleanup runs when the ref detaches
        return () => observer.disconnect();
      }}
    />
  );
}
```

## Generic Form State

```typescript
interface FormState<T> {
  values: T;
  errors: Partial<Record<keyof T, string>>;
  touched: Partial<Record<keyof T, boolean>>;
  isSubmitting: boolean;
  isValid: boolean;
}

interface UseFormReturn<T> {
  state: FormState<T>;
  setField: <K extends keyof T>(field: K, value: T[K]) => void;
  setError: (field: keyof T, message: string) => void;
  handleSubmit: (onSubmit: (values: T) => Promise<void>) => (e: React.FormEvent) => void;
  reset: () => void;
}

export function useForm<T extends Record<string, unknown>>(
  initialValues: T,
  validate?: (values: T) => Partial<Record<keyof T, string>>
): UseFormReturn<T> {
  // implementation
}
```

## tsconfig.json Strict Settings

```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "forceConsistentCasingInFileNames": true
  }
}
```
