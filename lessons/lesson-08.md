# Lesson 8: タスク機能（リレーションシップ）

## このレッスンで学ぶこと

- Taskモデルの作成とリレーションシップ
- ネストしたルーティング
- enumによるステータス管理
- 親子関係のあるデータの扱い方
- 締め切り日の管理

## 前提条件

- Lesson 7が完了していること
- プロジェクト機能が正常に動作していること

---

## Step 1: リレーションシップの設計

タスクはプロジェクトに属します：

```
User
  └── Project (has_many)
        └── Task (has_many)
```

1つのプロジェクトに複数のタスクが含まれる、一対多の関係です。

---

## Step 2: Taskモデルの作成（Rails側）

```bash
cd ~/taskflow/taskflow-api
rails generate model Task title:string description:text status:integer due_date:date project:references
```

**db/migrate/xxxx_create_tasks.rb** を編集：

```ruby
class CreateTasks < ActiveRecord::Migration[7.1]
  def change
    create_table :tasks do |t|
      t.string :title, null: false
      t.text :description
      t.integer :status, default: 0, null: false
      t.date :due_date
      t.references :project, null: false, foreign_key: true

      t.timestamps
    end

    add_index :tasks, [:project_id, :status]
  end
end
```

マイグレーション実行：

```bash
rails db:migrate
```

---

## Step 3: モデルの設定

**app/models/task.rb**
```ruby
class Task < ApplicationRecord
  belongs_to :project

  enum status: {
    pending: 0,    # 未着手
    in_progress: 1, # 進行中
    completed: 2   # 完了
  }

  validates :title, presence: true, length: { maximum: 200 }
  validates :description, length: { maximum: 1000 }
  validates :status, presence: true

  scope :ordered, -> { order(due_date: :asc, created_at: :desc) }
end
```

**app/models/project.rb** にアソシエーションを追加：

```ruby
class Project < ApplicationRecord
  belongs_to :user
  has_many :tasks, dependent: :destroy  # 追加

  validates :name, presence: true, length: { maximum: 100 }
  validates :description, length: { maximum: 500 }
end
```

### enumの説明

`enum`はRailsの機能で、整数値を名前付きの定数として扱えます：

```ruby
task = Task.new(status: :pending)
task.pending?      # => true
task.in_progress!  # ステータスを変更
task.status        # => "in_progress"
```

---

## Step 4: Tasksコントローラーの作成

```bash
rails generate controller Api::V1::Tasks
```

**app/controllers/api/v1/tasks_controller.rb**
```ruby
module Api
  module V1
    class TasksController < ApplicationController
      before_action :authenticate_user!
      before_action :set_project
      before_action :set_task, only: [:show, :update, :destroy]

      # GET /api/v1/projects/:project_id/tasks
      def index
        tasks = @project.tasks.ordered
        render json: { tasks: tasks }
      end

      # GET /api/v1/projects/:project_id/tasks/:id
      def show
        render json: { task: @task }
      end

      # POST /api/v1/projects/:project_id/tasks
      def create
        task = @project.tasks.build(task_params)

        if task.save
          render json: { task: task }, status: :created
        else
          render json: { errors: task.errors.full_messages }, status: :unprocessable_entity
        end
      end

      # PATCH /api/v1/projects/:project_id/tasks/:id
      def update
        if @task.update(task_params)
          render json: { task: @task }
        else
          render json: { errors: @task.errors.full_messages }, status: :unprocessable_entity
        end
      end

      # DELETE /api/v1/projects/:project_id/tasks/:id
      def destroy
        @task.destroy
        render json: { message: 'タスクを削除しました' }
      end

      private

      def set_project
        @project = current_user.projects.find(params[:project_id])
      end

      def set_task
        @task = @project.tasks.find(params[:id])
      end

      def task_params
        params.require(:task).permit(:title, :description, :status, :due_date)
      end
    end
  end
end
```

---

## Step 5: ネストしたルーティング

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

      resources :projects do
        resources :tasks
      end
    end
  end
end
```

ルーティング確認：

```bash
rails routes | grep tasks
```

```
api_v1_project_tasks     GET    /api/v1/projects/:project_id/tasks(.:format)
                         POST   /api/v1/projects/:project_id/tasks(.:format)
