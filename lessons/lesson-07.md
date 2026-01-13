# Lesson 7: プロジェクト機能（CRUD基礎）

## このレッスンで学ぶこと

- Projectモデルの作成
- RESTful APIエンドポイントの実装
- Reactでのプロジェクト一覧表示
- 作成・編集・削除フォームの実装
- CRUD操作の全体像

## 前提条件

- Lesson 6が完了していること
- 認証機能が正常に動作していること

---

## Step 1: CRUDとは

**CRUD**はデータ操作の基本的な4つの機能を表します：

| 操作 | HTTP Method | 説明 |
|------|-------------|------|
| **C**reate | POST | 新規作成 |
| **R**ead | GET | 取得（一覧・詳細） |
| **U**pdate | PATCH/PUT | 更新 |
| **D**elete | DELETE | 削除 |

これらの操作をプロジェクト機能で実装していきます。

---

## Step 2: Projectモデルの作成（Rails側）

```bash
cd ~/taskflow/taskflow-api
rails generate model Project name:string description:text user:references
```

マイグレーションファイルを確認：

**db/migrate/xxxx_create_projects.rb**
```ruby
class CreateProjects < ActiveRecord::Migration[7.1]
  def change
    create_table :projects do |t|
      t.string :name, null: false
      t.text :description
      t.references :user, null: false, foreign_key: true

      t.timestamps
    end
  end
end
```

マイグレーション実行：

```bash
rails db:migrate
```

---

## Step 3: モデルの設定

**app/models/project.rb**
```ruby
class Project < ApplicationRecord
  belongs_to :user

  validates :name, presence: true, length: { maximum: 100 }
  validates :description, length: { maximum: 500 }
end
```

**app/models/user.rb** にアソシエーションを追加
```ruby
class User < ApplicationRecord
  has_secure_password
  has_many :projects, dependent: :destroy  # 追加

  # ... 以下同じ
end
```

---

## Step 4: Projectsコントローラーの作成

```bash
rails generate controller Api::V1::Projects
```

**app/controllers/api/v1/projects_controller.rb**
```ruby
module Api
  module V1
    class ProjectsController < ApplicationController
      before_action :authenticate_user!
      before_action :set_project, only: [:show, :update, :destroy]

      # GET /api/v1/projects
      def index
        projects = current_user.projects.order(created_at: :desc)
        render json: { projects: projects }
      end

      # GET /api/v1/projects/:id
      def show
        render json: { project: @project }
      end

      # POST /api/v1/projects
      def create
        project = current_user.projects.build(project_params)

        if project.save
          render json: { project: project }, status: :created
        else
          render json: { errors: project.errors.full_messages }, status: :unprocessable_entity
        end
      end

      # PATCH /api/v1/projects/:id
      def update
        if @project.update(project_params)
          render json: { project: @project }
        else
          render json: { errors: @project.errors.full_messages }, status: :unprocessable_entity
        end
      end

      # DELETE /api/v1/projects/:id
      def destroy
        @project.destroy
        render json: { message: 'プロジェクトを削除しました' }
      end

      private

      def set_project
        @project = current_user.projects.find(params[:id])
      end

      def project_params
        params.require(:project).permit(:name, :description)
      end
    end
  end
end
```

---

## Step 5: ルーティングの設定

**config/routes.rb** を更新：

```ruby
Rails.application.routes.draw do
  namespace :api do
    namespace :v1 do
      get 'health', to: 'health#index'

      namespace :auth do
        post 'signup', to: 'registrations#create'
        post 'login', to: 'sessions#create'
        get 'me', to: 'me#show'
      end

      resources :projects
    end
  end
end
```

ルーティング確認：

```bash
rails routes | grep projects
```

```
api_v1_projects     GET    /api/v1/projects(.:format)          api/v1/projects#index
                    POST   /api/v1/projects(.:format)          api/v1/projects#create
api_v1_project      GET    /api/v1/projects/:id(.:format)      api/v1/projects#show
                    PATCH  /api/v1/projects/:id(.:format)      api/v1/projects#update
                    DELETE /api/v1/projects/:id(.:format)      api/v1/projects#destroy
```

