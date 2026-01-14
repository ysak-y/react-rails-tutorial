# Lesson 8: フロントエンド認証・認可

## このレッスンで学ぶこと

- TanStack Query によるサーバー状態管理
- Zustand による認証状態管理
- アクセストークン・リフレッシュトークンの管理
- 認可に基づくUIの出し分け
- Protected Routes の実装

## なぜこのアーキテクチャなのか

- **TanStack Query**: サーバー状態のキャッシュ、再フェッチ、楽観的更新
- **Zustand**: 軽量でシンプルなクライアント状態管理
- **分離**: サーバー状態とクライアント状態を明確に分離

## 前提条件

- Lesson 7 が完了していること

---

## Step 1: 認証ストアの実装

**src/stores/authStore.ts:**
```typescript
import { create } from 'zustand';
import { persist, createJSONStorage } from 'zustand/middleware';

interface User {
  id: number;
  email: string;
  name: string;
  role: 'viewer' | 'member' | 'admin' | 'owner';
}

interface AuthTokens {
  accessToken: string;
  refreshToken: string;
  expiresAt: number;
}

interface AuthState {
  user: User | null;
  tokens: AuthTokens | null;
  isAuthenticated: boolean;
  isLoading: boolean;

  // Actions
  setAuth: (user: User, tokens: AuthTokens) => void;
  setTokens: (tokens: AuthTokens) => void;
  setLoading: (loading: boolean) => void;
  logout: () => void;

  // Computed
  isTokenExpired: () => boolean;
  hasRole: (role: string) => boolean;
  canPerform: (action: string, resource?: string) => boolean;
}

export const useAuthStore = create<AuthState>()(
  persist(
    (set, get) => ({
      user: null,
      tokens: null,
      isAuthenticated: false,
      isLoading: true,

      setAuth: (user, tokens) => set({
        user,
        tokens,
        isAuthenticated: true,
        isLoading: false,
      }),

      setTokens: (tokens) => set({ tokens }),

      setLoading: (isLoading) => set({ isLoading }),

      logout: () => set({
        user: null,
        tokens: null,
        isAuthenticated: false,
        isLoading: false,
      }),

      isTokenExpired: () => {
        const { tokens } = get();
        if (!tokens) return true;
        // 5分のバッファを持たせる
        return Date.now() >= tokens.expiresAt - 5 * 60 * 1000;
      },

      hasRole: (role) => {
        const { user } = get();
        if (!user) return false;

        const roleHierarchy = ['viewer', 'member', 'admin', 'owner'];
        const userRoleIndex = roleHierarchy.indexOf(user.role);
        const requiredRoleIndex = roleHierarchy.indexOf(role);

        return userRoleIndex >= requiredRoleIndex;
      },

      canPerform: (action, resource) => {
        const { user, hasRole } = get();
        if (!user) return false;

        // 権限マトリックスに基づく判定
        const permissions: Record<string, string> = {
          'create:project': 'member',
          'update:project': 'member',
          'delete:project': 'member',
          'invite:member': 'admin',
          'manage:organization': 'owner',
        };

        const key = resource ? `${action}:${resource}` : action;
        const requiredRole = permissions[key];

        return requiredRole ? hasRole(requiredRole) : false;
      },
    }),
    {
      name: 'auth-storage',
      storage: createJSONStorage(() => localStorage),
      partialize: (state) => ({
        user: state.user,
        tokens: state.tokens,
        isAuthenticated: state.isAuthenticated,
      }),
    }
  )
);
```

---

## Step 2: API クライアントの設定