api_v1_project_task      GET    /api/v1/projects/:project_id/tasks/:id(.:format)
                         PATCH  /api/v1/projects/:project_id/tasks/:id(.:format)
                         DELETE /api/v1/projects/:project_id/tasks/:id(.:format)
```

URLに`project_id`が含まれることで、どのプロジェクトのタスクかが明確になります。

---

## Step 6: プロジェクト詳細にタスク数を追加

**app/controllers/api/v1/projects_controller.rb** の `index` と `show` を更新：

```ruby
# indexメソッド
def index
  projects = current_user.projects.order(created_at: :desc)
  render json: {
    projects: projects.map { |p| project_with_task_count(p) }
  }
end

# showメソッド
def show
  render json: { project: project_with_task_count(@project) }
end

private

def project_with_task_count(project)
  {
    id: project.id,
    name: project.name,
    description: project.description,
    task_count: project.tasks.count,
    completed_task_count: project.tasks.completed.count,
    created_at: project.created_at,
    updated_at: project.updated_at
  }
end
```

---

## Step 7: タスクサービスの作成（React側）

**src/services/taskService.js** (新規作成)
```javascript
import api from './api';

export const getTasks = async (projectId) => {
  const response = await api.get(`/api/v1/projects/${projectId}/tasks`);
  return response.data;
};

export const getTask = async (projectId, taskId) => {
  const response = await api.get(`/api/v1/projects/${projectId}/tasks/${taskId}`);
  return response.data;
};

export const createTask = async (projectId, taskData) => {
  const response = await api.post(`/api/v1/projects/${projectId}/tasks`, {
    task: taskData,
  });
  return response.data;
};

export const updateTask = async (projectId, taskId, taskData) => {
  const response = await api.patch(`/api/v1/projects/${projectId}/tasks/${taskId}`, {
    task: taskData,
  });
  return response.data;
};

export const deleteTask = async (projectId, taskId) => {
  const response = await api.delete(`/api/v1/projects/${projectId}/tasks/${taskId}`);
  return response.data;
};
```

---

## Step 8: タスク一覧コンポーネント

**src/components/TaskList.jsx** (新規作成)
```jsx
import { useState } from 'react';
import { updateTask, deleteTask } from '../services/taskService';
import './TaskList.css';

const STATUS_LABELS = {
  pending: '未着手',
  in_progress: '進行中',
  completed: '完了',
};

const STATUS_COLORS = {
  pending: '#6c757d',
  in_progress: '#007bff',
  completed: '#28a745',
};

function TaskList({ projectId, tasks, onTaskUpdated, onTaskDeleted, onEditTask }) {
  const [updating, setUpdating] = useState(null);

  const handleStatusChange = async (task, newStatus) => {
    setUpdating(task.id);
    try {
      const data = await updateTask(projectId, task.id, { status: newStatus });
      onTaskUpdated(data.task);
    } catch (err) {
      alert('ステータスの更新に失敗しました');
    } finally {
      setUpdating(null);
    }
  };

  const handleDelete = async (task) => {
    if (!window.confirm(`「${task.title}」を削除しますか？`)) {
      return;
    }

    try {
      await deleteTask(projectId, task.id);
      onTaskDeleted(task.id);
    } catch (err) {
      alert('削除に失敗しました');
    }
  };

  const formatDate = (dateString) => {
    if (!dateString) return null;
    const date = new Date(dateString);
    return date.toLocaleDateString('ja-JP');
  };

  const isOverdue = (dateString) => {
    if (!dateString) return false;
    const today = new Date();
    today.setHours(0, 0, 0, 0);
    return new Date(dateString) < today;
  };

  if (tasks.length === 0) {
    return (
      <div className="task-list-empty">
        <p>タスクがありません</p>
      </div>
    );
  }

  return (
    <div className="task-list">
      {tasks.map((task) => (
        <div
          key={task.id}
          className={`task-item ${task.status}`}
        >
          <div className="task-main">
            <div className="task-header">
              <span
                className="task-status"
                style={{ backgroundColor: STATUS_COLORS[task.status] }}
              >
                {STATUS_LABELS[task.status]}
              </span>
              <h3 className={task.status === 'completed' ? 'completed' : ''}>
                {task.title}
              </h3>
            </div>

            {task.description && (
              <p className="task-description">{task.description}</p>
            )}

            {task.due_date && (
              <p className={`task-due-date ${isOverdue(task.due_date) && task.status !== 'completed' ? 'overdue' : ''}`}>
                締切: {formatDate(task.due_date)}
                {isOverdue(task.due_date) && task.status !== 'completed' && ' (期限切れ)'}
              </p>
            )}
          </div>

          <div className="task-actions">
            <select
              value={task.status}
              onChange={(e) => handleStatusChange(task, e.target.value)}
              disabled={updating === task.id}
              className="status-select"
            >
              <option value="pending">未着手</option>
              <option value="in_progress">進行中</option>
              <option value="completed">完了</option>
            </select>

            <button
              onClick={() => onEditTask(task)}
              className="btn btn-sm"
            >
              編集
            </button>

            <button
              onClick={() => handleDelete(task)}
              className="btn btn-sm btn-danger"
            >
              削除
            </button>
          </div>
        </div>
      ))}
    </div>
  );
}