---

## Step 6: Rails APIの動作確認

サーバーを起動してテスト：

```bash
rails s
```

### プロジェクト作成のテスト

```bash
# まずログインしてトークン取得
TOKEN=$(curl -s -X POST http://localhost:3000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "test@example.com", "password": "password123"}' | jq -r '.token')

# プロジェクト作成
curl -X POST http://localhost:3000/api/v1/projects \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "project": {
      "name": "最初のプロジェクト",
      "description": "これはテストプロジェクトです"
    }
  }'
```

---

## Step 7: プロジェクトサービスの作成（React側）

**src/services/projectService.js** (新規作成)
```javascript
import api from './api';

export const getProjects = async () => {
  const response = await api.get('/api/v1/projects');
  return response.data;
};

export const getProject = async (id) => {
  const response = await api.get(`/api/v1/projects/${id}`);
  return response.data;
};

export const createProject = async (projectData) => {
  const response = await api.post('/api/v1/projects', { project: projectData });
  return response.data;
};

export const updateProject = async (id, projectData) => {
  const response = await api.patch(`/api/v1/projects/${id}`, { project: projectData });
  return response.data;
};

export const deleteProject = async (id) => {
  const response = await api.delete(`/api/v1/projects/${id}`);
  return response.data;
};
```

---

## Step 8: プロジェクト一覧ページの作成

**src/pages/Projects.jsx** (新規作成)
```jsx
import { useState, useEffect } from 'react';
import { Link } from 'react-router-dom';
import { getProjects, deleteProject } from '../services/projectService';
import './Projects.css';

function Projects() {
  const [projects, setProjects] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    fetchProjects();
  }, []);

  const fetchProjects = async () => {
    try {
      const data = await getProjects();
      setProjects(data.projects);
    } catch (err) {
      setError('プロジェクトの取得に失敗しました');
    } finally {
      setLoading(false);
    }
  };

  const handleDelete = async (id, name) => {
    if (!window.confirm(`「${name}」を削除しますか？`)) {
      return;
    }

    try {
      await deleteProject(id);
      setProjects(projects.filter((p) => p.id !== id));
    } catch (err) {
      alert('削除に失敗しました');
    }
  };

  if (loading) return <div className="loading">読み込み中...</div>;
  if (error) return <div className="error">{error}</div>;

  return (
    <div className="projects-page">
      <div className="projects-header">
        <h1>プロジェクト一覧</h1>
        <Link to="/projects/new" className="btn btn-primary">
          新規作成
        </Link>
      </div>

      {projects.length === 0 ? (
        <div className="empty-state">
          <p>プロジェクトがありません</p>
          <p>「新規作成」ボタンからプロジェクトを作成しましょう</p>
        </div>
      ) : (
        <div className="projects-grid">
          {projects.map((project) => (
            <div key={project.id} className="project-card">
              <h2>{project.name}</h2>
              <p>{project.description || '説明なし'}</p>
              <div className="project-actions">
                <Link to={`/projects/${project.id}`} className="btn btn-sm">
                  詳細
                </Link>
                <Link to={`/projects/${project.id}/edit`} className="btn btn-sm">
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

**src/pages/Projects.css** (新規作成)
```css
.projects-page {
  padding: 2rem;
  max-width: 1200px;
  margin: 0 auto;
}

.projects-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 2rem;
}

.projects-header h1 {
  margin: 0;
  color: #1a1a2e;
}

.empty-state {
  text-align: center;
  padding: 3rem;
  background: white;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 1.5rem;
}

