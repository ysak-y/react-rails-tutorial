# Lesson 10: 状態管理の改善

## このレッスンで学ぶこと

- カスタムフックの作成と活用
- データフェッチングの最適化
- 楽観的UI更新の実装
- エラー境界（Error Boundary）の実装
- useReducerによる複雑な状態管理

## 前提条件

- Lesson 9が完了していること
- React Hooksの基本を理解していること

---

## Step 1: カスタムフックとは

カスタムフックは、ロジックを再利用可能な関数として切り出したものです。

**メリット：**
- コンポーネントのコードがシンプルになる
- ロジックを複数のコンポーネントで共有できる
- テストが容易になる

---

## Step 2: データフェッチング用カスタムフック

**src/hooks/useApi.js** (新規作成)
```javascript
import { useState, useCallback } from 'react';

export function useApi(apiFunction) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);

  const execute = useCallback(
    async (...args) => {
      setLoading(true);
      setError(null);

      try {
        const result = await apiFunction(...args);
        setData(result);
        return result;
      } catch (err) {
        const errorMessage = err.response?.data?.error ||
          err.response?.data?.errors?.join(', ') ||
          'エラーが発生しました';
        setError(errorMessage);
        throw err;
      } finally {
        setLoading(false);
      }
    },
    [apiFunction]
  );

  const reset = useCallback(() => {
    setData(null);
    setError(null);
    setLoading(false);
  }, []);

  return { data, loading, error, execute, reset };
}
```

ディレクトリを作成：

```bash
mkdir src/hooks
```

---

## Step 3: プロジェクト用カスタムフック

**src/hooks/useProjects.js** (新規作成)
```javascript
import { useState, useEffect, useCallback } from 'react';
import {
  getProjects,
  createProject,
  updateProject,
  deleteProject,
} from '../services/projectService';
import { useToast } from '../contexts/ToastContext';

export function useProjects() {
  const [projects, setProjects] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);
  const toast = useToast();

  const fetchProjects = useCallback(async () => {
    setLoading(true);
    setError(null);

    try {
      const data = await getProjects();
      setProjects(data.projects);
    } catch (err) {
      setError('プロジェクトの取得に失敗しました');
    } finally {
      setLoading(false);
    }
  }, []);

  useEffect(() => {
    fetchProjects();
  }, [fetchProjects]);

  const addProject = useCallback(
    async (projectData) => {
      const data = await createProject(projectData);
      setProjects((prev) => [data.project, ...prev]);
      toast.success('プロジェクトを作成しました');
      return data.project;
    },
    [toast]
  );

  const editProject = useCallback(
    async (id, projectData) => {
      const data = await updateProject(id, projectData);
      setProjects((prev) =>
        prev.map((p) => (p.id === id ? data.project : p))
      );
      toast.success('プロジェクトを更新しました');
      return data.project;
    },
    [toast]
  );

  const removeProject = useCallback(
    async (id) => {
      await deleteProject(id);
      setProjects((prev) => prev.filter((p) => p.id !== id));
      toast.success('プロジェクトを削除しました');
    },
    [toast]
  );

  return {
    projects,
    loading,
    error,
    fetchProjects,
    addProject,
    editProject,
    removeProject,
  };
}
```

---

## Step 4: タスク用カスタムフック

