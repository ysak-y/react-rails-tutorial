# Lesson 12: フロントエンドテスト

## このレッスンで学ぶこと

- Vitest によるユニットテスト
- React Testing Library によるコンポーネントテスト
- MSW によるAPIモック
- Playwright によるE2Eテスト
- テスト戦略とピラミッド

## テスト戦略

テストピラミッドに従った効率的なテスト構成：

```
     /\     E2E テスト（少量・高コスト）
    /  \    統合テスト（中量）
   /----\   ユニットテスト（大量・低コスト）
```

## 前提条件

- Lesson 11 が完了していること

---

## Step 1: テスト環境のセットアップ

```bash
npm install -D vitest @vitest/ui @vitest/coverage-v8
npm install -D @testing-library/react @testing-library/user-event @testing-library/jest-dom
npm install -D msw
npm install -D @playwright/test
npx playwright install
```

**vite.config.ts:**
```typescript
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import tsconfigPaths from 'vite-tsconfig-paths';

export default defineConfig({
  plugins: [react(), tsconfigPaths()],
  test: {
    globals: true,
    environment: 'jsdom',
    setupFiles: ['./src/test/setup.ts'],
    include: ['src/**/*.{test,spec}.{ts,tsx}'],
    coverage: {
      provider: 'v8',
      reporter: ['text', 'json', 'html'],
      exclude: [
        'node_modules/',
        'src/test/',
        '**/*.d.ts',
        '**/*.config.*',
      ],
    },
  },
});
```

---

## Step 2: テストセットアップ

**src/test/setup.ts:**
```typescript
import '@testing-library/jest-dom';
import { cleanup } from '@testing-library/react';
import { afterEach, beforeAll, afterAll, vi } from 'vitest';
import { server } from './mocks/server';

// MSW サーバー設定
beforeAll(() => server.listen({ onUnhandledRequest: 'error' }));
afterAll(() => server.close());
afterEach(() => {
  server.resetHandlers();
  cleanup();
});

// グローバルモック
Object.defineProperty(window, 'matchMedia', {
  writable: true,
  value: vi.fn().mockImplementation((query) => ({
    matches: false,
    media: query,
    onchange: null,
    addListener: vi.fn(),
    removeListener: vi.fn(),
    addEventListener: vi.fn(),
    removeEventListener: vi.fn(),
    dispatchEvent: vi.fn(),
  })),
});

// localStorage モック
const localStorageMock = {
  getItem: vi.fn(),
  setItem: vi.fn(),
  removeItem: vi.fn(),
  clear: vi.fn(),
};
vi.stubGlobal('localStorage', localStorageMock);

// ResizeObserver モック
vi.stubGlobal('ResizeObserver', vi.fn().mockImplementation(() => ({
  observe: vi.fn(),
  unobserve: vi.fn(),
  disconnect: vi.fn(),
})));
```

---

## Step 3: MSW ハンドラー

