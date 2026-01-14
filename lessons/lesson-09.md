# Lesson 9: プロジェクト・タスク機能実装

## このレッスンで学ぶこと

- TanStack Query によるデータフェッチング
- 楽観的更新（Optimistic Updates）
- 無限スクロールとページネーション
- フォーム状態管理（React Hook Form + Zod）
- リアルタイム更新の基盤

## なぜ TanStack Query なのか

- **キャッシュ管理**: サーバー状態の自動キャッシュ
- **再フェッチ戦略**: バックグラウンドでのデータ更新
- **楽観的更新**: 高速なUX体験
- **デバウンス・無効化**: 効率的なAPI呼び出し

## 前提条件

- Lesson 8 が完了していること

---

## Step 1: プロジェクト API フック

**src/hooks/useProjects.ts:**
```typescript
import {
  useQuery,
  useMutation,
  useQueryClient,
  useInfiniteQuery,
} from '@tanstack/react-query';
import { apiClient, type ApiResponse } from '@/lib/api/client';
import { useToast } from '@/hooks/useToast';

// 型定義
export interface Project {
  id: number;
  name: string;
  description: string | null;
  status: 'active' | 'archived' | 'deleted';
  ownerId: number;
  owner: {
    id: number;
    name: string;
  };
  tasksCount: number;
  completedTasksCount: number;
  createdAt: string;
  updatedAt: string;
}

export interface CreateProjectInput {
  name: string;
  description?: string;
}

export interface UpdateProjectInput {
  name?: string;
  description?: string;
  status?: 'active' | 'archived';
}

interface ProjectFilters {
  status?: string;
  q?: string;
}

// クエリキー
export const projectKeys = {
  all: ['projects'] as const,
  lists: () => [...projectKeys.all, 'list'] as const,
  list: (filters: ProjectFilters) => [...projectKeys.lists(), filters] as const,
  details: () => [...projectKeys.all, 'detail'] as const,
  detail: (id: number) => [...projectKeys.details(), id] as const,
};

// プロジェクト一覧取得
export function useProjects(
  organizationSlug: string,
  filters: ProjectFilters = {}
) {
  return useQuery({
    queryKey: projectKeys.list(filters),
    queryFn: async () => {
      const params = new URLSearchParams();
      if (filters.status) params.append('status', filters.status);
      if (filters.q) params.append('q', filters.q);

      const response = await apiClient
        .get(`api/v1/organizations/${organizationSlug}/projects?${params}`)
        .json<ApiResponse<Project[]>>();

      return response;
    },
    staleTime: 1000 * 60 * 5, // 5分
  });
}

// 無限スクロール対応
export function useInfiniteProjects(
  organizationSlug: string,
  filters: ProjectFilters = {}
) {
  return useInfiniteQuery({
    queryKey: [...projectKeys.list(filters), 'infinite'],
    queryFn: async ({ pageParam = 1 }) => {
      const params = new URLSearchParams();
      params.append('page', String(pageParam));
      params.append('per_page', '20');
      if (filters.status) params.append('status', filters.status);
      if (filters.q) params.append('q', filters.q);

      const response = await apiClient
        .get(`api/v1/organizations/${organizationSlug}/projects?${params}`)
        .json<ApiResponse<Project[]>>();

      return response;
    },
    getNextPageParam: (lastPage) => {
      if (!lastPage.meta) return undefined;
      const { currentPage, totalPages } = lastPage.meta;
      return currentPage < totalPages ? currentPage + 1 : undefined;
    },
    initialPageParam: 1,
  });
}

// プロジェクト詳細取得
export function useProject(organizationSlug: string, projectId: number) {
  return useQuery({
    queryKey: projectKeys.detail(projectId),
    queryFn: async () => {
      const response = await apiClient
        .get(`api/v1/organizations/${organizationSlug}/projects/${projectId}`)
        .json<{ data: Project }>();

      return response.data;
    },
    enabled: !!projectId,
  });
}

// プロジェクト作成
export function useCreateProject(organizationSlug: string) {
  const queryClient = useQueryClient();
  const { toast } = useToast();

  return useMutation({
    mutationFn: async (input: CreateProjectInput) => {
      const response = await apiClient
        .post(`api/v1/organizations/${organizationSlug}/projects`, {
          json: { project: input },
        })
        .json<{ data: Project }>();

      return response.data;
    },
    onSuccess: (newProject) => {
      // キャッシュに追加
      queryClient.setQueryData<ApiResponse<Project[]>>(
        projectKeys.lists(),
        (old) => {
          if (!old) return { data: [newProject] };
          return { ...old, data: [newProject, ...old.data] };
        }
      );

      toast({
        title: 'プロジェクトを作成しました',
        variant: 'success',
      });
    },
    onError: () => {
      toast({
        title: 'プロジェクトの作成に失敗しました',
        variant: 'error',
      });
    },
  });
}

// プロジェクト更新（楽観的更新）
export function useUpdateProject(organizationSlug: string) {
  const queryClient = useQueryClient();
  const { toast } = useToast();

  return useMutation({
    mutationFn: async ({
      id,
      ...input
    }: UpdateProjectInput & { id: number }) => {
      const response = await apiClient
        .patch(`api/v1/organizations/${organizationSlug}/projects/${id}`, {
          json: { project: input },
        })
        .json<{ data: Project }>();

      return response.data;
    },
    // 楽観的更新
    onMutate: async (variables) => {
      await queryClient.cancelQueries({
        queryKey: projectKeys.detail(variables.id),
      });

      const previousProject = queryClient.getQueryData<Project>(
        projectKeys.detail(variables.id)
      );

      // 楽観的にキャッシュを更新
      queryClient.setQueryData<Project>(
        projectKeys.detail(variables.id),
        (old) => (old ? { ...old, ...variables } : old)
      );

      return { previousProject };
    },
    onError: (err, variables, context) => {
      // エラー時はロールバック
      if (context?.previousProject) {
        queryClient.setQueryData(
          projectKeys.detail(variables.id),
          context.previousProject
        );
      }

      toast({
        title: '更新に失敗しました',
        variant: 'error',
      });
    },
    onSettled: (data, error, variables) => {
      // 完了後に再フェッチ
      queryClient.invalidateQueries({
        queryKey: projectKeys.detail(variables.id),
      });
      queryClient.invalidateQueries({
        queryKey: projectKeys.lists(),
      });
    },
  });
}

// プロジェクト削除
export function useDeleteProject(organizationSlug: string) {
  const queryClient = useQueryClient();
  const { toast } = useToast();

  return useMutation({
    mutationFn: async (id: number) => {
      await apiClient.delete(
        `api/v1/organizations/${organizationSlug}/projects/${id}`
      );
    },
    onMutate: async (id) => {
      await queryClient.cancelQueries({ queryKey: projectKeys.lists() });

      const previousProjects = queryClient.getQueryData<ApiResponse<Project[]>>(
        projectKeys.lists()
      );

      // 楽観的に削除
      queryClient.setQueryData<ApiResponse<Project[]>>(
        projectKeys.lists(),
        (old) => {
          if (!old) return old;
          return {
            ...old,
            data: old.data.filter((p) => p.id !== id),
          };
        }
      );

      return { previousProjects };
    },
    onError: (err, id, context) => {
      if (context?.previousProjects) {
        queryClient.setQueryData(projectKeys.lists(), context.previousProjects);
      }

      toast({
        title: '削除に失敗しました',
        variant: 'error',
      });
    },
    onSuccess: () => {
      toast({
        title: 'プロジェクトを削除しました',
        variant: 'success',
      });
    },
  });
}
```