**src/lib/api/client.ts:**
```typescript
import ky, { type Options, type KyInstance } from 'ky';
import { useAuthStore } from '@/stores/authStore';

const API_BASE_URL = import.meta.env.VITE_API_URL || 'http://localhost:3000';

// リフレッシュ中のプロミスを保持
let refreshPromise: Promise<boolean> | null = null;

async function refreshAccessToken(): Promise<boolean> {
  const { tokens, setTokens, logout } = useAuthStore.getState();

  if (!tokens?.refreshToken) {
    logout();
    return false;
  }

  try {
    const response = await ky.post(`${API_BASE_URL}/api/v1/auth/refresh`, {
      json: { refresh_token: tokens.refreshToken },
    }).json<{
      access_token: string;
      refresh_token: string;
      expires_in: number;
    }>();

    setTokens({
      accessToken: response.access_token,
      refreshToken: response.refresh_token,
      expiresAt: Date.now() + response.expires_in * 1000,
    });

    return true;
  } catch {
    logout();
    return false;
  }
}

async function getValidAccessToken(): Promise<string | null> {
  const { tokens, isTokenExpired } = useAuthStore.getState();

  if (!tokens) return null;

  if (isTokenExpired()) {
    // 並行リクエストでリフレッシュが重複しないように
    if (!refreshPromise) {
      refreshPromise = refreshAccessToken().finally(() => {
        refreshPromise = null;
      });
    }

    const success = await refreshPromise;
    if (!success) return null;

    // 更新後のトークンを取得
    return useAuthStore.getState().tokens?.accessToken ?? null;
  }

  return tokens.accessToken;
}

// 認証付きAPIクライアント
export const apiClient: KyInstance = ky.create({
  prefixUrl: API_BASE_URL,
  timeout: 30000,
  hooks: {
    beforeRequest: [
      async (request) => {
        const token = await getValidAccessToken();
        if (token) {
          request.headers.set('Authorization', `Bearer ${token}`);
        }
      },
    ],
    afterResponse: [
      async (request, options, response) => {
        if (response.status === 401) {
          const { logout } = useAuthStore.getState();
          logout();
          window.location.href = '/login';
        }
        return response;
      },
    ],
  },
});

// 認証なしAPIクライアント（ログイン・登録用）
export const publicApiClient: KyInstance = ky.create({
  prefixUrl: API_BASE_URL,
  timeout: 30000,
});

// 型付きAPIレスポンス
export interface ApiResponse<T> {
  data: T;
  meta?: {
    currentPage: number;
    totalPages: number;
    totalCount: number;
    perPage: number;
  };
}

export interface ApiError {
  error: {
    code: string;
    message: string;
    details?: Record<string, string[]>;
  };
}

export function isApiError(error: unknown): error is { response: Response } {
  return typeof error === 'object' && error !== null && 'response' in error;
}
```

---

## Step 3: 認証フック

**src/hooks/useAuth.ts:**
```typescript
import { useMutation, useQuery, useQueryClient } from '@tanstack/react-query';
import { useNavigate } from 'react-router-dom';
import { publicApiClient, apiClient, type ApiError, isApiError } from '@/lib/api/client';
import { useAuthStore } from '@/stores/authStore';

interface LoginCredentials {
  email: string;
  password: string;
}

interface SignupData {
  name: string;
  email: string;
  password: string;
  passwordConfirmation: string;
}

interface AuthResponse {
  user: {
    id: number;
    email: string;
    name: string;
    role: string;
  };
  access_token: string;
  refresh_token: string;
  expires_in: number;
}

export function useAuth() {
  const navigate = useNavigate();
  const queryClient = useQueryClient();
  const { user, isAuthenticated, setAuth, logout: clearAuth, hasRole, canPerform } = useAuthStore();

  // 現在のユーザー情報を取得
  const { data: currentUser, isLoading } = useQuery({
    queryKey: ['auth', 'me'],
    queryFn: async () => {
      const response = await apiClient.get('api/v1/auth/me').json<{ user: AuthResponse['user'] }>();
      return response.user;
    },
    enabled: isAuthenticated,
    staleTime: 5 * 60 * 1000, // 5分
    retry: false,
  });

  // ログイン
  const loginMutation = useMutation({
    mutationFn: async (credentials: LoginCredentials) => {
      const response = await publicApiClient.post('api/v1/auth/login', {
        json: credentials,
      }).json<AuthResponse>();
      return response;
    },
    onSuccess: (data) => {
      setAuth(
        {
          id: data.user.id,
          email: data.user.email,
          name: data.user.name,
          role: data.user.role as 'viewer' | 'member' | 'admin' | 'owner',
        },
        {
          accessToken: data.access_token,
          refreshToken: data.refresh_token,
          expiresAt: Date.now() + data.expires_in * 1000,
        }
      );
      queryClient.invalidateQueries({ queryKey: ['auth'] });
      navigate('/dashboard');
    },
  });

  // サインアップ
  const signupMutation = useMutation({
    mutationFn: async (data: SignupData) => {
      const response = await publicApiClient.post('api/v1/auth/signup', {
        json: {
          user: {
            name: data.name,
            email: data.email,
            password: data.password,
            password_confirmation: data.passwordConfirmation,
          },
        },
      }).json<AuthResponse>();
      return response;
    },
    onSuccess: (data) => {
      setAuth(
        {
          id: data.user.id,
          email: data.user.email,
          name: data.user.name,
          role: data.user.role as 'viewer' | 'member' | 'admin' | 'owner',
        },
        {
          accessToken: data.access_token,
          refreshToken: data.refresh_token,
          expiresAt: Date.now() + data.expires_in * 1000,
        }
      );
      navigate('/dashboard');
    },
  });

  // ログアウト
  const logoutMutation = useMutation({
    mutationFn: async () => {
      await apiClient.delete('api/v1/auth/logout');
    },
    onSettled: () => {
      clearAuth();
      queryClient.clear();
      navigate('/login');
    },
  });

  const login = (credentials: LoginCredentials) => loginMutation.mutate(credentials);
  const signup = (data: SignupData) => signupMutation.mutate(data);
  const logout = () => logoutMutation.mutate();

  return {
    user: currentUser ?? user,
    isAuthenticated,
    isLoading: isLoading || loginMutation.isPending || signupMutation.isPending,
    login,
    signup,
    logout,
    loginError: loginMutation.error,
    signupError: signupMutation.error,
    hasRole,
    canPerform,
  };
}

// エラーメッセージ抽出ヘルパー
export async function extractErrorMessage(error: unknown): Promise<string> {
  if (isApiError(error)) {
    try {
      const errorBody = await error.response.json() as ApiError;
      return errorBody.error.message;
    } catch {
      return 'エラーが発生しました';
    }
  }
  return 'ネットワークエラーが発生しました';
}
```