export default TaskList;
```

**src/components/TaskList.css** (新規作成)
```css
.task-list {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.task-list-empty {
  text-align: center;
  padding: 2rem;
  color: #666;
}

.task-item {
  background: #f8f9fa;
  border-radius: 8px;
  padding: 1rem;
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 1rem;
}

.task-item.completed {
  opacity: 0.7;
}

.task-main {
  flex: 1;
}

.task-header {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  margin-bottom: 0.5rem;
}

.task-status {
  font-size: 0.75rem;
  color: white;
  padding: 0.25rem 0.5rem;
  border-radius: 4px;
  white-space: nowrap;
}

.task-item h3 {
  margin: 0;
  font-size: 1rem;
  color: #333;
}

.task-item h3.completed {
  text-decoration: line-through;
  color: #999;
}

.task-description {
  margin: 0.5rem 0;
  color: #666;
  font-size: 0.875rem;
}

.task-due-date {
  margin: 0.5rem 0 0;
  font-size: 0.8rem;
  color: #666;
}

.task-due-date.overdue {
  color: #dc3545;
  font-weight: 500;
}

.task-actions {
  display: flex;
  gap: 0.5rem;
  align-items: center;
  flex-shrink: 0;
}

.status-select {
  padding: 0.375rem 0.5rem;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 0.8rem;
}
```

---

## Step 9: タスク作成・編集モーダル

**src/components/TaskModal.jsx** (新規作成)
```jsx
import { useState, useEffect } from 'react';
import { createTask, updateTask } from '../services/taskService';
import './TaskModal.css';

function TaskModal({ projectId, task, onClose, onSaved }) {
  const isEditing = !!task;
  const [formData, setFormData] = useState({
    title: '',
    description: '',
    status: 'pending',
    due_date: '',
  });
  const [errors, setErrors] = useState([]);
  const [loading, setLoading] = useState(false);

  useEffect(() => {
    if (task) {
      setFormData({
        title: task.title,
        description: task.description || '',
        status: task.status,
        due_date: task.due_date || '',
      });
    }
  }, [task]);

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
      let data;
      if (isEditing) {
        data = await updateTask(projectId, task.id, formData);
      } else {
        data = await createTask(projectId, formData);
      }
      onSaved(data.task, isEditing);
      onClose();
    } catch (err) {
      setErrors(err.response?.data?.errors || ['保存に失敗しました']);
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="modal-overlay" onClick={onClose}>
      <div className="modal-content" onClick={(e) => e.stopPropagation()}>
        <div className="modal-header">
          <h2>{isEditing ? 'タスクを編集' : '新規タスク'}</h2>
          <button onClick={onClose} className="modal-close">&times;</button>
        </div>

        {errors.length > 0 && (
          <div className="error-message">
            <ul>
              {errors.map((error, index) => (
                <li key={index}>{error}</li>
              ))}
            </ul>
          </div>
        )}

        <form onSubmit={handleSubmit}>
          <div className="form-group">
            <label htmlFor="title">タイトル *</label>
            <input
              type="text"
              id="title"
              name="title"
              value={formData.title}
              onChange={handleChange}
              required
              maxLength={200}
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
              rows={3}
              maxLength={1000}
              disabled={loading}
            />
          </div>

          <div className="form-row">
            <div className="form-group">
              <label htmlFor="status">ステータス</label>
              <select
                id="status"
                name="status"
                value={formData.status}
                onChange={handleChange}
                disabled={loading}
              >
                <option value="pending">未着手</option>
                <option value="in_progress">進行中</option>
                <option value="completed">完了</option>
              </select>
            </div>

            <div className="form-group">
              <label htmlFor="due_date">締切日</label>
              <input
                type="date"
                id="due_date"
                name="due_date"
                value={formData.due_date}
                onChange={handleChange}
                disabled={loading}
              />
            </div>
          </div>

          <div className="modal-actions">
            <button
              type="button"
              onClick={onClose}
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
    </div>
  );
}