---

## Step 2: タスク API フック

**src/hooks/useTasks.ts:**
```typescript
import {
  useQuery,
  useMutation,
  useQueryClient,
} from '@tanstack/react-query';
import { apiClient, type ApiResponse } from '@/lib/api/client';
import { useToast } from '@/hooks/useToast';
import { projectKeys } from './useProjects';

export interface Task {
  id: number;
  title: string;
  description: string | null;
  status: 'pending' | 'in_progress' | 'completed';
  priority: 'low' | 'medium' | 'high' | 'urgent';
  dueDate: string | null;
  projectId: number;
  assigneeId: number | null;
  assignee: {
    id: number;
    name: string;
  } | null;
  createdById: number;
  createdAt: string;
  updatedAt: string;
}

export interface CreateTaskInput {
  title: string;
  description?: string;
  priority?: Task['priority'];
  dueDate?: string;
  assigneeId?: number;
}

export interface UpdateTaskInput {
  title?: string;
  description?: string;
  status?: Task['status'];
  priority?: Task['priority'];
  dueDate?: string;
  assigneeId?: number | null;
}

interface TaskFilters {
  status?: string;
  priority?: string;
  assigneeId?: number;
}

// クエリキー
export const taskKeys = {
  all: ['tasks'] as const,
  lists: () => [...taskKeys.all, 'list'] as const,
  list: (projectId: number, filters?: TaskFilters) =>
    [...taskKeys.lists(), projectId, filters] as const,
  details: () => [...taskKeys.all, 'detail'] as const,
  detail: (id: number) => [...taskKeys.details(), id] as const,
};

// タスク一覧取得
export function useTasks(
  organizationSlug: string,
  projectId: number,
  filters: TaskFilters = {}
) {
  return useQuery({
    queryKey: taskKeys.list(projectId, filters),
    queryFn: async () => {
      const params = new URLSearchParams();
      if (filters.status) params.append('status', filters.status);
      if (filters.priority) params.append('priority', filters.priority);
      if (filters.assigneeId)
        params.append('assignee_id', String(filters.assigneeId));

      const response = await apiClient
        .get(
          `api/v1/organizations/${organizationSlug}/projects/${projectId}/tasks?${params}`
        )
        .json<ApiResponse<Task[]>>();

      return response;
    },
    enabled: !!projectId,
  });
}

// タスク作成
export function useCreateTask(organizationSlug: string, projectId: number) {
  const queryClient = useQueryClient();
  const { toast } = useToast();

  return useMutation({
    mutationFn: async (input: CreateTaskInput) => {
      const response = await apiClient
        .post(
          `api/v1/organizations/${organizationSlug}/projects/${projectId}/tasks`,
          { json: { task: input } }
        )
        .json<{ data: Task }>();

      return response.data;
    },
    onSuccess: (newTask) => {
      // タスク一覧を更新
      queryClient.setQueryData<ApiResponse<Task[]>>(
        taskKeys.list(projectId),
        (old) => {
          if (!old) return { data: [newTask] };
          return { ...old, data: [newTask, ...old.data] };
        }
      );

      // プロジェクトのタスク数も更新
      queryClient.invalidateQueries({
        queryKey: projectKeys.detail(projectId),
      });

      toast({
        title: 'タスクを作成しました',
        variant: 'success',
      });
    },
  });
}

// タスク更新
export function useUpdateTask(organizationSlug: string, projectId: number) {
  const queryClient = useQueryClient();
  const { toast } = useToast();

  return useMutation({
    mutationFn: async ({ id, ...input }: UpdateTaskInput & { id: number }) => {
      const response = await apiClient
        .patch(
          `api/v1/organizations/${organizationSlug}/projects/${projectId}/tasks/${id}`,
          { json: { task: input } }
        )
        .json<{ data: Task }>();

      return response.data;
    },
    onMutate: async (variables) => {
      await queryClient.cancelQueries({
        queryKey: taskKeys.list(projectId),
      });

      const previousTasks = queryClient.getQueryData<ApiResponse<Task[]>>(
        taskKeys.list(projectId)
      );

      // 楽観的更新
      queryClient.setQueryData<ApiResponse<Task[]>>(
        taskKeys.list(projectId),
        (old) => {
          if (!old) return old;
          return {
            ...old,
            data: old.data.map((task) =>
              task.id === variables.id ? { ...task, ...variables } : task
            ),
          };
        }
      );

      return { previousTasks };
    },
    onError: (err, variables, context) => {
      if (context?.previousTasks) {
        queryClient.setQueryData(
          taskKeys.list(projectId),
          context.previousTasks
        );
      }

      toast({
        title: '更新に失敗しました',
        variant: 'error',
      });
    },
    onSettled: () => {
      queryClient.invalidateQueries({ queryKey: taskKeys.list(projectId) });
    },
  });
}

// ステータス変更（ドラッグ＆ドロップ用）
export function useChangeTaskStatus(
  organizationSlug: string,
  projectId: number
) {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: async ({
      id,
      status,
    }: {
      id: number;
      status: Task['status'];
    }) => {
      const response = await apiClient
        .patch(
          `api/v1/organizations/${organizationSlug}/projects/${projectId}/tasks/${id}/change_status`,
          { json: { status } }
        )
        .json<{ data: Task }>();

      return response.data;
    },
    onMutate: async ({ id, status }) => {
      await queryClient.cancelQueries({
        queryKey: taskKeys.list(projectId),
      });

      const previousTasks = queryClient.getQueryData<ApiResponse<Task[]>>(
        taskKeys.list(projectId)
      );

      queryClient.setQueryData<ApiResponse<Task[]>>(
        taskKeys.list(projectId),
        (old) => {
          if (!old) return old;
          return {
            ...old,
            data: old.data.map((task) =>
              task.id === id ? { ...task, status } : task
            ),
          };
        }
      );

      return { previousTasks };
    },
    onError: (err, variables, context) => {
      if (context?.previousTasks) {
        queryClient.setQueryData(
          taskKeys.list(projectId),
          context.previousTasks
        );
      }
    },
    onSettled: () => {
      queryClient.invalidateQueries({ queryKey: taskKeys.list(projectId) });
      queryClient.invalidateQueries({
        queryKey: projectKeys.detail(projectId),
      });
    },
  });
}

// タスク削除
export function useDeleteTask(organizationSlug: string, projectId: number) {
  const queryClient = useQueryClient();
  const { toast } = useToast();

  return useMutation({
    mutationFn: async (id: number) => {
      await apiClient.delete(
        `api/v1/organizations/${organizationSlug}/projects/${projectId}/tasks/${id}`
      );
    },
    onMutate: async (id) => {
      await queryClient.cancelQueries({
        queryKey: taskKeys.list(projectId),
      });

      const previousTasks = queryClient.getQueryData<ApiResponse<Task[]>>(
        taskKeys.list(projectId)
      );

      queryClient.setQueryData<ApiResponse<Task[]>>(
        taskKeys.list(projectId),
        (old) => {
          if (!old) return old;
          return {
            ...old,
            data: old.data.filter((task) => task.id !== id),
          };
        }
      );

      return { previousTasks };
    },
    onError: (err, id, context) => {
      if (context?.previousTasks) {
        queryClient.setQueryData(
          taskKeys.list(projectId),
          context.previousTasks
        );
      }

      toast({
        title: '削除に失敗しました',
        variant: 'error',
      });
    },
    onSuccess: () => {
      queryClient.invalidateQueries({
        queryKey: projectKeys.detail(projectId),
      });

      toast({
        title: 'タスクを削除しました',
        variant: 'success',
      });
    },
  });
}
```

