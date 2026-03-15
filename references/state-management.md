# State Management — RTK Query, RTK, Zustand Patterns

## Decision Examples

| Scenario | Solution | Why |
|----------|----------|-----|
| User profile fetched from API, displayed in header and sidebar | RTK Query | Server-derived data — cache and sync via Redux store |
| Posts list with create/delete mutations | RTK Query | Server state with tag-based cache invalidation |
| Notification count shared between navbar and toast system | RTK slice | Siblings in different tree branches |
| Shopping cart accessible from product page, cart drawer, and checkout | RTK slice | Multiple unrelated components across the app |
| Multi-step form wizard: parent tracks step, children render forms | Zustand | Parent-child branch — localized shared state |
| Collapsible sidebar with nested menu items sharing expand state | Zustand | Single component branch shares UI state |
| Modal open/close toggle | `useState` | Local to one component |
| Input field value | `useState` | Local to one component |

**When to use TanStack Query instead of RTK Query**: Only when the project has zero Redux dependency and no foreseeable need for cross-branch client state. If Redux is already in the project (or will be), prefer RTK Query — it ships free with `@reduxjs/toolkit`, shares the store and devtools, and avoids an extra dependency.

## RTK Slice Template (Fully Typed)

```typescript
// src/store/slices/notifications-slice.ts
import { createSlice, createAsyncThunk, type PayloadAction } from '@reduxjs/toolkit';
import type { RootState } from '@/store/store';

// --- Types ---
interface Notification {
  id: string;
  message: string;
  type: 'info' | 'warning' | 'error';
  read: boolean;
  createdAt: string;
}

interface NotificationsState {
  items: Notification[];
  unreadCount: number;
  status: 'idle' | 'loading' | 'succeeded' | 'failed';
  error: string | null;
}

// --- Initial State ---
const initialState: NotificationsState = {
  items: [],
  unreadCount: 0,
  status: 'idle',
  error: null,
};

// --- Async Thunks ---
export const fetchNotifications = createAsyncThunk<
  Notification[],         // return type
  void,                   // argument type
  { rejectValue: string } // thunk API config
>(
  'notifications/fetch',
  async (_, { rejectWithValue }) => {
    try {
      const repo = new NotificationApiRepository();
      return await repo.getAll();
    } catch (err) {
      return rejectWithValue(err instanceof Error ? err.message : 'Failed to fetch');
    }
  }
);

// --- Slice ---
const notificationsSlice = createSlice({
  name: 'notifications',
  initialState,
  reducers: {
    markAsRead(state, action: PayloadAction<string>) {
      const notification = state.items.find(n => n.id === action.payload);
      if (notification && !notification.read) {
        notification.read = true;
        state.unreadCount -= 1;
      }
    },
    markAllAsRead(state) {
      state.items.forEach(n => { n.read = true; });
      state.unreadCount = 0;
    },
    addNotification(state, action: PayloadAction<Omit<Notification, 'id' | 'read' | 'createdAt'>>) {
      const notification: Notification = {
        ...action.payload,
        id: crypto.randomUUID(),
        read: false,
        createdAt: new Date().toISOString(),
      };
      state.items.unshift(notification);
      state.unreadCount += 1;
    },
  },
  extraReducers: (builder) => {
    builder
      .addCase(fetchNotifications.pending, (state) => {
        state.status = 'loading';
      })
      .addCase(fetchNotifications.fulfilled, (state, action) => {
        state.status = 'succeeded';
        state.items = action.payload;
        state.unreadCount = action.payload.filter(n => !n.read).length;
      })
      .addCase(fetchNotifications.rejected, (state, action) => {
        state.status = 'failed';
        state.error = action.payload ?? 'Unknown error';
      });
  },
});

export const { markAsRead, markAllAsRead, addNotification } = notificationsSlice.actions;
export default notificationsSlice.reducer;

// --- Selectors (co-located) ---
export const selectNotifications = (state: RootState): Notification[] => state.notifications.items;
export const selectUnreadCount = (state: RootState): number => state.notifications.unreadCount;
export const selectNotificationStatus = (state: RootState): NotificationsState['status'] => state.notifications.status;
```