**src/hooks/useTasks.js** (新規作成)
```javascript
import { useState, useEffect, useCallback } from 'react';
import {
  getTasks,
  createTask,
  updateTask,
  deleteTask,
} from '../services/taskService';
import { useToast } from '../contexts/ToastContext';

export function useTasks(projectId) {
  const [tasks, setTasks] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);
  const toast = useToast();

  const fetchTasks = useCallback(async () => {
    if (!projectId) return;

    setLoading(true);
    setError(null);

    try {
      const data = await getTasks(projectId);
      setTasks(data.tasks);
    } catch (err) {
      setError('タスクの取得に失敗しました');
    } finally {
      setLoading(false);
    }
  }, [projectId]);

  useEffect(() => {
    fetchTasks();
  }, [fetchTasks]);

  const addTask = useCallback(
    async (taskData) => {
      const data = await createTask(projectId, taskData);
      setTasks((prev) => [data.task, ...prev]);
      toast.success('タスクを作成しました');
      return data.task;
    },
    [projectId, toast]
  );

  const editTask = useCallback(
    async (taskId, taskData) => {
      const data = await updateTask(projectId, taskId, taskData);
      setTasks((prev) =>
        prev.map((t) => (t.id === taskId ? data.task : t))
      );
      return data.task;
    },
    [projectId]
  );

  const removeTask = useCallback(
    async (taskId) => {
      await deleteTask(projectId, taskId);
      setTasks((prev) => prev.filter((t) => t.id !== taskId));
      toast.success('タスクを削除しました');
    },
    [projectId, toast]
  );

  // 楽観的UI更新でのステータス変更
  const changeStatus = useCallback(
    async (taskId, newStatus) => {
      // 楽観的更新: まずUIを更新
      const previousTasks = tasks;
      setTasks((prev) =>
        prev.map((t) => (t.id === taskId ? { ...t, status: newStatus } : t))
      );

      try {
        await updateTask(projectId, taskId, { status: newStatus });
      } catch (err) {
        // エラー時は元に戻す
        setTasks(previousTasks);
        toast.error('ステータスの更新に失敗しました');
        throw err;
      }
    },
    [projectId, tasks, toast]
  );

  return {
    tasks,
    loading,
    error,
    fetchTasks,
    addTask,
    editTask,
    removeTask,
    changeStatus,
  };
}
```

---

## Step 5: 楽観的UI更新の説明

楽観的UI更新とは、サーバーからの応答を待たずに先にUIを更新する手法です。

```
従来のフロー:
1. ユーザーがアクション → 2. ローディング表示 → 3. API呼び出し → 4. 成功したらUI更新

楽観的UI更新:
1. ユーザーがアクション → 2. 即座にUI更新 → 3. バックグラウンドでAPI呼び出し → 4. 失敗したら元に戻す
```

**メリット：** 操作が瞬時に反映され、UXが向上する
**デメリット：** エラー時のロールバック処理が必要

---

## Step 6: Error Boundary（エラー境界）の実装

Reactコンポーネントでエラーが発生した際に、アプリ全体がクラッシュするのを防ぎます。

**src/components/ErrorBoundary.jsx** (新規作成)
```jsx
import { Component } from 'react';

class ErrorBoundary extends Component {
  constructor(props) {
    super(props);
    this.state = { hasError: false, error: null };
  }

  static getDerivedStateFromError(error) {
    return { hasError: true, error };
  }

  componentDidCatch(error, errorInfo) {
    console.error('Error caught by boundary:', error, errorInfo);
    // エラー報告サービスに送信することも可能
  }

  render() {
    if (this.state.hasError) {
      return (
        <div className="min-h-screen flex items-center justify-center bg-gray-100">
          <div className="card max-w-md text-center">
            <h2 className="text-xl font-bold text-red-500 mb-4">
              エラーが発生しました
            </h2>
            <p className="text-gray-600 mb-4">
              予期しないエラーが発生しました。ページを再読み込みしてください。
            </p>
            <button
              onClick={() => window.location.reload()}
              className="btn btn-primary"
            >
              ページを再読み込み
            </button>
          </div>
        </div>
      );
    }

    return this.props.children;
  }
}

export default ErrorBoundary;
```

---

## Step 7: useReducerによる複雑な状態管理

フォームなど、関連する状態が多い場合はuseReducerが有効です。