---

## Step 3: プロジェクト作成フォーム

**src/components/projects/ProjectForm.tsx:**
```typescript
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';
import { useCreateProject, useUpdateProject } from '@/hooks/useProjects';
import { Button } from '@/components/ui/Button';
import { Input } from '@/components/ui/Input';
import { Textarea } from '@/components/ui/Textarea';
import { Dialog, DialogContent, DialogHeader, DialogTitle } from '@/components/ui/Dialog';

const projectSchema = z.object({
  name: z
    .string()
    .min(1, '名前を入力してください')
    .max(100, '100文字以内で入力してください'),
  description: z.string().max(1000, '1000文字以内で入力してください').optional(),
});

type ProjectFormData = z.infer<typeof projectSchema>;

interface ProjectFormProps {
  organizationSlug: string;
  project?: {
    id: number;
    name: string;
    description: string | null;
  };
  isOpen: boolean;
  onClose: () => void;
}

export function ProjectForm({
  organizationSlug,
  project,
  isOpen,
  onClose,
}: ProjectFormProps) {
  const isEditing = !!project;

  const createMutation = useCreateProject(organizationSlug);
  const updateMutation = useUpdateProject(organizationSlug);

  const {
    register,
    handleSubmit,
    reset,
    formState: { errors, isSubmitting },
  } = useForm<ProjectFormData>({
    resolver: zodResolver(projectSchema),
    defaultValues: {
      name: project?.name ?? '',
      description: project?.description ?? '',
    },
  });

  const onSubmit = async (data: ProjectFormData) => {
    try {
      if (isEditing) {
        await updateMutation.mutateAsync({ id: project.id, ...data });
      } else {
        await createMutation.mutateAsync(data);
      }
      reset();
      onClose();
    } catch {
      // エラーは useMutation で処理
    }
  };

  const handleClose = () => {
    reset();
    onClose();
  };

  return (
    <Dialog open={isOpen} onOpenChange={handleClose}>
      <DialogContent>
        <DialogHeader>
          <DialogTitle>
            {isEditing ? 'プロジェクトを編集' : '新規プロジェクト'}
          </DialogTitle>
        </DialogHeader>

        <form onSubmit={handleSubmit(onSubmit)} className="space-y-4">
          <Input
            label="プロジェクト名"
            {...register('name')}
            error={errors.name?.message}
            disabled={isSubmitting}
          />

          <Textarea
            label="説明"
            {...register('description')}
            error={errors.description?.message}
            disabled={isSubmitting}
            rows={4}
          />

          <div className="flex justify-end gap-3">
            <Button
              type="button"
              variant="outline"
              onClick={handleClose}
              disabled={isSubmitting}
            >
              キャンセル
            </Button>
            <Button type="submit" isLoading={isSubmitting}>
              {isEditing ? '更新' : '作成'}
            </Button>
          </div>
        </form>
      </DialogContent>
    </Dialog>
  );
}
```

