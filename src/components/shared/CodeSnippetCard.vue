<script setup>
import { Terminal } from 'lucide-vue-next'

defineProps({
  code: String,
  language: {
    type: String,
    default: 'javascript'
  },
  filename: {
    type: String,
    default: 'Component.vue'
  }
})
</script>

<template>
  <div class="code-card glass-panel">
    <div class="card-header">
      <div class="dots">
        <span></span>
        <span></span>
        <span></span>
      </div>
      <div class="filename">
        <Terminal :size="14" />
        {{ filename }}
      </div>
    </div>
    <div class="card-body">
      <pre><code>{{ code }}</code></pre>
    </div>
  </div>
</template>

<style scoped>
.code-card {
  overflow: hidden;
  transition: var(--transition-smooth);
}

.code-card:hover {
  transform: translateY(-5px);
  border-color: var(--primary);
}

.card-header {
  padding: 12px 20px;
  background: rgba(0, 0, 0, 0.2);
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 1px solid var(--border-color);
}

.dots {
  display: flex;
  gap: 6px;
}

.dots span {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #ff5f56;
}

.dots span:nth-child(2) { background: #ffbd2e; }
.dots span:nth-child(3) { background: #27c93f; }

.filename {
  font-family: monospace;
  font-size: 0.8rem;
  color: var(--text-muted);
  display: flex;
  align-items: center;
  gap: 6px;
}

.card-body {
  padding: 20px;
  font-family: 'Fira Code', monospace;
  font-size: 0.9rem;
  line-height: 1.5;
  background: #0d1117;
  overflow-x: auto;
}

pre {
  margin: 0;
  color: #e6edf3;
}

code {
  white-space: pre-wrap;
}

/* Simulate syntax highlighting simple style */
:deep(.token-keyword) { color: #ff7b72; }
:deep(.token-string) { color: #a5d6ff; }
:deep(.token-function) { color: #d2a8ff; }
:deep(.token-comment) { color: #8b949e; }
:deep(.token-attr) { color: #79c0ff; }
</style>