### Typed Store Hooks

```typescript
// src/store/hooks.ts
import { useDispatch, useSelector, type TypedUseSelectorHook } from 'react-redux';
import type { RootState, AppDispatch } from '@/store/store';

export const useAppDispatch: () => AppDispatch = useDispatch;
export const useAppSelector: TypedUseSelectorHook<RootState> = useSelector;
```

### Store Configuration

```typescript
// src/store/store.ts
import { configureStore } from '@reduxjs/toolkit';
import notificationsReducer from '@/store/slices/notifications-slice';

export const store = configureStore({
  reducer: {
    notifications: notificationsReducer,
  },
});

export type RootState = ReturnType<typeof store.getState>;
export type AppDispatch = typeof store.dispatch;
```

## Zustand Store Template (Fully Typed)

```typescript
// src/store/zustand/wizard-store.ts
import { create } from 'zustand';
import { devtools } from 'zustand/middleware';

// --- Types ---
interface WizardStep {
  id: string;
  label: string;
  isComplete: boolean;
}

interface WizardFormData {
  personalInfo: {
    name: string;
    email: string;
  };
  preferences: {
    theme: 'light' | 'dark';
    notifications: boolean;
  };
  review: Record<string, never>; // empty step data
}

interface WizardState {
  // State
  currentStepIndex: number;
  steps: WizardStep[];
  formData: WizardFormData;

  // Actions
  goToStep: (index: number) => void;
  nextStep: () => void;
  prevStep: () => void;
  updateFormData: <K extends keyof WizardFormData>(
    step: K,
    data: Partial<WizardFormData[K]>
  ) => void;
  markStepComplete: (stepId: string) => void;
  reset: () => void;
}

// --- Initial State (extracted for reset) ---
const initialSteps: WizardStep[] = [
  { id: 'personal', label: 'Personal Info', isComplete: false },
  { id: 'preferences', label: 'Preferences', isComplete: false },
  { id: 'review', label: 'Review', isComplete: false },
];

const initialFormData: WizardFormData = {
  personalInfo: { name: '', email: '' },
  preferences: { theme: 'light', notifications: true },
  review: {},
};

// --- Store ---
export const useWizardStore = create<WizardState>()(
  devtools(
    (set, get) => ({
      currentStepIndex: 0,
      steps: initialSteps,
      formData: initialFormData,

      goToStep: (index) => set({ currentStepIndex: index }),

      nextStep: () => {
        const { currentStepIndex, steps } = get();
        if (currentStepIndex < steps.length - 1) {
          set({ currentStepIndex: currentStepIndex + 1 });
        }
      },

      prevStep: () => {
        const { currentStepIndex } = get();
        if (currentStepIndex > 0) {
          set({ currentStepIndex: currentStepIndex - 1 });
        }
      },

      updateFormData: (step, data) =>
        set((state) => ({
          formData: {
            ...state.formData,
            [step]: { ...state.formData[step], ...data },
          },
        })),

      markStepComplete: (stepId) =>
        set((state) => ({
          steps: state.steps.map((s) =>
            s.id === stepId ? { ...s, isComplete: true } : s
          ),
        })),

      reset: () =>
        set({
          currentStepIndex: 0,
          steps: initialSteps,
          formData: initialFormData,
        }),
    }),
    { name: 'wizard-store' }
  )
);

// --- Selectors (derived values) ---
export const selectCurrentStep = (state: WizardState): WizardStep =>
  state.steps[state.currentStepIndex];

export const selectProgress = (state: WizardState): number =>
  state.steps.filter((s) => s.isComplete).length / state.steps.length;

export const selectCanProceed = (state: WizardState): boolean =>
  state.steps[state.currentStepIndex].isComplete;
```

### Zustand Usage in Components