---

## Step 4: プロジェクト一覧ページ

**src/pages/projects/ProjectsPage.tsx:**
```typescript
import { useState, useMemo } from 'react';
import { Link } from 'react-router-dom';
import { useDebounce } from '@/hooks/useDebounce';
import { useProjects, useDeleteProject } from '@/hooks/useProjects';
import { useOrganization } from '@/hooks/useOrganization';
import { ProjectForm } from '@/components/projects/ProjectForm';
import { Can } from '@/components/auth/Can';
import { Button } from '@/components/ui/Button';
import { Input } from '@/components/ui/Input';
import { Select } from '@/components/ui/Select';
import { Card } from '@/components/ui/Card';
import { Badge } from '@/components/ui/Badge';
import { ConfirmDialog } from '@/components/ui/ConfirmDialog';
import { LoadingSpinner } from '@/components/ui/LoadingSpinner';
import { EmptyState } from '@/components/ui/EmptyState';
import { FolderIcon, PlusIcon, SearchIcon } from 'lucide-react';

export function ProjectsPage() {
  const { organization } = useOrganization();
  const [search, setSearch] = useState('');
  const [status, setStatus] = useState<string>('');
  const [isFormOpen, setIsFormOpen] = useState(false);
  const [deleteTarget, setDeleteTarget] = useState<number | null>(null);

  const debouncedSearch = useDebounce(search, 300);

  const filters = useMemo(
    () => ({
      q: debouncedSearch || undefined,
      status: status || undefined,
    }),
    [debouncedSearch, status]
  );

  const { data, isLoading } = useProjects(organization?.slug ?? '', filters);
  const deleteMutation = useDeleteProject(organization?.slug ?? '');

  const handleDelete = async () => {
    if (deleteTarget) {
      await deleteMutation.mutateAsync(deleteTarget);
      setDeleteTarget(null);
    }
  };

  if (isLoading) {
    return (
      <div className="flex justify-center py-12">
        <LoadingSpinner size="lg" />
      </div>
    );
  }

  const projects = data?.data ?? [];

  return (
    <div className="container mx-auto py-8">
      {/* ヘッダー */}
      <div className="flex justify-between items-center mb-8">
        <div>
          <h1 className="text-3xl font-bold text-gray-900">プロジェクト</h1>
          <p className="text-gray-500 mt-1">
            {projects.length}件のプロジェクト
          </p>
        </div>

        <Can perform="create" on="project">
          <Button onClick={() => setIsFormOpen(true)}>
            <PlusIcon className="w-4 h-4 mr-2" />
            新規作成
          </Button>
        </Can>
      </div>

      {/* フィルター */}
      <div className="flex gap-4 mb-6">
        <div className="flex-1 relative">
          <SearchIcon className="absolute left-3 top-1/2 -translate-y-1/2 w-4 h-4 text-gray-400" />
          <Input
            placeholder="プロジェクトを検索..."
            value={search}
            onChange={(e) => setSearch(e.target.value)}
            className="pl-10"
          />
        </div>

        <Select
          value={status}
          onChange={(e) => setStatus(e.target.value)}
          className="w-40"
        >
          <option value="">すべて</option>
          <option value="active">アクティブ</option>
          <option value="archived">アーカイブ済み</option>
        </Select>
      </div>

      {/* プロジェクト一覧 */}
      {projects.length === 0 ? (
        <EmptyState
          icon={FolderIcon}
          title="プロジェクトがありません"
          description="新しいプロジェクトを作成して始めましょう"
          action={
            <Can perform="create" on="project">
              <Button onClick={() => setIsFormOpen(true)}>
                <PlusIcon className="w-4 h-4 mr-2" />
                プロジェクトを作成
              </Button>
            </Can>
          }
        />
      ) : (
        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
          {projects.map((project) => (
            <Card key={project.id} className="hover:shadow-lg transition-shadow">
              <Link to={`/projects/${project.id}`} className="block p-6">
                <div className="flex justify-between items-start mb-4">
                  <h3 className="text-lg font-semibold text-gray-900 truncate">
                    {project.name}
                  </h3>
                  <Badge
                    variant={
                      project.status === 'active' ? 'success' : 'secondary'
                    }
                  >
                    {project.status === 'active' ? 'アクティブ' : 'アーカイブ'}
                  </Badge>
                </div>

                <p className="text-gray-600 text-sm line-clamp-2 mb-4">
                  {project.description || '説明なし'}
                </p>

                <div className="flex justify-between items-center text-sm text-gray-500">
                  <div className="flex gap-4">
                    <span>タスク: {project.tasksCount}</span>
                    <span>完了: {project.completedTasksCount}</span>
                  </div>
                  <span>{project.owner.name}</span>
                </div>
              </Link>

              <Can perform="delete" on="project">
                <div className="border-t px-6 py-3">
                  <Button
                    variant="ghost"
                    size="sm"
                    className="text-red-600 hover:text-red-700"
                    onClick={(e) => {
                      e.preventDefault();
                      setDeleteTarget(project.id);
                    }}
                  >
                    削除
                  </Button>
                </div>
              </Can>
            </Card>
          ))}
        </div>
      )}

      {/* プロジェクト作成ダイアログ */}
      <ProjectForm
        organizationSlug={organization?.slug ?? ''}
        isOpen={isFormOpen}
        onClose={() => setIsFormOpen(false)}
      />

      {/* 削除確認ダイアログ */}
      <ConfirmDialog
        isOpen={deleteTarget !== null}
        onClose={() => setDeleteTarget(null)}
        onConfirm={handleDelete}
        title="プロジェクトを削除"
        description="このプロジェクトを削除しますか？この操作は取り消せません。"
        confirmLabel="削除"
        variant="danger"
        isLoading={deleteMutation.isPending}
      />
    </div>
  );
}
```

