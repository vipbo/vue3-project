<script setup lang="ts">
</script>

<template>
  <div class="panel">
    <p class="hint">用户列表示例区域，后续可接入表格与接口。</p>
    <div class="placeholder-table">
      <div class="row head">
        <span>ID</span>
        <span>用户名</span>
        <span>角色</span>
      </div>
      <div class="row">
        <span>1</span>
        <span>admin</span>
        <span>管理员</span>
      </div>
    </div>
  </div>
</template>

<style scoped>
.panel {
  max-width: 800px;
}

.hint {
  margin: 0 0 1rem;
  color: var(--color-text-muted);
}

.placeholder-table {
  background: var(--color-card);
  border-radius: 10px;
  border: 1px solid var(--color-border);
  overflow: hidden;
  box-shadow: var(--shadow-card);
}

.row {
  display: grid;
  grid-template-columns: 80px 1fr 120px;
  gap: 1rem;
  padding: 0.75rem 1rem;
  align-items: center;
  font-size: 0.925rem;
}

.row.head {
  background: #f9fafb;
  font-weight: 600;
  font-size: 0.8rem;
  text-transform: uppercase;
  letter-spacing: 0.04em;
  color: var(--color-text-muted);
}

.row:not(.head) + .row:not(.head) {
  border-top: 1px solid var(--color-border);
}
</style>