---

## Step 4: Protected Route コンポーネント

**src/components/auth/ProtectedRoute.tsx:**
```typescript
import { Navigate, useLocation } from 'react-router-dom';
import { useAuthStore } from '@/stores/authStore';
import { LoadingSpinner } from '@/components/ui/LoadingSpinner';

interface ProtectedRouteProps {
  children: React.ReactNode;
  requiredRole?: 'viewer' | 'member' | 'admin' | 'owner';
  requiredPermission?: string;
}

export function ProtectedRoute({
  children,
  requiredRole,
  requiredPermission,
}: ProtectedRouteProps) {
  const location = useLocation();
  const { isAuthenticated, isLoading, hasRole, canPerform } = useAuthStore();

  if (isLoading) {
    return (
      <div className="flex items-center justify-center min-h-screen">
        <LoadingSpinner size="lg" />
      </div>
    );
  }

  if (!isAuthenticated) {
    return <Navigate to="/login" state={{ from: location }} replace />;
  }

  // ロールチェック
  if (requiredRole && !hasRole(requiredRole)) {
    return <Navigate to="/unauthorized" replace />;
  }

  // 権限チェック
  if (requiredPermission && !canPerform(requiredPermission)) {
    return <Navigate to="/unauthorized" replace />;
  }

  return <>{children}</>;
}
```

**src/components/auth/PublicRoute.tsx:**
```typescript
import { Navigate, useLocation } from 'react-router-dom';
import { useAuthStore } from '@/stores/authStore';

interface PublicRouteProps {
  children: React.ReactNode;
}

export function PublicRoute({ children }: PublicRouteProps) {
  const location = useLocation();
  const { isAuthenticated, isLoading } = useAuthStore();

  if (isLoading) {
    return null;
  }

  if (isAuthenticated) {
    const from = (location.state as { from?: Location })?.from?.pathname || '/dashboard';
    return <Navigate to={from} replace />;
  }

  return <>{children}</>;
}
```

---

## Step 5: 認可コンポーネント

**src/components/auth/Can.tsx:**
```typescript
import { useAuthStore } from '@/stores/authStore';

interface CanProps {
  perform: string;
  on?: string;
  children: React.ReactNode;
  fallback?: React.ReactNode;
}

export function Can({ perform, on, children, fallback = null }: CanProps) {
  const { canPerform } = useAuthStore();

  if (canPerform(perform, on)) {
    return <>{children}</>;
  }

  return <>{fallback}</>;
}

interface HasRoleProps {
  role: 'viewer' | 'member' | 'admin' | 'owner';
  children: React.ReactNode;
  fallback?: React.ReactNode;
}

export function HasRole({ role, children, fallback = null }: HasRoleProps) {
  const { hasRole } = useAuthStore();

  if (hasRole(role)) {
    return <>{children}</>;
  }

  return <>{fallback}</>;
}

interface IsOwnerProps {
  ownerId: number;
  children: React.ReactNode;
  fallback?: React.ReactNode;
}

export function IsOwner({ ownerId, children, fallback = null }: IsOwnerProps) {
  const { user } = useAuthStore();

  if (user?.id === ownerId) {
    return <>{children}</>;
  }

  return <>{fallback}</>;
}
```