.project-card {
  background: white;
  border-radius: 8px;
  padding: 1.5rem;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.project-card h2 {
  margin: 0 0 0.5rem;
  color: #1a1a2e;
  font-size: 1.25rem;
}

.project-card p {
  color: #666;
  margin: 0 0 1rem;
}

.project-actions {
  display: flex;
  gap: 0.5rem;
}

.btn {
  display: inline-block;
  padding: 0.5rem 1rem;
  border: none;
  border-radius: 4px;
  text-decoration: none;
  cursor: pointer;
  font-size: 0.875rem;
}

.btn-primary {
  background-color: #1a1a2e;
  color: white;
}

.btn-sm {
  padding: 0.375rem 0.75rem;
  font-size: 0.8rem;
  background-color: #f0f0f0;
  color: #333;
}

.btn-sm:hover {
  background-color: #e0e0e0;
}

.btn-danger {
  background-color: #dc3545;
  color: white;
}

.btn-danger:hover {
  background-color: #c82333;
}

.loading, .error {
  text-align: center;
  padding: 2rem;
}

.error {
  color: #dc3545;
}
```

---

## Step 9: プロジェクト作成・編集フォーム

**src/pages/ProjectForm.jsx** (新規作成)
```jsx
import { useState, useEffect } from 'react';
import { useNavigate, useParams } from 'react-router-dom';
import { createProject, getProject, updateProject } from '../services/projectService';
import './ProjectForm.css';

function ProjectForm() {
  const { id } = useParams();
  const isEditing = !!id;
  const navigate = useNavigate();

  const [formData, setFormData] = useState({
    name: '',
    description: '',
  });
  const [errors, setErrors] = useState([]);
  const [loading, setLoading] = useState(false);
  const [fetching, setFetching] = useState(isEditing);

  useEffect(() => {
    if (isEditing) {
      fetchProject();
    }
  }, [id]);

  const fetchProject = async () => {
    try {
      const data = await getProject(id);
      setFormData({
        name: data.project.name,
        description: data.project.description || '',
      });
    } catch (err) {
      setErrors(['プロジェクトの取得に失敗しました']);
    } finally {
      setFetching(false);
    }
  };

  const handleChange = (e) => {
    const { name, value } = e.target;
    setFormData((prev) => ({
      ...prev,
      [name]: value,
    }));
  };

  const handleSubmit = async (e) => {
    e.preventDefault();
    setErrors([]);
    setLoading(true);

    try {
      if (isEditing) {
        await updateProject(id, formData);
      } else {
        await createProject(formData);
      }
      navigate('/projects');
    } catch (err) {
      setErrors(err.response?.data?.errors || ['保存に失敗しました']);
    } finally {
      setLoading(false);
    }
  };

  if (fetching) {
    return <div className="loading">読み込み中...</div>;
  }

  return (
    <div className="project-form-page">
      <h1>{isEditing ? 'プロジェクトを編集' : '新規プロジェクト'}</h1>

      {errors.length > 0 && (
        <div className="error-message">
          <ul>
            {errors.map((error, index) => (
              <li key={index}>{error}</li>
            ))}
          </ul>
        </div>
      )}

      <form onSubmit={handleSubmit} className="project-form">
        <div className="form-group">
          <label htmlFor="name">プロジェクト名 *</label>
          <input
            type="text"
            id="name"
            name="name"
            value={formData.name}
            onChange={handleChange}
            required
            maxLength={100}
            disabled={loading}
          />
        </div>

        <div className="form-group">
          <label htmlFor="description">説明</label>
          <textarea
            id="description"
            name="description"
            value={formData.description}
            onChange={handleChange}
            rows={4}
            maxLength={500}
            disabled={loading}
          />
        </div>

        <div className="form-actions">
          <button
            type="button"
            onClick={() => navigate('/projects')}
            className="btn btn-secondary"
            disabled={loading}
          >
            キャンセル
          </button>
          <button type="submit" className="btn btn-primary" disabled={loading}>
            {loading ? '保存中...' : '保存'}
          </button>
        </div>
      </form>
    </div>
  );
}

export default ProjectForm;
```

**src/pages/ProjectForm.css** (新規作成)
```css
.project-form-page {
  padding: 2rem;
  max-width: 600px;
  margin: 0 auto;
}

.project-form-page h1 {
  margin: 0 0 1.5rem;
  color: #1a1a2e;
}

.project-form {
  background: white;
  padding: 2rem;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.form-group {
  margin-bottom: 1.5rem;
}

.form-group label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: 500;
  color: #333;
}

.form-group input,
.form-group textarea {
  width: 100%;
  padding: 0.75rem;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 1rem;
  font-family: inherit;
}

.form-group input:focus,
.form-group textarea:focus {
  outline: none;
  border-color: #1a1a2e;
}

.form-group textarea {
  resize: vertical;
  min-height: 100px;
}

.form-actions {
  display: flex;
  gap: 1rem;
  justify-content: flex-end;
}

.btn-secondary {
  background-color: #6c757d;
  color: white;
}

.error-message {
  background-color: #fee;
  border: 1px solid #fcc;
  color: #c00;
  padding: 1rem;
  border-radius: 4px;
  margin-bottom: 1rem;
}

.error-message ul {
  margin: 0;
  padding-left: 1.25rem;
}

.loading {
  text-align: center;
  padding: 2rem;
}
```

---

## Step 10: プロジェクト詳細ページ

**src/pages/ProjectDetail.jsx** (新規作成)
```jsx
import { useState, useEffect } from 'react';
import { useParams, useNavigate, Link } from 'react-router-dom';
import { getProject, deleteProject } from '../services/projectService';
import './ProjectDetail.css';

function ProjectDetail() {
  const { id } = useParams();
  const navigate = useNavigate();
  const [project, setProject] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    fetchProject();
  }, [id]);

  const fetchProject = async () => {
    try {
      const data = await getProject(id);
      setProject(data.project);
    } catch (err) {
      setError('プロジェクトの取得に失敗しました');
    } finally {
      setLoading(false);
    }
  };

  const handleDelete = async () => {
    if (!window.confirm('このプロジェクトを削除しますか？')) {
      return;
    }

    try {
      await deleteProject(id);
      navigate('/projects');
    } catch (err) {
      alert('削除に失敗しました');
    }
  };

  if (loading) return <div className="loading">読み込み中...</div>;
  if (error) return <div className="error">{error}</div>;
  if (!project) return <div className="error">プロジェクトが見つかりません</div>;

  return (
    <div className="project-detail-page">
      <div className="project-detail-header">
        <Link to="/projects" className="back-link">
          ← プロジェクト一覧に戻る
        </Link>
      </div>

      <div className="project-detail-card">
        <h1>{project.name}</h1>

        <div className="project-meta">
          <span>作成日: {new Date(project.created_at).toLocaleDateString('ja-JP')}</span>
        </div>

        <div className="project-description">
          <h2>説明</h2>
          <p>{project.description || '説明はありません'}</p>
        </div>

        <div className="project-detail-actions">
          <Link to={`/projects/${id}/edit`} className="btn btn-primary">
            編集
          </Link>
          <button onClick={handleDelete} className="btn btn-danger">
            削除
          </button>
        </div>

        <div className="tasks-section">
          <h2>タスク</h2>
          <p className="coming-soon">次のレッスンで実装します</p>
        </div>
      </div>
    </div>
  );
}

