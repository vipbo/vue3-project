<script setup lang="ts">
</script>

<template>
  <div class="panel">
    <p class="hint">系统设置占位页，可在此扩展表单项与保存逻辑。</p>
    <div class="card">
      <label class="field">
        <span class="label">站点名称</span>
        <input type="text" class="input" placeholder="管理后台" disabled />
      </label>
    </div>
  </div>
</template>

<style scoped>
.panel {
  max-width: 480px;
}

.hint {
  margin: 0 0 1rem;
  color: var(--color-text-muted);
}

.card {
  background: var(--color-card);
  border-radius: 10px;
  padding: 1.25rem;
  border: 1px solid var(--color-border);
  box-shadow: var(--shadow-card);
}

.field {
  display: flex;
  flex-direction: column;
  gap: 0.4rem;
}

.label {
  font-size: 0.875rem;
  font-weight: 500;
}

.input {
  padding: 0.5rem 0.65rem;
  border: 1px solid var(--color-border);
  border-radius: 6px;
  font: inherit;
  background: #f9fafb;
}
</style>
