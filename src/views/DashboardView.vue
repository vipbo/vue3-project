<script setup lang="ts">
</script>

<template>
  <div class="panel">
    <p class="lead">欢迎使用管理后台。左侧为导航菜单，此处为各业务页面内容区。</p>
    <div class="cards">
      <div class="card">
        <span class="card-label">今日访问</span>
        <strong class="card-value">—</strong>
      </div>
      <div class="card">
        <span class="card-label">待处理</span>
        <strong class="card-value">—</strong>
      </div>
      <div class="card">
        <span class="card-label">系统状态</span>
        <strong class="card-value ok">正常</strong>
      </div>
    </div>
  </div>
</template>

<style scoped>
.panel {
  max-width: 960px;
}

.lead {
  margin: 0 0 1.25rem;
  color: var(--color-text-muted);
}

.cards {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
  gap: 1rem;
}

.card {
  background: var(--color-card);
  border-radius: 10px;
  padding: 1.25rem;
  box-shadow: var(--shadow-card);
  border: 1px solid var(--color-border);
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.card-label {
  font-size: 0.85rem;
  color: var(--color-text-muted);
}

.card-value {
  font-size: 1.35rem;
  font-weight: 600;
}

.card-value.ok {
  color: #059669;
}
</style>
