<script setup lang="ts">
import { computed } from 'vue'
import { RouterLink, RouterView, useRoute } from 'vue-router'

const route = useRoute()

const menuItems = [
  { path: '/dashboard', name: '工作台', icon: '◉' },
  { path: '/users', name: '用户管理', icon: '◎' },
  { path: '/projects', name: '项目管理', icon: '▣' },
  { path: '/settings', name: '系统设置', icon: '⚙' },
]

const pageTitle = computed(() => (route.meta.title as string) ?? '管理后台')
</script>

<template>
  <div class="admin-root">
    <aside class="sidebar">
      <div class="sidebar-brand">管理后台</div>
      <nav class="sidebar-nav">
        <RouterLink
          v-for="item in menuItems"
          :key="item.path"
          :to="item.path"
          class="nav-item"
          active-class="nav-item--active"
        >
          <span class="nav-icon" aria-hidden="true">{{ item.icon }}</span>
          <span>{{ item.name }}</span>
        </RouterLink>
      </nav>
    </aside>
    <div class="main-wrap">
      <header class="topbar">
        <h1 class="topbar-title">{{ pageTitle }}</h1>
      </header>
      <main class="content">
        <RouterView />
      </main>
    </div>
  </div>
</template>

<style scoped>
.admin-root {
  display: flex;
  min-height: 100vh;
  background: var(--color-bg-page);
}

.sidebar {
  width: 220px;
  flex-shrink: 0;
  background: var(--color-sidebar);
  color: var(--color-sidebar-text);
  display: flex;
  flex-direction: column;
  border-right: 1px solid var(--color-border);
}

.sidebar-brand {
  padding: 1.25rem 1rem;
  font-weight: 600;
  font-size: 1.05rem;
  letter-spacing: 0.02em;
  border-bottom: 1px solid rgba(255, 255, 255, 0.08);
}

.sidebar-nav {
  padding: 0.75rem 0;
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.nav-item {
  display: flex;
  align-items: center;
  gap: 0.65rem;
  padding: 0.65rem 1rem;
  margin: 0 0.5rem;
  border-radius: 8px;
  color: inherit;
  text-decoration: none;
  font-size: 0.925rem;
  transition: background 0.15s ease, color 0.15s ease;
}

.nav-item:hover {
  background: rgba(255, 255, 255, 0.06);
}

.nav-item--active {
  background: rgba(255, 255, 255, 0.12);
  font-weight: 500;
}

.nav-icon {
  opacity: 0.85;
  font-size: 0.9rem;
}

.main-wrap {
  flex: 1;
  min-width: 0;
  display: flex;
  flex-direction: column;
}

.topbar {
  height: 56px;
  flex-shrink: 0;
  display: flex;
  align-items: center;
  padding: 0 1.5rem;
  background: var(--color-bg-topbar);
  border-bottom: 1px solid var(--color-border);
}

.topbar-title {
  margin: 0;
  font-size: 1.1rem;
  font-weight: 600;
  color: var(--color-text);
}

.content {
  flex: 1;
  padding: 1.5rem;
  overflow: auto;
}
</style>