---

## Step 6: ログインページ

**src/pages/auth/LoginPage.tsx:**
```typescript
import { useState } from 'react';
import { Link } from 'react-router-dom';
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';
import { useAuth, extractErrorMessage } from '@/hooks/useAuth';
import { Button } from '@/components/ui/Button';
import { Input } from '@/components/ui/Input';
import { Alert } from '@/components/ui/Alert';

const loginSchema = z.object({
  email: z.string().email('有効なメールアドレスを入力してください'),
  password: z.string().min(1, 'パスワードを入力してください'),
});

type LoginFormData = z.infer<typeof loginSchema>;

export function LoginPage() {
  const { login, isLoading, loginError } = useAuth();
  const [errorMessage, setErrorMessage] = useState<string | null>(null);

  const {
    register,
    handleSubmit,
    formState: { errors },
  } = useForm<LoginFormData>({
    resolver: zodResolver(loginSchema),
  });

  const onSubmit = async (data: LoginFormData) => {
    setErrorMessage(null);
    try {
      login(data);
    } catch (error) {
      const message = await extractErrorMessage(error);
      setErrorMessage(message);
    }
  };

  return (
    <div className="min-h-screen flex items-center justify-center bg-gray-50 py-12 px-4 sm:px-6 lg:px-8">
      <div className="max-w-md w-full space-y-8">
        <div>
          <h2 className="mt-6 text-center text-3xl font-extrabold text-gray-900">
            アカウントにログイン
          </h2>
          <p className="mt-2 text-center text-sm text-gray-600">
            または{' '}
            <Link
              to="/signup"
              className="font-medium text-primary-600 hover:text-primary-500"
            >
              新規アカウントを作成
            </Link>
          </p>
        </div>

        {(errorMessage || loginError) && (
          <Alert variant="error">
            {errorMessage || 'ログインに失敗しました'}
          </Alert>
        )}

        <form className="mt-8 space-y-6" onSubmit={handleSubmit(onSubmit)}>
          <div className="space-y-4">
            <Input
              label="メールアドレス"
              type="email"
              autoComplete="email"
              {...register('email')}
              error={errors.email?.message}
            />

            <Input
              label="パスワード"
              type="password"
              autoComplete="current-password"
              {...register('password')}
              error={errors.password?.message}
            />
          </div>

          <div className="flex items-center justify-between">
            <div className="flex items-center">
              <input
                id="remember-me"
                name="remember-me"
                type="checkbox"
                className="h-4 w-4 text-primary-600 focus:ring-primary-500 border-gray-300 rounded"
              />
              <label
                htmlFor="remember-me"
                className="ml-2 block text-sm text-gray-900"
              >
                ログイン状態を維持
              </label>
            </div>

            <div className="text-sm">
              <Link
                to="/forgot-password"
                className="font-medium text-primary-600 hover:text-primary-500"
              >
                パスワードをお忘れですか？
              </Link>
            </div>
          </div>

          <Button
            type="submit"
            className="w-full"
            isLoading={isLoading}
          >
            ログイン
          </Button>
        </form>
      </div>
    </div>
  );
}
```

---

## Step 7: ルーティング設定