**src/test/mocks/handlers.ts:**
```typescript
import { http, HttpResponse } from 'msw';

const API_URL = 'http://localhost:3000';

export const handlers = [
  // 認証
  http.post(`${API_URL}/api/v1/auth/login`, async ({ request }) => {
    const body = await request.json() as { email: string; password: string };

    if (body.email === 'test@example.com' && body.password === 'password') {
      return HttpResponse.json({
        user: {
          id: 1,
          email: 'test@example.com',
          name: 'Test User',
          role: 'member',
        },
        access_token: 'mock-access-token',
        refresh_token: 'mock-refresh-token',
        expires_in: 900,
      });
    }

    return HttpResponse.json(
      {
        error: {
          code: 'invalid_credentials',
          message: 'メールアドレスまたはパスワードが正しくありません',
        },
      },
      { status: 401 }
    );
  }),

  http.get(`${API_URL}/api/v1/auth/me`, () => {
    return HttpResponse.json({
      user: {
        id: 1,
        email: 'test@example.com',
        name: 'Test User',
        role: 'member',
      },
    });
  }),

  // プロジェクト
  http.get(`${API_URL}/api/v1/organizations/:slug/projects`, () => {
    return HttpResponse.json({
      data: [
        {
          id: 1,
          name: 'Project 1',
          description: 'Description 1',
          status: 'active',
          ownerId: 1,
          owner: { id: 1, name: 'Test User' },
          tasksCount: 5,
          completedTasksCount: 2,
        },
        {
          id: 2,
          name: 'Project 2',
          description: 'Description 2',
          status: 'active',
          ownerId: 1,
          owner: { id: 1, name: 'Test User' },
          tasksCount: 3,
          completedTasksCount: 1,
        },
      ],
      meta: {
        currentPage: 1,
        totalPages: 1,
        totalCount: 2,
        perPage: 25,
      },
    });
  }),

  http.post(`${API_URL}/api/v1/organizations/:slug/projects`, async ({ request }) => {
    const body = await request.json() as { project: { name: string; description?: string } };

    return HttpResponse.json(
      {
        data: {
          id: 3,
          name: body.project.name,
          description: body.project.description ?? null,
          status: 'active',
          ownerId: 1,
          owner: { id: 1, name: 'Test User' },
          tasksCount: 0,
          completedTasksCount: 0,
        },
      },
      { status: 201 }
    );
  }),

  // タスク
  http.get(`${API_URL}/api/v1/organizations/:slug/projects/:projectId/tasks`, () => {
    return HttpResponse.json({
      data: [
        {
          id: 1,
          title: 'Task 1',
          description: 'Description 1',
          status: 'pending',
          priority: 'medium',
          dueDate: '2024-12-31',
          projectId: 1,
          assigneeId: 1,
          assignee: { id: 1, name: 'Test User' },
          createdById: 1,
        },
      ],
    });
  }),
];
```

**src/test/mocks/server.ts:**
```typescript
import { setupServer } from 'msw/node';
import { handlers } from './handlers';

export const server = setupServer(...handlers);
```

---

## Step 4: テストユーティリティ

**src/test/utils.tsx:**
```typescript
import { ReactElement } from 'react';
import { render, RenderOptions } from '@testing-library/react';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { BrowserRouter } from 'react-router-dom';

const createTestQueryClient = () =>
  new QueryClient({
    defaultOptions: {
      queries: {
        retry: false,
        gcTime: 0,
      },
      mutations: {
        retry: false,
      },
    },
  });

interface WrapperProps {
  children: React.ReactNode;
}

function AllTheProviders({ children }: WrapperProps) {
  const queryClient = createTestQueryClient();

  return (
    <QueryClientProvider client={queryClient}>
      <BrowserRouter>{children}</BrowserRouter>
    </QueryClientProvider>
  );
}

function customRender(
  ui: ReactElement,
  options?: Omit<RenderOptions, 'wrapper'>
) {
  return render(ui, { wrapper: AllTheProviders, ...options });
}

export * from '@testing-library/react';
export { customRender as render };
```

---

## Step 5: コンポーネントテスト

**src/components/ui/Button.test.tsx:**
```typescript
import { describe, it, expect, vi } from 'vitest';
import { render, screen } from '@/test/utils';
import userEvent from '@testing-library/user-event';
import { Button } from './Button';

describe('Button', () => {
  it('renders children correctly', () => {
    render(<Button>Click me</Button>);
    expect(screen.getByRole('button', { name: /click me/i })).toBeInTheDocument();
  });

  it('calls onClick when clicked', async () => {
    const handleClick = vi.fn();
    const user = userEvent.setup();

    render(<Button onClick={handleClick}>Click me</Button>);
    await user.click(screen.getByRole('button'));

    expect(handleClick).toHaveBeenCalledTimes(1);
  });

  it('is disabled when disabled prop is true', () => {
    render(<Button disabled>Click me</Button>);
    expect(screen.getByRole('button')).toBeDisabled();
  });

  it('shows loading spinner when isLoading is true', () => {
    render(<Button isLoading>Submit</Button>);
    expect(screen.getByRole('button')).toBeDisabled();
    expect(screen.getByTestId('loading-spinner')).toBeInTheDocument();
  });

  it('applies variant classes correctly', () => {
    const { rerender } = render(<Button variant="primary">Primary</Button>);
    expect(screen.getByRole('button')).toHaveClass('bg-primary');

    rerender(<Button variant="danger">Danger</Button>);
    expect(screen.getByRole('button')).toHaveClass('bg-red');
  });
});
```