```typescript
// Parent component — uses the store
'use client';

import { useWizardStore, selectCurrentStep, selectProgress } from '@/store/zustand/wizard-store';

export function WizardContainer(): JSX.Element {
  const currentStep = useWizardStore(selectCurrentStep);
  const progress = useWizardStore(selectProgress);
  const { nextStep, prevStep } = useWizardStore();

  return (
    <div>
      <ProgressBar value={progress} />
      <WizardStepRenderer stepId={currentStep.id} />
      <button onClick={prevStep}>Back</button>
      <button onClick={nextStep}>Next</button>
    </div>
  );
}

// Child component — same branch, same store
function PersonalInfoStep(): JSX.Element {
  const formData = useWizardStore((s) => s.formData.personalInfo);
  const updateFormData = useWizardStore((s) => s.updateFormData);

  return (
    <div>
      <input
        value={formData.name}
        onChange={(e) => updateFormData('personalInfo', { name: e.target.value })}
      />
      <input
        value={formData.email}
        onChange={(e) => updateFormData('personalInfo', { email: e.target.value })}
      />
    </div>
  );
}
```

## RTK Query API Slice Template

```typescript
// src/infrastructure/api/user-api.ts
import { createApi, fetchBaseQuery } from '@reduxjs/toolkit/query/react';
import type { User } from '@/domain/entities/user';
import type { UserId } from '@/domain/types/branded';

export const userApi = createApi({
  reducerPath: 'userApi',
  baseQuery: fetchBaseQuery({ baseUrl: 'https://jsonplaceholder.typicode.com' }),
  tagTypes: ['User'],
  endpoints: (builder) => ({
    getUsers: builder.query<User[], void>({
      query: () => '/users',
      providesTags: (result) =>
        result
          ? [...result.map(({ id }) => ({ type: 'User' as const, id })), { type: 'User', id: 'LIST' }]
          : [{ type: 'User', id: 'LIST' }],
    }),
    getUserById: builder.query<User, UserId>({
      query: (id) => `/users/${id}`,
      providesTags: (_result, _error, id) => [{ type: 'User', id }],
    }),
  }),
});

export const { useGetUsersQuery, useGetUserByIdQuery } = userApi;
```

### Adding the API Slice to the Store

```typescript
// src/store/store.ts
import { configureStore } from '@reduxjs/toolkit';
import { userApi } from '@/infrastructure/api/user-api';
import notificationsReducer from '@/store/slices/notifications-slice';

export const store = configureStore({
  reducer: {
    notifications: notificationsReducer,
    [userApi.reducerPath]: userApi.reducer,
  },
  middleware: (getDefaultMiddleware) =>
    getDefaultMiddleware().concat(userApi.middleware),
});

export type RootState = ReturnType<typeof store.getState>;
export type AppDispatch = typeof store.dispatch;
```

### RTK Query with Mutations

```typescript
// src/infrastructure/api/post-api.ts
import { createApi, fetchBaseQuery } from '@reduxjs/toolkit/query/react';
import type { Post } from '@/domain/entities/post';
import type { PostId } from '@/domain/types/branded';
import type { CreatePostInput } from '@/application/dto/post-dto';

export const postApi = createApi({
  reducerPath: 'postApi',
  baseQuery: fetchBaseQuery({ baseUrl: 'https://jsonplaceholder.typicode.com' }),
  tagTypes: ['Post'],
  endpoints: (builder) => ({
    getPosts: builder.query<Post[], void>({
      query: () => '/posts',
      providesTags: (result) =>
        result
          ? [...result.map(({ id }) => ({ type: 'Post' as const, id })), { type: 'Post', id: 'LIST' }]
          : [{ type: 'Post', id: 'LIST' }],
    }),
    createPost: builder.mutation<Post, CreatePostInput>({
      query: (body) => ({ url: '/posts', method: 'POST', body }),
      invalidatesTags: [{ type: 'Post', id: 'LIST' }],
    }),
    deletePost: builder.mutation<void, PostId>({
      query: (id) => ({ url: `/posts/${id}`, method: 'DELETE' }),
      invalidatesTags: (_result, _error, id) => [{ type: 'Post', id }, { type: 'Post', id: 'LIST' }],
    }),
  }),
});

export const { useGetPostsQuery, useCreatePostMutation, useDeletePostMutation } = postApi;
```