**src/routes/index.tsx:**
```typescript
import { createBrowserRouter, RouterProvider } from 'react-router-dom';
import { ProtectedRoute } from '@/components/auth/ProtectedRoute';
import { PublicRoute } from '@/components/auth/PublicRoute';
import { RootLayout } from '@/layouts/RootLayout';
import { DashboardLayout } from '@/layouts/DashboardLayout';
import { LoginPage } from '@/pages/auth/LoginPage';
import { SignupPage } from '@/pages/auth/SignupPage';
import { DashboardPage } from '@/pages/DashboardPage';
import { ProjectsPage } from '@/pages/projects/ProjectsPage';
import { ProjectDetailPage } from '@/pages/projects/ProjectDetailPage';
import { SettingsPage } from '@/pages/settings/SettingsPage';
import { AdminPage } from '@/pages/admin/AdminPage';
import { UnauthorizedPage } from '@/pages/errors/UnauthorizedPage';
import { NotFoundPage } from '@/pages/errors/NotFoundPage';

const router = createBrowserRouter([
  {
    path: '/',
    element: <RootLayout />,
    children: [
      // 公開ルート
      {
        path: 'login',
        element: (
          <PublicRoute>
            <LoginPage />
          </PublicRoute>
        ),
      },
      {
        path: 'signup',
        element: (
          <PublicRoute>
            <SignupPage />
          </PublicRoute>
        ),
      },

      // 認証必須ルート
      {
        element: (
          <ProtectedRoute>
            <DashboardLayout />
          </ProtectedRoute>
        ),
        children: [
          {
            path: 'dashboard',
            element: <DashboardPage />,
          },
          {
            path: 'projects',
            element: <ProjectsPage />,
          },
          {
            path: 'projects/:projectId',
            element: <ProjectDetailPage />,
          },
          {
            path: 'settings',
            element: <SettingsPage />,
          },
        ],
      },

      // 管理者専用ルート
      {
        path: 'admin',
        element: (
          <ProtectedRoute requiredRole="admin">
            <DashboardLayout />
          </ProtectedRoute>
        ),
        children: [
          {
            index: true,
            element: <AdminPage />,
          },
        ],
      },

      // エラーページ
      {
        path: 'unauthorized',
        element: <UnauthorizedPage />,
      },
      {
        path: '*',
        element: <NotFoundPage />,
      },
    ],
  },
]);

export function AppRouter() {
  return <RouterProvider router={router} />;
}
```

---

## Step 8: 認証状態の初期化

**src/App.tsx:**
```typescript
import { useEffect } from 'react';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { ReactQueryDevtools } from '@tanstack/react-query-devtools';
import { AppRouter } from '@/routes';
import { useAuthStore } from '@/stores/authStore';
import { Toaster } from '@/components/ui/Toaster';

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 1000 * 60 * 5, // 5分
      retry: 1,
      refetchOnWindowFocus: false,
    },
  },
});

function AuthInitializer({ children }: { children: React.ReactNode }) {
  const { setLoading, isAuthenticated, tokens } = useAuthStore();

  useEffect(() => {
    // 初期ロード完了
    setLoading(false);

    // トークン有効期限のチェック
    if (isAuthenticated && tokens) {
      const checkInterval = setInterval(() => {
        const { isTokenExpired } = useAuthStore.getState();
        if (isTokenExpired()) {
          // トークンリフレッシュはAPIクライアントで自動的に行われる
          console.debug('Token refresh will be triggered on next request');
        }
      }, 60 * 1000); // 1分ごとにチェック

      return () => clearInterval(checkInterval);
    }
  }, [isAuthenticated, tokens, setLoading]);

  return <>{children}</>;
}

export function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <AuthInitializer>
        <AppRouter />
        <Toaster />
      </AuthInitializer>
      <ReactQueryDevtools initialIsOpen={false} />
    </QueryClientProvider>
  );
}
```

---

## Step 9: 認可に基づくUI表示