**src/components/ui/Input.test.tsx:**
```typescript
import { describe, it, expect, vi } from 'vitest';
import { render, screen } from '@/test/utils';
import userEvent from '@testing-library/user-event';
import { Input } from './Input';

describe('Input', () => {
  it('renders with label', () => {
    render(<Input label="Email" name="email" />);
    expect(screen.getByLabelText(/email/i)).toBeInTheDocument();
  });

  it('shows error message', () => {
    render(
      <Input label="Email" name="email" error="Invalid email" />
    );
    expect(screen.getByText(/invalid email/i)).toBeInTheDocument();
  });

  it('calls onChange when typing', async () => {
    const handleChange = vi.fn();
    const user = userEvent.setup();

    render(<Input label="Email" name="email" onChange={handleChange} />);
    await user.type(screen.getByLabelText(/email/i), 'test@example.com');

    expect(handleChange).toHaveBeenCalled();
  });

  it('shows required indicator', () => {
    render(<Input label="Email" name="email" required />);
    expect(screen.getByText('*')).toBeInTheDocument();
  });
});
```

---

## Step 6: フックのテスト

**src/hooks/useAuth.test.ts:**
```typescript
import { describe, it, expect, vi, beforeEach } from 'vitest';
import { renderHook, waitFor, act } from '@testing-library/react';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { BrowserRouter } from 'react-router-dom';
import { useAuth } from './useAuth';
import { useAuthStore } from '@/stores/authStore';
import { server } from '@/test/mocks/server';
import { http, HttpResponse } from 'msw';

const createWrapper = () => {
  const queryClient = new QueryClient({
    defaultOptions: { queries: { retry: false } },
  });

  return function Wrapper({ children }: { children: React.ReactNode }) {
    return (
      <QueryClientProvider client={queryClient}>
        <BrowserRouter>{children}</BrowserRouter>
      </QueryClientProvider>
    );
  };
};

describe('useAuth', () => {
  beforeEach(() => {
    useAuthStore.setState({
      user: null,
      tokens: null,
      isAuthenticated: false,
      isLoading: false,
    });
  });

  it('logs in successfully with valid credentials', async () => {
    const { result } = renderHook(() => useAuth(), {
      wrapper: createWrapper(),
    });

    act(() => {
      result.current.login({
        email: 'test@example.com',
        password: 'password',
      });
    });

    await waitFor(() => {
      expect(result.current.isAuthenticated).toBe(true);
    });

    expect(result.current.user?.email).toBe('test@example.com');
  });

  it('handles login failure', async () => {
    const { result } = renderHook(() => useAuth(), {
      wrapper: createWrapper(),
    });

    act(() => {
      result.current.login({
        email: 'wrong@example.com',
        password: 'wrong',
      });
    });

    await waitFor(() => {
      expect(result.current.loginError).toBeTruthy();
    });

    expect(result.current.isAuthenticated).toBe(false);
  });

  it('logs out successfully', async () => {
    // まずログイン
    useAuthStore.setState({
      user: { id: 1, email: 'test@example.com', name: 'Test', role: 'member' },
      tokens: { accessToken: 'token', refreshToken: 'refresh', expiresAt: Date.now() + 10000 },
      isAuthenticated: true,
      isLoading: false,
    });

    server.use(
      http.delete('http://localhost:3000/api/v1/auth/logout', () => {
        return new HttpResponse(null, { status: 204 });
      })
    );

    const { result } = renderHook(() => useAuth(), {
      wrapper: createWrapper(),
    });

    act(() => {
      result.current.logout();
    });

    await waitFor(() => {
      expect(result.current.isAuthenticated).toBe(false);
    });
  });
});
```

---

## Step 7: ページテスト