### Usage in Components

```typescript
'use client';

import { useGetPostsQuery, useDeletePostMutation } from '@/infrastructure/api/post-api';

function PostList(): JSX.Element {
  const { data: posts, isLoading, error } = useGetPostsQuery();
  const [deletePost] = useDeletePostMutation();

  if (isLoading) return <p>Loading...</p>;
  if (error) return <p>Error loading posts.</p>;

  return (
    <ul>
      {posts?.map((post) => (
        <li key={post.id}>
          {post.title}
          <button onClick={() => deletePost(post.id)}>Delete</button>
        </li>
      ))}
    </ul>
  );
}
```

## TanStack Query (Fallback — No Redux Projects Only)

Use TanStack Query only when the project has no Redux store and no foreseeable need for one.

```typescript
// src/hooks/useUser.ts
import { useQuery } from '@tanstack/react-query';
import type { UserId, User } from '@/domain/entities/user';

export function useUser(id: UserId) {
  return useQuery<User | null>({
    queryKey: ['users', id],
    queryFn: () => userRepo.findById(id),
  });
}
```

## `useOptimistic` Pattern (React 19)

Use `useOptimistic` when mutation feedback must be instant — the UI updates immediately while the server processes the request.

```typescript
'use client';

import { useOptimistic } from 'react';
import { toggleLike } from '@/app/posts/actions';

interface Post {
  id: string;
  title: string;
  liked: boolean;
  likeCount: number;
}

interface PostListProps {
  posts: Post[];
}

export function PostList({ posts }: PostListProps): JSX.Element {
  const [optimisticPosts, updateOptimistic] = useOptimistic(
    posts,
    (current, toggledId: string) =>
      current.map((post) =>
        post.id === toggledId
          ? { ...post, liked: !post.liked, likeCount: post.likeCount + (post.liked ? -1 : 1) }
          : post
      )
  );

  async function handleLike(postId: string): Promise<void> {
    updateOptimistic(postId); // instant UI update
    await toggleLike(postId); // server action — on failure, React reverts
  }

  return (
    <ul>
      {optimisticPosts.map((post) => (
        <li key={post.id}>
          {post.title} — {post.likeCount} likes
          <button onClick={() => handleLike(post.id)}>
            {post.liked ? 'Unlike' : 'Like'}
          </button>
        </li>
      ))}
    </ul>
  );
}
```

**When to use**: Pair with Server Actions or React Query mutations when the user expects instant feedback (likes, bookmarks, reordering, toggling). If the mutation fails, React automatically reverts to the real state.

## Anti-Patterns

### Putting server data in plain RTK slices
```typescript
// BAD — server state in a plain slice has no caching, no auto-refetch
const userSlice = createSlice({
  name: 'users',
  initialState: { users: [], loading: false },
  reducers: {},
  extraReducers: (builder) => {
    builder.addCase(fetchUsers.fulfilled, (state, action) => {
      state.users = action.payload; // stale immediately, no auto-refetch
    });
  },
});

// GOOD — use RTK Query for server state
const { data: users } = useGetUsersQuery();
```

### Prop drilling past 2 levels
```typescript
// BAD — drilling props through intermediate components
<GrandParent user={user}>
  <Parent user={user}>
    <Child user={user} />
  </Parent>
</GrandParent>

// GOOD — use Zustand for branch state, or RTK for cross-branch
const useUserBranchStore = create<{ user: User | null }>(...);
```

### Monolithic stores
```typescript
// BAD — one massive store for everything
const useAppStore = create<{
  user: User;
  cart: Cart;
  notifications: Notification[];
  theme: Theme;
  // 20 more fields...
}>(...);

// GOOD — one store per feature/concern
const useCartStore = create<CartState>(...);
const useThemeStore = create<ThemeState>(...);
```