**src/pages/projects/ProjectDetailPage.tsx:**
```typescript
import { useParams } from 'react-router-dom';
import { useQuery } from '@tanstack/react-query';
import { Can, IsOwner, HasRole } from '@/components/auth/Can';
import { useProject } from '@/hooks/useProjects';
import { Button } from '@/components/ui/Button';
import { LoadingSpinner } from '@/components/ui/LoadingSpinner';

export function ProjectDetailPage() {
  const { projectId } = useParams<{ projectId: string }>();
  const { data: project, isLoading } = useProject(projectId!);

  if (isLoading) {
    return <LoadingSpinner />;
  }

  if (!project) {
    return <div>プロジェクトが見つかりません</div>;
  }

  return (
    <div className="container mx-auto py-8">
      <div className="flex justify-between items-center mb-8">
        <h1 className="text-3xl font-bold">{project.name}</h1>

        <div className="flex gap-2">
          {/* プロジェクトオーナーまたは管理者のみ編集可能 */}
          <IsOwner ownerId={project.ownerId}>
            <Button variant="secondary">編集</Button>
          </IsOwner>

          <HasRole role="admin">
            <Button variant="secondary">編集</Button>
          </HasRole>

          {/* 管理者以上のみ削除可能 */}
          <Can perform="delete" on="project">
            <Button variant="danger">削除</Button>
          </Can>
        </div>
      </div>

      <div className="bg-white rounded-lg shadow p-6">
        <p className="text-gray-600">{project.description}</p>

        <div className="mt-6">
          <h2 className="text-xl font-semibold mb-4">タスク</h2>

          {/* メンバー以上のみタスク作成可能 */}
          <Can perform="create" on="task">
            <Button className="mb-4">タスクを追加</Button>
          </Can>

          {/* タスク一覧 */}
          {project.tasks?.map((task) => (
            <div key={task.id} className="border-b py-4">
              <div className="flex justify-between">
                <span>{task.title}</span>

                {/* タスクの担当者または管理者のみ編集可能 */}
                <IsOwner
                  ownerId={task.assigneeId}
                  fallback={
                    <HasRole role="admin">
                      <Button size="sm" variant="ghost">編集</Button>
                    </HasRole>
                  }
                >
                  <Button size="sm" variant="ghost">編集</Button>
                </IsOwner>
              </div>
            </div>
          ))}
        </div>
      </div>

      {/* 組織オーナーのみ表示 */}
      <HasRole role="owner">
        <div className="mt-8 bg-yellow-50 border border-yellow-200 rounded-lg p-4">
          <h3 className="font-semibold text-yellow-800">オーナー専用設定</h3>
          <p className="text-yellow-700 text-sm mt-2">
            プロジェクトの高度な設定はこちらから行えます。
          </p>
        </div>
      </HasRole>
    </div>
  );
}
```

---

## Step 10: セッションタイムアウト対応

**src/hooks/useSessionTimeout.ts:**
```typescript
import { useEffect, useCallback, useRef } from 'react';
import { useAuthStore } from '@/stores/authStore';

const SESSION_TIMEOUT = 30 * 60 * 1000; // 30分
const WARNING_TIME = 5 * 60 * 1000; // 5分前に警告

interface UseSessionTimeoutOptions {
  onWarning?: () => void;
  onTimeout?: () => void;
}

export function useSessionTimeout(options: UseSessionTimeoutOptions = {}) {
  const { isAuthenticated, logout } = useAuthStore();
  const timeoutRef = useRef<NodeJS.Timeout>();
  const warningRef = useRef<NodeJS.Timeout>();

  const resetTimeout = useCallback(() => {
    if (timeoutRef.current) clearTimeout(timeoutRef.current);
    if (warningRef.current) clearTimeout(warningRef.current);

    if (isAuthenticated) {
      // 警告タイマー
      warningRef.current = setTimeout(() => {
        options.onWarning?.();
      }, SESSION_TIMEOUT - WARNING_TIME);

      // タイムアウトタイマー
      timeoutRef.current = setTimeout(() => {
        options.onTimeout?.();
        logout();
      }, SESSION_TIMEOUT);
    }
  }, [isAuthenticated, logout, options]);

  useEffect(() => {
    if (!isAuthenticated) return;

    const events = ['mousedown', 'keydown', 'scroll', 'touchstart'];

    const handleActivity = () => {
      resetTimeout();
    };

    events.forEach((event) => {
      window.addEventListener(event, handleActivity);
    });

    resetTimeout();

    return () => {
      events.forEach((event) => {
        window.removeEventListener(event, handleActivity);
      });
      if (timeoutRef.current) clearTimeout(timeoutRef.current);
      if (warningRef.current) clearTimeout(warningRef.current);
    };
  }, [isAuthenticated, resetTimeout]);

  return { resetTimeout };
}
```

---

## まとめ

このレッスンでは以下を実装しました：

- **Zustand 認証ストア**: トークンとユーザー情報の永続化
- **TanStack Query**: サーバー状態の効率的な管理
- **自動トークンリフレッシュ**: シームレスな認証維持
- **認可コンポーネント**: ロール・権限に基づくUI制御
- **セッション管理**: タイムアウトとアクティビティ追跡

---

## チャレンジ課題

1. **多要素認証（MFA）**: TOTP による2段階認証UIを実装してください

2. **ソーシャルログイン**: Google/GitHub OAuth のフローを追加してください

3. **セッション履歴**: 複数デバイスでのログイン状況を表示・管理する機能を実装してください

---

## 次のレッスン

[Lesson 9: プロジェクト・タスク機能実装](./lesson-09.md)