**src/hooks/useForm.js** (新規作成)
```javascript
import { useReducer, useCallback } from 'react';

const formReducer = (state, action) => {
  switch (action.type) {
    case 'SET_FIELD':
      return {
        ...state,
        values: { ...state.values, [action.field]: action.value },
        errors: { ...state.errors, [action.field]: null },
        touched: { ...state.touched, [action.field]: true },
      };

    case 'SET_ERROR':
      return {
        ...state,
        errors: { ...state.errors, [action.field]: action.error },
      };

    case 'SET_ERRORS':
      return {
        ...state,
        errors: action.errors,
      };

    case 'SET_SUBMITTING':
      return {
        ...state,
        isSubmitting: action.value,
      };

    case 'RESET':
      return {
        values: action.initialValues,
        errors: {},
        touched: {},
        isSubmitting: false,
      };

    default:
      return state;
  }
};

export function useForm(initialValues = {}, validate) {
  const [state, dispatch] = useReducer(formReducer, {
    values: initialValues,
    errors: {},
    touched: {},
    isSubmitting: false,
  });

  const setFieldValue = useCallback((field, value) => {
    dispatch({ type: 'SET_FIELD', field, value });
  }, []);

  const handleChange = useCallback((e) => {
    const { name, value, type, checked } = e.target;
    setFieldValue(name, type === 'checkbox' ? checked : value);
  }, [setFieldValue]);

  const validateForm = useCallback(() => {
    if (!validate) return true;

    const errors = validate(state.values);
    dispatch({ type: 'SET_ERRORS', errors });
    return Object.keys(errors).length === 0;
  }, [validate, state.values]);

  const handleSubmit = useCallback(
    (onSubmit) => async (e) => {
      e.preventDefault();

      if (!validateForm()) return;

      dispatch({ type: 'SET_SUBMITTING', value: true });

      try {
        await onSubmit(state.values);
      } finally {
        dispatch({ type: 'SET_SUBMITTING', value: false });
      }
    },
    [validateForm, state.values]
  );

  const reset = useCallback(() => {
    dispatch({ type: 'RESET', initialValues });
  }, [initialValues]);

  return {
    values: state.values,
    errors: state.errors,
    touched: state.touched,
    isSubmitting: state.isSubmitting,
    handleChange,
    setFieldValue,
    handleSubmit,
    validateForm,
    reset,
  };
}
```

---

## Step 8: プロジェクト一覧ページの改善

**src/pages/Projects.jsx** を更新：

```jsx
import { Link } from 'react-router-dom';
import { useProjects } from '../hooks/useProjects';
import Loading from '../components/Loading';

function Projects() {
  const { projects, loading, error, removeProject } = useProjects();

  const handleDelete = async (id, name) => {
    if (!window.confirm(`「${name}」を削除しますか？`)) {
      return;
    }

    try {
      await removeProject(id);
    } catch (err) {
      // エラーはhook内でハンドリング済み
    }
  };

  if (loading) return <Loading text="プロジェクトを読み込み中..." />;

  if (error) {
    return (
      <div className="max-w-4xl mx-auto py-8 px-4">
        <div className="card text-center">
          <p className="text-red-500">{error}</p>
          <button
            onClick={() => window.location.reload()}
            className="btn btn-primary mt-4"
          >
            再読み込み
          </button>
        </div>
      </div>
    );
  }

  return (
    <div className="max-w-6xl mx-auto py-8 px-4">
      <div className="flex justify-between items-center mb-6">
        <h1 className="text-2xl font-bold text-primary-500">プロジェクト一覧</h1>
        <Link to="/projects/new" className="btn btn-primary">
          新規作成
        </Link>
      </div>

      {projects.length === 0 ? (
        <div className="card text-center py-12">
          <p className="text-gray-500 mb-4">プロジェクトがありません</p>
          <Link to="/projects/new" className="btn btn-primary">
            最初のプロジェクトを作成
          </Link>
        </div>
      ) : (
        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
          {projects.map((project) => (
            <div key={project.id} className="card hover:shadow-lg transition-shadow">
              <h2 className="text-lg font-semibold text-primary-500 mb-2">
                {project.name}
              </h2>
              <p className="text-gray-600 text-sm mb-4 line-clamp-2">
                {project.description || '説明なし'}
              </p>
              <div className="flex gap-4 text-sm text-gray-500 mb-4">
                <span>タスク: {project.task_count || 0}</span>
                <span>完了: {project.completed_task_count || 0}</span>
              </div>
              <div className="flex gap-2">
                <Link
                  to={`/projects/${project.id}`}
                  className="btn btn-sm bg-gray-100 text-gray-700 hover:bg-gray-200"
                >
                  詳細
                </Link>
                <Link
                  to={`/projects/${project.id}/edit`}
                  className="btn btn-sm bg-gray-100 text-gray-700 hover:bg-gray-200"
                >
                  編集
                </Link>
                <button
                  onClick={() => handleDelete(project.id, project.name)}
                  className="btn btn-sm btn-danger"
                >
                  削除
                </button>
              </div>
            </div>
          ))}
        </div>
      )}
    </div>
  );
}

export default Projects;
```