---

## Step 5: タスクボード（カンバン）

**src/components/tasks/TaskBoard.tsx:**
```typescript
import { useMemo } from 'react';
import {
  DndContext,
  DragEndEvent,
  DragOverlay,
  DragStartEvent,
  closestCenter,
} from '@dnd-kit/core';
import { useTasks, useChangeTaskStatus, type Task } from '@/hooks/useTasks';
import { TaskColumn } from './TaskColumn';
import { TaskCard } from './TaskCard';
import { LoadingSpinner } from '@/components/ui/LoadingSpinner';

interface TaskBoardProps {
  organizationSlug: string;
  projectId: number;
}

const COLUMNS: { id: Task['status']; title: string }[] = [
  { id: 'pending', title: '未着手' },
  { id: 'in_progress', title: '進行中' },
  { id: 'completed', title: '完了' },
];

export function TaskBoard({ organizationSlug, projectId }: TaskBoardProps) {
  const { data, isLoading } = useTasks(organizationSlug, projectId);
  const changeStatusMutation = useChangeTaskStatus(organizationSlug, projectId);

  const [activeTask, setActiveTask] = useState<Task | null>(null);

  const tasksByStatus = useMemo(() => {
    const tasks = data?.data ?? [];
    return COLUMNS.reduce(
      (acc, column) => {
        acc[column.id] = tasks.filter((task) => task.status === column.id);
        return acc;
      },
      {} as Record<Task['status'], Task[]>
    );
  }, [data]);

  const handleDragStart = (event: DragStartEvent) => {
    const { active } = event;
    const task = data?.data.find((t) => t.id === active.id);
    if (task) {
      setActiveTask(task);
    }
  };

  const handleDragEnd = (event: DragEndEvent) => {
    const { active, over } = event;
    setActiveTask(null);

    if (!over) return;

    const taskId = active.id as number;
    const newStatus = over.id as Task['status'];

    const task = data?.data.find((t) => t.id === taskId);
    if (task && task.status !== newStatus) {
      changeStatusMutation.mutate({ id: taskId, status: newStatus });
    }
  };

  if (isLoading) {
    return (
      <div className="flex justify-center py-12">
        <LoadingSpinner size="lg" />
      </div>
    );
  }

  return (
    <DndContext
      collisionDetection={closestCenter}
      onDragStart={handleDragStart}
      onDragEnd={handleDragEnd}
    >
      <div className="flex gap-6 overflow-x-auto pb-4">
        {COLUMNS.map((column) => (
          <TaskColumn
            key={column.id}
            id={column.id}
            title={column.title}
            tasks={tasksByStatus[column.id]}
            organizationSlug={organizationSlug}
            projectId={projectId}
          />
        ))}
      </div>

      <DragOverlay>
        {activeTask && <TaskCard task={activeTask} isDragging />}
      </DragOverlay>
    </DndContext>
  );
}
```

