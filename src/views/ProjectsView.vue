<script setup lang="ts">
import { computed, ref } from 'vue'
import type { Project } from '@/types/project'

function formatTime(iso: string) {
  try {
    return new Date(iso).toLocaleString('zh-CN', {
      year: 'numeric',
      month: '2-digit',
      day: '2-digit',
      hour: '2-digit',
      minute: '2-digit',
    })
  } catch {
    return iso
  }
}

function genId() {
  return typeof crypto !== 'undefined' && 'randomUUID' in crypto
    ? crypto.randomUUID()
    : `p-${Date.now()}-${Math.random().toString(16).slice(2)}`
}

const seed: Project[] = [
  {
    id: genId(),
    name: '官网改版',
    createdAt: new Date(Date.now() - 86400000 * 3).toISOString(),
    creator: '张三',
  },
  {
    id: genId(),
    name: '数据中台一期',
    createdAt: new Date(Date.now() - 86400000 * 10).toISOString(),
    creator: '李四',
  },
]

const projects = ref<Project[]>([...seed])
const keyword = ref('')

const filteredList = computed(() => {
  const q = keyword.value.trim().toLowerCase()
  if (!q) return projects.value
  return projects.value.filter(
    (p) =>
      p.name.toLowerCase().includes(q) ||
      p.creator.toLowerCase().includes(q),
  )
})

type FormMode = 'add' | 'edit'

const formOpen = ref(false)
const formMode = ref<FormMode>('add')
const editingId = ref<string | null>(null)
const formName = ref('')
const formCreator = ref('')

const viewOpen = ref(false)
const viewing = ref<Project | null>(null)

function openAdd() {
  formMode.value = 'add'
  editingId.value = null
  formName.value = ''
  formCreator.value = ''
  formOpen.value = true
}

function openEdit(row: Project) {
  formMode.value = 'edit'
  editingId.value = row.id
  formName.value = row.name
  formCreator.value = row.creator
  formOpen.value = true
}

function openView(row: Project) {
  viewing.value = row
  viewOpen.value = true
}

function closeForm() {
  formOpen.value = false
}

function closeView() {
  viewOpen.value = false
  viewing.value = null
}

function submitForm() {
  const name = formName.value.trim()
  const creator = formCreator.value.trim()
  if (!name || !creator) {
    window.alert('请填写项目名称与创建人')
    return
  }
  if (formMode.value === 'add') {
    projects.value = [
      {
        id: genId(),
        name,
        creator,
        createdAt: new Date().toISOString(),
      },
      ...projects.value,
    ]
  } else if (editingId.value) {
    projects.value = projects.value.map((p) =>
      p.id === editingId.value
        ? { ...p, name, creator }
        : p,
    )
  }
  closeForm()
}

function remove(row: Project) {
  if (!window.confirm(`确定删除项目「${row.name}」吗？`)) return
  projects.value = projects.value.filter((p) => p.id !== row.id)
}
</script>

<template>
  <div class="projects">
    <div class="toolbar">
      <div class="search">
        <label class="sr-only" for="project-search">搜索</label>
        <input
          id="project-search"
          v-model="keyword"
          type="search"
          class="input-search"
          placeholder="按项目名称或创建人搜索"
          autocomplete="off"
        />
      </div>
      <button type="button" class="btn btn-primary" @click="openAdd">
        新增项目
      </button>
    </div>

    <div class="table-wrap">
      <table class="table">
        <thead>
          <tr>
            <th>项目名称</th>
            <th>创建时间</th>
            <th>创建人</th>
            <th class="col-actions">操作</th>
          </tr>
        </thead>
        <tbody>
          <tr v-if="filteredList.length === 0">
            <td colspan="4" class="empty">暂无数据</td>
          </tr>
          <tr v-for="row in filteredList" :key="row.id">
            <td class="cell-name">{{ row.name }}</td>
            <td>{{ formatTime(row.createdAt) }}</td>
            <td>{{ row.creator }}</td>
            <td class="cell-actions">
              <button type="button" class="link" @click="openView(row)">
                查看
              </button>
              <button type="button" class="link" @click="openEdit(row)">
                编辑
              </button>
              <button type="button" class="link danger" @click="remove(row)">
                删除
              </button>
            </td>
          </tr>
        </tbody>
      </table>
    </div>

    <!-- 新增 / 编辑 -->
    <div v-if="formOpen" class="backdrop" @click.self="closeForm">
      <div class="modal" role="dialog" aria-modal="true">
        <div class="modal-head">
          <h2>{{ formMode === 'add' ? '新增项目' : '编辑项目' }}</h2>
          <button type="button" class="icon-close" aria-label="关闭" @click="closeForm">
            ×
          </button>
        </div>
        <div class="modal-body">
          <label class="field">
            <span class="label">项目名称</span>
            <input v-model="formName" type="text" class="input" maxlength="100" />
          </label>
          <label class="field">
            <span class="label">创建人</span>
            <input v-model="formCreator" type="text" class="input" maxlength="50" />
          </label>
          <p v-if="formMode === 'edit'" class="hint">
            创建时间在编辑时不可修改。
          </p>
        </div>
        <div class="modal-foot">
          <button type="button" class="btn" @click="closeForm">取消</button>
          <button type="button" class="btn btn-primary" @click="submitForm">
            确定
          </button>
        </div>
      </div>
    </div>

    <!-- 查看 -->
    <div v-if="viewOpen && viewing" class="backdrop" @click.self="closeView">
      <div class="modal modal--narrow" role="dialog" aria-modal="true">
        <div class="modal-head">
          <h2>项目详情</h2>
          <button type="button" class="icon-close" aria-label="关闭" @click="closeView">
            ×
          </button>
        </div>
        <div class="modal-body detail">
          <p><span class="k">项目名称</span>{{ viewing.name }}</p>
          <p><span class="k">创建时间</span>{{ formatTime(viewing.createdAt) }}</p>
          <p><span class="k">创建人</span>{{ viewing.creator }}</p>
        </div>
        <div class="modal-foot">
          <button type="button" class="btn btn-primary" @click="closeView">
            关闭
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.projects {
  max-width: 1100px;
}