export default ProjectDetail;
```

**src/pages/ProjectDetail.css** (新規作成)
```css
.project-detail-page {
  padding: 2rem;
  max-width: 800px;
  margin: 0 auto;
}

.project-detail-header {
  margin-bottom: 1rem;
}

.back-link {
  color: #666;
  text-decoration: none;
}

.back-link:hover {
  color: #1a1a2e;
}

.project-detail-card {
  background: white;
  border-radius: 8px;
  padding: 2rem;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.project-detail-card h1 {
  margin: 0 0 0.5rem;
  color: #1a1a2e;
}

.project-meta {
  color: #666;
  font-size: 0.875rem;
  margin-bottom: 1.5rem;
}

.project-description {
  margin-bottom: 1.5rem;
}

.project-description h2 {
  font-size: 1rem;
  color: #666;
  margin-bottom: 0.5rem;
}

.project-detail-actions {
  display: flex;
  gap: 1rem;
  margin-bottom: 2rem;
  padding-bottom: 2rem;
  border-bottom: 1px solid #eee;
}

.tasks-section {
  margin-top: 1.5rem;
}

.tasks-section h2 {
  margin-bottom: 1rem;
  color: #1a1a2e;
}

.coming-soon {
  color: #999;
  font-style: italic;
}

.loading, .error {
  text-align: center;
  padding: 2rem;
}

.error {
  color: #dc3545;
}
```

---

## Step 11: ルーティングの更新

**src/App.jsx** を更新：

```jsx
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import { AuthProvider } from './contexts/AuthContext';
import Header from './components/Header';
import Home from './pages/Home';
import Login from './pages/Login';
import Signup from './pages/Signup';
import Projects from './pages/Projects';
import ProjectForm from './pages/ProjectForm';
import ProjectDetail from './pages/ProjectDetail';
import ProtectedRoute from './components/ProtectedRoute';
import './App.css';

function App() {
  return (
    <BrowserRouter>
      <AuthProvider>
        <div className="app">
          <Header
            title="TaskFlow"
            subtitle="シンプルなタスク管理アプリ"
          />
          <main className="main">
            <Routes>
              <Route path="/" element={<Home />} />
              <Route path="/login" element={<Login />} />
              <Route path="/signup" element={<Signup />} />

              {/* プロジェクト関連のルート（認証必須） */}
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
          <footer className="footer">
            <p>&copy; 2024 TaskFlow</p>
          </footer>
        </div>
      </AuthProvider>
    </BrowserRouter>
  );
}

export default App;
```

---

## Step 12: ヘッダーにナビゲーション追加

**src/components/Header.jsx** を更新：

```jsx
import { Link } from 'react-router-dom';
import { useAuth } from '../contexts/AuthContext';
import './Header.css';

function Header({ title, subtitle }) {
  const { isAuthenticated, user, logout } = useAuth();

  return (
    <header className="header">
      <div className="header-content">
        <div className="header-title">
          <Link to="/">
            <h1>{title}</h1>
          </Link>
          <p>{subtitle}</p>
        </div>

        <nav className="header-nav">
          {isAuthenticated ? (
            <>
              <Link to="/projects" className="nav-link">
                プロジェクト
              </Link>
              <span className="user-name">{user.name}</span>
              <button onClick={logout} className="nav-btn-logout">
                ログアウト
              </button>
            </>
          ) : (
            <>
              <Link to="/login" className="nav-link">
                ログイン
              </Link>
              <Link to="/signup" className="nav-btn">
                新規登録
              </Link>
            </>
          )}
        </nav>
      </div>
    </header>
  );
}

export default Header;
```

**src/components/Header.css** に追加：

```css
.nav-btn-logout {
  background-color: transparent;
  color: white;
  padding: 0.5rem 1rem;
  border: 1px solid white;
  border-radius: 4px;
  cursor: pointer;
  font-size: 0.875rem;
}

.nav-btn-logout:hover {
  background-color: rgba(255, 255, 255, 0.1);
}
```

---

## Step 13: 動作確認

1. 両方のサーバーを起動
2. ログインする
3. ヘッダーの「プロジェクト」をクリック
4. 「新規作成」からプロジェクトを作成
5. 編集・削除が動作することを確認

---

## Step 14: Gitにコミット

```bash
# Rails側
cd ~/taskflow/taskflow-api
git add .
git commit -m "Add Project model and CRUD API"

# React側
cd ~/taskflow/taskflow-frontend
git add .
git commit -m "Add Project CRUD pages"
```

---

## まとめ

このレッスンでは以下を学びました：

- Projectモデルの作成とバリデーション
- RESTful APIエンドポイントの実装
- before_actionによる認証とデータ取得
- Reactでのプロジェクト一覧・詳細・フォーム画面
- CRUD操作の実装パターン

次のレッスンでは、タスク機能を追加してプロジェクトとの関連を実装します。

---

## チャレンジ課題

1. プロジェクトに色を設定できる機能を追加してみましょう

2. プロジェクトを名前で検索する機能を追加してみましょう

3. プロジェクト一覧の並び順（名前順、作成日順）を切り替えられるようにしてみましょう

---

## 次のレッスン

[Lesson 8: タスク機能（リレーションシップ）](./lesson-08.md)