---

## Step 6: バックエンド - タスクモデル

**app/models/task.rb:**
```ruby
# frozen_string_literal: true

class Task < ApplicationRecord
  belongs_to :project
  belongs_to :assignee, class_name: "User", optional: true
  belongs_to :created_by, class_name: "User"

  enum :status, {
    pending: 0,
    in_progress: 1,
    completed: 2
  }, prefix: true

  enum :priority, {
    low: 0,
    medium: 1,
    high: 2,
    urgent: 3
  }, prefix: true

  validates :title, presence: true, length: { maximum: 200 }
  validates :description, length: { maximum: 2000 }

  scope :ordered, -> { order(priority: :desc, due_date: :asc, created_at: :desc) }
  scope :overdue, -> { where("due_date < ?", Date.current).where.not(status: :completed) }
  scope :due_soon, ->(days = 3) {
    where(due_date: Date.current..(Date.current + days.days))
      .where.not(status: :completed)
  }

  def overdue?
    due_date.present? && due_date < Date.current && !status_completed?
  end

  def complete!
    update!(status: :completed, completed_at: Time.current)
  end
end
```

---

## まとめ

このレッスンでは以下を実装しました：

- **TanStack Query フック**: プロジェクト・タスクのCRUD
- **楽観的更新**: 高速なUI応答
- **カンバンボード**: ドラッグ＆ドロップでのステータス変更
- **フォームバリデーション**: Zod + React Hook Form
- **無限スクロール**: 大量データの効率的な表示

---

## チャレンジ課題

1. **タスクフィルター**: 担当者、優先度、期限でのフィルタリング機能を追加してください

2. **一括操作**: 複数タスクの一括ステータス変更機能を実装してください

3. **リアルタイム更新**: WebSocket を使用したリアルタイムタスク更新を実装してください

---

## 次のレッスン

[Lesson 10: バリデーションとエラーハンドリング](./lesson-10.md)