.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  border: 0;
}

.toolbar {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.75rem;
  margin-bottom: 1rem;
  justify-content: space-between;
}

.search {
  flex: 1;
  min-width: 200px;
  max-width: 360px;
}

.input-search {
  width: 100%;
  padding: 0.5rem 0.75rem;
  border: 1px solid var(--color-border);
  border-radius: 8px;
  font: inherit;
  background: var(--color-card);
}

.input-search:focus {
  outline: 2px solid #3b82f6;
  outline-offset: 0;
}

.btn {
  padding: 0.5rem 1rem;
  border-radius: 8px;
  border: 1px solid var(--color-border);
  background: var(--color-card);
  font: inherit;
  cursor: pointer;
}

.btn:hover {
  background: #f9fafb;
}

.btn-primary {
  background: #2563eb;
  border-color: #2563eb;
  color: #fff;
}

.btn-primary:hover {
  background: #1d4ed8;
  border-color: #1d4ed8;
}

.table-wrap {
  background: var(--color-card);
  border-radius: 10px;
  border: 1px solid var(--color-border);
  box-shadow: var(--shadow-card);
  overflow: auto;
}

.table {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.925rem;
}

.table th,
.table td {
  padding: 0.75rem 1rem;
  text-align: left;
  border-bottom: 1px solid var(--color-border);
}

.table th {
  background: #f9fafb;
  font-weight: 600;
  color: var(--color-text-muted);
  font-size: 0.8rem;
  text-transform: uppercase;
  letter-spacing: 0.03em;
  white-space: nowrap;
}

.table tbody tr:last-child td {
  border-bottom: none;
}

.cell-name {
  font-weight: 500;
}

.col-actions {
  width: 200px;
}

.cell-actions {
  white-space: nowrap;
}

.link {
  padding: 0;
  margin-right: 0.75rem;
  border: none;
  background: none;
  color: #2563eb;
  font: inherit;
  cursor: pointer;
  text-decoration: underline;
  text-underline-offset: 2px;
}

.link:last-child {
  margin-right: 0;
}

.link:hover {
  color: #1d4ed8;
}

.link.danger {
  color: #dc2626;
}

.link.danger:hover {
  color: #b91c1c;
}

.empty {
  text-align: center;
  color: var(--color-text-muted);
  padding: 2rem 1rem !important;
}

.backdrop {
  position: fixed;
  inset: 0;
  background: rgba(15, 23, 42, 0.45);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 1rem;
  z-index: 100;
}

.modal {
  width: 100%;
  max-width: 440px;
  background: var(--color-card);
  border-radius: 12px;
  box-shadow: 0 20px 50px rgba(0, 0, 0, 0.15);
  border: 1px solid var(--color-border);
}

.modal--narrow {
  max-width: 400px;
}

.modal-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 1rem 1.25rem;
  border-bottom: 1px solid var(--color-border);
}

.modal-head h2 {
  margin: 0;
  font-size: 1.05rem;
  font-weight: 600;
}

.icon-close {
  border: none;
  background: none;
  font-size: 1.5rem;
  line-height: 1;
  cursor: pointer;
  color: var(--color-text-muted);
  padding: 0 0.25rem;
}

.icon-close:hover {
  color: var(--color-text);
}

.modal-body {
  padding: 1.25rem;
}

.modal-foot {
  padding: 0.75rem 1.25rem 1.25rem;
  display: flex;
  justify-content: flex-end;
  gap: 0.5rem;
}

.field {
  display: flex;
  flex-direction: column;
  gap: 0.35rem;
  margin-bottom: 1rem;
}

.field:last-child {
  margin-bottom: 0;
}

.label {
  font-size: 0.875rem;
  font-weight: 500;
}

.input {
  padding: 0.5rem 0.65rem;
  border: 1px solid var(--color-border);
  border-radius: 8px;
  font: inherit;
}

.hint {
  margin: 0;
  font-size: 0.8rem;
  color: var(--color-text-muted);
}

.detail p {
  margin: 0 0 0.75rem;
  line-height: 1.5;
}

.detail p:last-child {
  margin-bottom: 0;
}

.detail .k {
  display: inline-block;
  min-width: 5rem;
  color: var(--color-text-muted);
  font-size: 0.875rem;
  margin-right: 0.5rem;
}
</style>