**src/pages/auth/LoginPage.test.tsx:**
```typescript
import { describe, it, expect, vi } from 'vitest';
import { render, screen, waitFor } from '@/test/utils';
import userEvent from '@testing-library/user-event';
import { LoginPage } from './LoginPage';

const mockNavigate = vi.fn();
vi.mock('react-router-dom', async () => {
  const actual = await vi.importActual('react-router-dom');
  return {
    ...actual,
    useNavigate: () => mockNavigate,
  };
});

describe('LoginPage', () => {
  it('renders login form', () => {
    render(<LoginPage />);

    expect(screen.getByLabelText(/メールアドレス/i)).toBeInTheDocument();
    expect(screen.getByLabelText(/パスワード/i)).toBeInTheDocument();
    expect(screen.getByRole('button', { name: /ログイン/i })).toBeInTheDocument();
  });

  it('shows validation errors for empty fields', async () => {
    const user = userEvent.setup();
    render(<LoginPage />);

    await user.click(screen.getByRole('button', { name: /ログイン/i }));

    await waitFor(() => {
      expect(screen.getByText(/メールアドレスを入力してください/i)).toBeInTheDocument();
    });
  });

  it('shows error for invalid email format', async () => {
    const user = userEvent.setup();
    render(<LoginPage />);

    await user.type(screen.getByLabelText(/メールアドレス/i), 'invalid-email');
    await user.type(screen.getByLabelText(/パスワード/i), 'password');
    await user.click(screen.getByRole('button', { name: /ログイン/i }));

    await waitFor(() => {
      expect(screen.getByText(/有効なメールアドレス/i)).toBeInTheDocument();
    });
  });

  it('submits form with valid credentials', async () => {
    const user = userEvent.setup();
    render(<LoginPage />);

    await user.type(screen.getByLabelText(/メールアドレス/i), 'test@example.com');
    await user.type(screen.getByLabelText(/パスワード/i), 'password');
    await user.click(screen.getByRole('button', { name: /ログイン/i }));

    await waitFor(() => {
      expect(mockNavigate).toHaveBeenCalledWith('/dashboard');
    });
  });

  it('shows error message on login failure', async () => {
    const user = userEvent.setup();
    render(<LoginPage />);

    await user.type(screen.getByLabelText(/メールアドレス/i), 'wrong@example.com');
    await user.type(screen.getByLabelText(/パスワード/i), 'wrong');
    await user.click(screen.getByRole('button', { name: /ログイン/i }));

    await waitFor(() => {
      expect(screen.getByText(/正しくありません/i)).toBeInTheDocument();
    });
  });

  it('disables button while loading', async () => {
    const user = userEvent.setup();
    render(<LoginPage />);

    await user.type(screen.getByLabelText(/メールアドレス/i), 'test@example.com');
    await user.type(screen.getByLabelText(/パスワード/i), 'password');

    const button = screen.getByRole('button', { name: /ログイン/i });
    await user.click(button);

    expect(button).toBeDisabled();
  });
});
```

---

## Step 8: E2E テスト（Playwright）

**playwright.config.ts:**
```typescript
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './e2e',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: 'html',
  use: {
    baseURL: 'http://localhost:5173',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
  },
  projects: [
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] },
    },
    {
      name: 'firefox',
      use: { ...devices['Desktop Firefox'] },
    },
    {
      name: 'webkit',
      use: { ...devices['Desktop Safari'] },
    },
    {
      name: 'Mobile Chrome',
      use: { ...devices['Pixel 5'] },
    },
  ],
  webServer: {
    command: 'npm run dev',
    url: 'http://localhost:5173',
    reuseExistingServer: !process.env.CI,
  },
});
```

**e2e/auth.spec.ts:**
```typescript
import { test, expect } from '@playwright/test';

test.describe('Authentication', () => {
  test.beforeEach(async ({ page }) => {
    await page.goto('/login');
  });

  test('shows login form', async ({ page }) => {
    await expect(page.getByLabel('メールアドレス')).toBeVisible();
    await expect(page.getByLabel('パスワード')).toBeVisible();
    await expect(page.getByRole('button', { name: 'ログイン' })).toBeVisible();
  });

  test('shows validation errors for empty submission', async ({ page }) => {
    await page.getByRole('button', { name: 'ログイン' }).click();

    await expect(page.getByText('メールアドレスを入力してください')).toBeVisible();
  });

  test('logs in successfully', async ({ page }) => {
    await page.getByLabel('メールアドレス').fill('test@example.com');
    await page.getByLabel('パスワード').fill('Password123!');
    await page.getByRole('button', { name: 'ログイン' }).click();

    await expect(page).toHaveURL('/dashboard');
    await expect(page.getByText('Test User')).toBeVisible();
  });

  test('shows error for invalid credentials', async ({ page }) => {
    await page.getByLabel('メールアドレス').fill('wrong@example.com');
    await page.getByLabel('パスワード').fill('wrong');
    await page.getByRole('button', { name: 'ログイン' }).click();

    await expect(page.getByText('正しくありません')).toBeVisible();
  });

  test('redirects to login when accessing protected route', async ({ page }) => {
    await page.goto('/dashboard');

    await expect(page).toHaveURL('/login');
  });
});
```

