# Onion Architecture — Code Examples & Patterns

## Cross-Layer Example: User Feature

### Domain Layer — Entity and Rules

```typescript
// src/domain/entities/user/user.ts
export interface User {
  id: UserId;
  email: Email;
  name: string;
  role: UserRole;
  createdAt: Date;
}

// src/domain/value-objects/email.ts
export type Email = string & { readonly __brand: 'Email' };

export function createEmail(value: string): Email {
  if (!value.includes('@') || value.length < 3) {
    throw new DomainError('Invalid email format');
  }
  return value as Email;
}

// src/domain/value-objects/user-id.ts
export type UserId = string & { readonly __brand: 'UserId' };

// src/domain/types/user-role.ts
export type UserRole = 'admin' | 'editor' | 'viewer';

// src/domain/rules/user-rules.ts
export function canEditContent(user: User): boolean {
  return user.role === 'admin' || user.role === 'editor';
}

export function canManageUsers(user: User): boolean {
  return user.role === 'admin';
}

// src/domain/errors/domain-error.ts
export class DomainError extends Error {
  constructor(message: string) {
    super(message);
    this.name = 'DomainError';
  }
}
```

No imports from React, Next.js, or any external library. Pure TypeScript only.

### Application Layer — Use Case and Port

```typescript
// src/application/ports/user-repository.ts
import type { User, UserId } from '@/domain/entities/user/user';
import type { Email } from '@/domain/value-objects/email';

export interface UserRepository {
  findById(id: UserId): Promise<User | null>;
  findByEmail(email: Email): Promise<User | null>;
  save(user: User): Promise<User>;
  delete(id: UserId): Promise<void>;
}

// src/application/dto/create-user-dto.ts
import type { UserRole } from '@/domain/types/user-role';

export interface CreateUserInput {
  email: string;
  name: string;
  role: UserRole;
}

export interface CreateUserOutput {
  user: User;
}

// src/application/use-cases/create-user.ts
import type { UserRepository } from '@/application/ports/user-repository';
import type { CreateUserInput, CreateUserOutput } from '@/application/dto/create-user-dto';
import { createEmail } from '@/domain/value-objects/email';

export class CreateUser {
  constructor(private readonly userRepo: UserRepository) {}

  async execute(input: CreateUserInput): Promise<CreateUserOutput> {
    const email = createEmail(input.email); // domain validation

    const existing = await this.userRepo.findByEmail(email);
    if (existing) {
      throw new Error('User with this email already exists');
    }

    const user = await this.userRepo.save({
      id: crypto.randomUUID() as UserId,
      email,
      name: input.name,
      role: input.role,
      createdAt: new Date(),
    });

    return { user };
  }
}
```

Application layer imports only from Domain. Defines the `UserRepository` port — Infrastructure implements it.

### Infrastructure Layer — Repository Implementation

```typescript
// src/infrastructure/repositories/user-api-repository.ts
import type { UserRepository } from '@/application/ports/user-repository';
import type { User, UserId } from '@/domain/entities/user/user';
import type { Email } from '@/domain/value-objects/email';
import { apiClient } from '@/infrastructure/api/client';

export class UserApiRepository implements UserRepository {
  async findById(id: UserId): Promise<User | null> {
    const response = await apiClient.get<User>(`/users/${id}`);
    return response.data ?? null;
  }

  async findByEmail(email: Email): Promise<User | null> {
    const response = await apiClient.get<User>(`/users/by-email/${email}`);
    return response.data ?? null;
  }

  async save(user: User): Promise<User> {
    const response = await apiClient.post<User>('/users', user);
    return response.data;
  }

  async delete(id: UserId): Promise<void> {
    await apiClient.delete(`/users/${id}`);
  }
}

// src/infrastructure/api/client.ts
import type { ApiResponse } from '@/infrastructure/api/types';

const BASE_URL = process.env.NEXT_PUBLIC_API_URL;

export const apiClient = {
  async get<T>(path: string): Promise<ApiResponse<T>> {
    const res = await fetch(`${BASE_URL}${path}`);
    if (!res.ok) throw new Error(`API error: ${res.status}`);
    return { data: await res.json() };
  },

  async post<T>(path: string, body: unknown): Promise<ApiResponse<T>> {
    const res = await fetch(`${BASE_URL}${path}`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(body),
    });
    if (!res.ok) throw new Error(`API error: ${res.status}`);
    return { data: await res.json() };
  },

  async delete(path: string): Promise<void> {
    const res = await fetch(`${BASE_URL}${path}`, { method: 'DELETE' });
    if (!res.ok) throw new Error(`API error: ${res.status}`);
  },
};
```