---

## Step 9: Appに ErrorBoundary を追加

**src/App.jsx** を更新：

```jsx
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import { AuthProvider } from './contexts/AuthContext';
import { ToastProvider } from './contexts/ToastContext';
import ErrorBoundary from './components/ErrorBoundary';
import Header from './components/Header';
import Home from './pages/Home';
import Login from './pages/Login';
import Signup from './pages/Signup';
import Projects from './pages/Projects';
import ProjectForm from './pages/ProjectForm';
import ProjectDetail from './pages/ProjectDetail';
import ProtectedRoute from './components/ProtectedRoute';

function App() {
  return (
    <ErrorBoundary>
      <BrowserRouter>
        <AuthProvider>
          <ToastProvider>
            <div className="min-h-screen flex flex-col bg-gray-100">
              <Header
                title="TaskFlow"
                subtitle="シンプルなタスク管理アプリ"
              />
              <main className="flex-1">
                <Routes>
                  <Route path="/" element={<Home />} />
                  <Route path="/login" element={<Login />} />
                  <Route path="/signup" element={<Signup />} />
                  <Route
                    path="/projects"
                    element={
                      <ProtectedRoute>
                        <Projects />
                      </ProtectedRoute>
                    }
                  />
                  <Route
                    path="/projects/new"
                    element={
                      <ProtectedRoute>
                        <ProjectForm />
                      </ProtectedRoute>
                    }
                  />
                  <Route
                    path="/projects/:id"
                    element={
                      <ProtectedRoute>
                        <ProjectDetail />
                      </ProtectedRoute>
                    }
                  />
                  <Route
                    path="/projects/:id/edit"
                    element={
                      <ProtectedRoute>
                        <ProjectForm />
                      </ProtectedRoute>
                    }
                  />
                </Routes>
              </main>
              <footer className="bg-gray-200 py-4 text-center text-gray-600">
                <p>&copy; 2024 TaskFlow</p>
              </footer>
            </div>
          </ToastProvider>
        </AuthProvider>
      </BrowserRouter>
    </ErrorBoundary>
  );
}

export default App;
```

---

## Step 10: Gitにコミット

```bash
cd ~/taskflow/taskflow-frontend
git add .
git commit -m "Add custom hooks, optimistic updates, and error boundary"
```

---

## まとめ

このレッスンでは以下を学びました：

- カスタムフックの作成とメリット
- データフェッチングの抽象化
- 楽観的UI更新の実装
- Error Boundaryによるエラーハンドリング
- useReducerを使った複雑なフォーム状態管理

次のレッスンでは、テストの書き方を学びます。

---

## チャレンジ課題

1. `useLocalStorage`フックを作成して、フォームの入力内容を永続化してみましょう

2. `useDebounce`フックを作成して、検索フォームの入力をデバウンスしてみましょう

3. Error Boundaryを拡張して、エラーログを外部サービスに送信する機能を追加してみましょう

---

## 次のレッスン

[Lesson 11: テストの書き方](./lesson-11.md)