export default TaskModal;
```

**src/components/TaskModal.css** (新規作成)
```css
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
}

.modal-content {
  background: white;
  border-radius: 8px;
  width: 100%;
  max-width: 500px;
  max-height: 90vh;
  overflow-y: auto;
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 1.5rem;
  border-bottom: 1px solid #eee;
}

.modal-header h2 {
  margin: 0;
  font-size: 1.25rem;
}

.modal-close {
  background: none;
  border: none;
  font-size: 1.5rem;
  cursor: pointer;
  color: #666;
}

.modal-content form {
  padding: 1.5rem;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
}

.form-group {
  margin-bottom: 1rem;
}

.form-group label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: 500;
}

.form-group input,
.form-group textarea,
.form-group select {
  width: 100%;
  padding: 0.5rem;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 1rem;
  font-family: inherit;
}

.modal-actions {
  display: flex;
  gap: 1rem;
  justify-content: flex-end;
  margin-top: 1.5rem;
}

.error-message {
  background-color: #fee;
  border: 1px solid #fcc;
  color: #c00;
  padding: 1rem;
  margin: 0 1.5rem;
  border-radius: 4px;
}

.error-message ul {
  margin: 0;
  padding-left: 1.25rem;
}
```

---

## Step 10: プロジェクト詳細ページにタスク機能を追加

**src/pages/ProjectDetail.jsx** を更新：

```jsx
import { useState, useEffect } from 'react';
import { useParams, useNavigate, Link } from 'react-router-dom';
import { getProject, deleteProject } from '../services/projectService';
import { getTasks } from '../services/taskService';
import TaskList from '../components/TaskList';
import TaskModal from '../components/TaskModal';
import './ProjectDetail.css';

function ProjectDetail() {
  const { id } = useParams();
  const navigate = useNavigate();
  const [project, setProject] = useState(null);
  const [tasks, setTasks] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);
  const [showTaskModal, setShowTaskModal] = useState(false);
  const [editingTask, setEditingTask] = useState(null);

  useEffect(() => {
    fetchData();
  }, [id]);

  const fetchData = async () => {
    try {
      const [projectData, tasksData] = await Promise.all([
        getProject(id),
        getTasks(id),
      ]);
      setProject(projectData.project);
      setTasks(tasksData.tasks);
    } catch (err) {
      setError('データの取得に失敗しました');
    } finally {
      setLoading(false);
    }
  };

  const handleDeleteProject = async () => {
    if (!window.confirm('このプロジェクトを削除しますか？関連するすべてのタスクも削除されます。')) {
      return;
    }

    try {
      await deleteProject(id);
      navigate('/projects');
    } catch (err) {
      alert('削除に失敗しました');
    }
  };

  const handleTaskSaved = (savedTask, isEditing) => {
    if (isEditing) {
      setTasks(tasks.map((t) => (t.id === savedTask.id ? savedTask : t)));
    } else {
      setTasks([savedTask, ...tasks]);
    }
  };

  const handleTaskUpdated = (updatedTask) => {
    setTasks(tasks.map((t) => (t.id === updatedTask.id ? updatedTask : t)));
  };

  const handleTaskDeleted = (taskId) => {
    setTasks(tasks.filter((t) => t.id !== taskId));
  };

  const handleEditTask = (task) => {
    setEditingTask(task);
    setShowTaskModal(true);
  };

  const handleCloseModal = () => {
    setShowTaskModal(false);
    setEditingTask(null);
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
        <div className="project-info">
          <h1>{project.name}</h1>
          <p className="project-description">
            {project.description || '説明はありません'}
          </p>
          <div className="project-meta">
            <span>作成日: {new Date(project.created_at).toLocaleDateString('ja-JP')}</span>
            <span>タスク: {tasks.length}件</span>
            <span>完了: {tasks.filter(t => t.status === 'completed').length}件</span>
          </div>
        </div>

        <div className="project-detail-actions">
          <Link to={`/projects/${id}/edit`} className="btn btn-secondary">
            編集
          </Link>
          <button onClick={handleDeleteProject} className="btn btn-danger">
            削除
          </button>
        </div>
      </div>

      <div className="tasks-section">
        <div className="tasks-header">
          <h2>タスク</h2>
          <button
            onClick={() => setShowTaskModal(true)}
            className="btn btn-primary"
          >
            タスクを追加
          </button>
        </div>

        <TaskList
          projectId={id}
          tasks={tasks}
          onTaskUpdated={handleTaskUpdated}
          onTaskDeleted={handleTaskDeleted}
          onEditTask={handleEditTask}
        />
      </div>

      {showTaskModal && (
        <TaskModal
          projectId={id}
          task={editingTask}
          onClose={handleCloseModal}
          onSaved={handleTaskSaved}
        />
      )}
    </div>
  );
}