Infrastructure implements the port interface. All external I/O (fetch, APIs) lives here.

### Presentation Layer — Component and Hook

```typescript
// src/hooks/useCreateUser.ts — shared hook (used across multiple routes)
import { useState } from 'react';
import { CreateUser } from '@/application/use-cases/create-user';
import { UserApiRepository } from '@/infrastructure/repositories/user-api-repository';
import type { CreateUserInput } from '@/application/dto/create-user-dto';
import type { User } from '@/domain/entities/user/user';

interface UseCreateUserReturn {
  createUser: (input: CreateUserInput) => Promise<void>;
  user: User | null;
  error: string | null;
  isLoading: boolean;
}

const userRepo = new UserApiRepository();
const createUserUseCase = new CreateUser(userRepo);

export function useCreateUser(): UseCreateUserReturn {
  const [user, setUser] = useState<User | null>(null);
  const [error, setError] = useState<string | null>(null);
  const [isLoading, setIsLoading] = useState(false);

  const createUser = async (input: CreateUserInput): Promise<void> => {
    setIsLoading(true);
    setError(null);
    try {
      const result = await createUserUseCase.execute(input);
      setUser(result.user);
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Unknown error');
    } finally {
      setIsLoading(false);
    }
  };

  return { createUser, user, error, isLoading };
}

// src/components/features/UserForm.tsx — shared component (reusable across routes)
import type { CreateUserInput } from '@/application/dto/create-user-dto';
import type { UserRole } from '@/domain/types/user-role';

interface UserFormProps {
  onSubmit: (input: CreateUserInput) => void;
  isLoading: boolean;
  error: string | null;
}

export function UserForm({ onSubmit, isLoading, error }: UserFormProps): JSX.Element {
  // Local UI state only
  const [name, setName] = useState('');
  const [email, setEmail] = useState('');
  const [role, setRole] = useState<UserRole>('viewer');

  const handleSubmit = (e: React.FormEvent): void => {
    e.preventDefault();
    onSubmit({ name, email, role });
  };

  return (
    <form onSubmit={handleSubmit}>
      {error && <p className="text-red-500">{error}</p>}
      <input value={name} onChange={(e) => setName(e.target.value)} />
      <input value={email} onChange={(e) => setEmail(e.target.value)} />
      <select value={role} onChange={(e) => setRole(e.target.value as UserRole)}>
        <option value="viewer">Viewer</option>
        <option value="editor">Editor</option>
        <option value="admin">Admin</option>
      </select>
      <button type="submit" disabled={isLoading}>
        {isLoading ? 'Creating...' : 'Create User'}
      </button>
    </form>
  );
}

// src/app/users/new/_components/CreateUserContainer.tsx — colocated with route
'use client';

import { UserForm } from '@/components/features/UserForm';
import { useCreateUser } from '@/hooks/useCreateUser';

export function CreateUserContainer(): JSX.Element {
  const { createUser, isLoading, error } = useCreateUser();

  return <UserForm onSubmit={createUser} isLoading={isLoading} error={error} />;
}
```

## Port/Adapter Pattern Summary

```
Application defines:    UserRepository (interface/port)
Infrastructure provides: UserApiRepository (class/adapter)
UI consumes:             via hooks/components that call use cases accepting the port
```

This allows swapping implementations (e.g., `UserMockRepository` for tests) without changing any other layer.

## Common Anti-Patterns

### Business logic in components
```typescript
// BAD — domain logic leaked into presentation
function OrderSummary({ order }: OrderSummaryProps) {
  const tax = order.subtotal * 0.08;  // business rule in component!
  const total = order.subtotal + tax + order.shipping;
  // ...
}

// GOOD — domain logic stays in domain layer
// src/domain/rules/order-rules.ts
export function calculateOrderTotal(order: Order): Money {
  const tax = order.subtotal * TAX_RATE;
  return order.subtotal + tax + order.shipping;
}
```

### Direct API calls in components
```typescript
// BAD — infrastructure concern in presentation
function UserList() {
  useEffect(() => {
    fetch('/api/users').then(res => res.json()).then(setUsers);
  }, []);
}

// GOOD — fetch through infrastructure, accessed via hook/use-case
function UserList() {
  const { users } = useUsers(); // hook calls use case → infrastructure
}
```

### Domain importing React
```typescript
// BAD — domain depends on framework
import { useState } from 'react';  // NEVER in domain layer
export function useUserValidation() { ... }

// GOOD — domain is pure TypeScript
export function validateUser(input: UserInput): ValidationResult { ... }
```