**e2e/projects.spec.ts:**
```typescript
import { test, expect } from '@playwright/test';

test.describe('Projects', () => {
  test.beforeEach(async ({ page }) => {
    // ログイン
    await page.goto('/login');
    await page.getByLabel('メールアドレス').fill('test@example.com');
    await page.getByLabel('パスワード').fill('Password123!');
    await page.getByRole('button', { name: 'ログイン' }).click();
    await page.waitForURL('/dashboard');

    await page.goto('/projects');
  });

  test('displays project list', async ({ page }) => {
    await expect(page.getByText('Project 1')).toBeVisible();
    await expect(page.getByText('Project 2')).toBeVisible();
  });

  test('creates new project', async ({ page }) => {
    await page.getByRole('button', { name: '新規作成' }).click();

    await page.getByLabel('プロジェクト名').fill('New Project');
    await page.getByLabel('説明').fill('Project description');
    await page.getByRole('button', { name: '作成' }).click();

    await expect(page.getByText('New Project')).toBeVisible();
  });

  test('shows validation error for empty project name', async ({ page }) => {
    await page.getByRole('button', { name: '新規作成' }).click();
    await page.getByRole('button', { name: '作成' }).click();

    await expect(page.getByText('プロジェクト名を入力してください')).toBeVisible();
  });

  test('navigates to project detail', async ({ page }) => {
    await page.getByText('Project 1').click();

    await expect(page).toHaveURL(/\/projects\/1/);
    await expect(page.getByRole('heading', { name: 'Project 1' })).toBeVisible();
  });

  test('filters projects by search', async ({ page }) => {
    await page.getByPlaceholder('プロジェクトを検索').fill('Project 1');

    await expect(page.getByText('Project 1')).toBeVisible();
    await expect(page.getByText('Project 2')).not.toBeVisible();
  });
});
```

---

## Step 9: テスト実行スクリプト

**package.json:**
```json
{
  "scripts": {
    "test": "vitest",
    "test:ui": "vitest --ui",
    "test:run": "vitest run",
    "test:coverage": "vitest run --coverage",
    "test:e2e": "playwright test",
    "test:e2e:ui": "playwright test --ui",
    "test:e2e:headed": "playwright test --headed",
    "test:all": "npm run test:run && npm run test:e2e"
  }
}
```

---

## Step 10: CI 統合

**.github/workflows/frontend-test.yml:**
```yaml
name: Frontend Tests

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

jobs:
  unit-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Run unit tests
        run: npm run test:coverage

      - name: Upload coverage
        uses: codecov/codecov-action@v3
        with:
          files: coverage/coverage-final.json

  e2e-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps

      - name: Run E2E tests
        run: npm run test:e2e

      - name: Upload test results
        uses: actions/upload-artifact@v3
        if: always()
        with:
          name: playwright-report
          path: playwright-report/
```

---

## まとめ

このレッスンでは以下を実装しました：

- **Vitest セットアップ**: 高速なユニットテスト環境
- **React Testing Library**: コンポーネントテスト
- **MSW**: API モックによる統合テスト
- **Playwright**: E2E テスト
- **CI 統合**: 自動テストパイプライン

---

## チャレンジ課題

1. **ビジュアルリグレッションテスト**: Chromatic や Percy を使ったUIスナップショットテストを追加してください

2. **アクセシビリティテスト**: axe-core を使ったa11yテストを追加してください

3. **パフォーマンステスト**: Lighthouse CI を使ったパフォーマンス監視を設定してください

---

## 次のレッスン

[Lesson 13: ログと監視](./lesson-13.md)