export default ProjectDetail;
```

**src/pages/ProjectDetail.css** を更新：

```css
.project-detail-page {
  padding: 2rem;
  max-width: 900px;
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
  padding: 1.5rem;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 1rem;
  margin-bottom: 2rem;
}

.project-info {
  flex: 1;
}

.project-info h1 {
  margin: 0 0 0.5rem;
  color: #1a1a2e;
}

.project-description {
  color: #666;
  margin: 0 0 1rem;
}

.project-meta {
  display: flex;
  gap: 1.5rem;
  font-size: 0.875rem;
  color: #888;
}

.project-detail-actions {
  display: flex;
  gap: 0.5rem;
}

.tasks-section {
  background: white;
  border-radius: 8px;
  padding: 1.5rem;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.tasks-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1.5rem;
}

.tasks-header h2 {
  margin: 0;
  color: #1a1a2e;
}

.loading, .error {
  text-align: center;
  padding: 2rem;
}

.error {
  color: #dc3545;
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

.btn-secondary {
  background-color: #6c757d;
  color: white;
}

.btn-danger {
  background-color: #dc3545;
  color: white;
}
```

---

## Step 11: プロジェクト一覧にタスク数を表示

**src/pages/Projects.jsx** のproject-cardを更新：

```jsx
// project-card部分を更新
<div key={project.id} className="project-card">
  <h2>{project.name}</h2>
  <p>{project.description || '説明なし'}</p>
  <div className="project-stats">
    <span>タスク: {project.task_count || 0}件</span>
    <span>完了: {project.completed_task_count || 0}件</span>
  </div>
  <div className="project-actions">
    {/* ... 既存のアクション */}
  </div>
</div>
```

**src/pages/Projects.css** に追加：

```css
.project-stats {
  display: flex;
  gap: 1rem;
  margin-bottom: 1rem;
  font-size: 0.875rem;
  color: #666;
}
```

---

## Step 12: 動作確認

1. プロジェクト詳細ページを開く
2. 「タスクを追加」ボタンでタスク作成
3. ステータスの変更が即座に反映されることを確認
4. 編集・削除が動作することを確認
5. 締切日の期限切れ表示を確認

---

## Step 13: Gitにコミット

```bash
# Rails側
cd ~/taskflow/taskflow-api
git add .
git commit -m "Add Task model with CRUD API"

# React側
cd ~/taskflow/taskflow-frontend
git add .
git commit -m "Add Task CRUD with modal and list"
```

---

## まとめ

このレッスンでは以下を学びました：

- リレーションシップ（belongs_to, has_many）の設定
- enumによるステータス管理
- ネストしたルーティングの実装
- 親子関係のあるデータのCRUD
- モーダルを使ったフォーム表示
- 締切日と期限切れの管理

次のレッスンでは、UIの改善とバリデーションを実装します。

---

## チャレンジ課題

1. タスクをドラッグ＆ドロップでステータス変更できるカンバンボードを実装してみましょう

2. タスクの並び替え（締切日順、作成日順、ステータス順）機能を追加してみましょう

3. 期限が近いタスク（3日以内）を強調表示してみましょう

---

## 次のレッスン

[Lesson 9: UIの改善とバリデーション](./lesson-09.md)
