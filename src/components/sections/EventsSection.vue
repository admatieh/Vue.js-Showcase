<script setup>
import { ref } from 'vue'
import SectionWrapper from '../shared/SectionWrapper.vue'
import CodeSnippetCard from '../shared/CodeSnippetCard.vue'
import { Activity, Bell, Settings, User } from 'lucide-vue-next'

const activeTab = ref('Activity')
const tabs = [
  { name: 'Activity', icon: Activity },
  { name: 'Profile', icon: User },
  { name: 'Settings', icon: Settings },
  { name: 'Notifications', icon: Bell },
]

const logs = ref([])

const emitAction = (action) => {
  logs.value.unshift({
    id: Date.now(),
    time: new Date().toLocaleTimeString(),
    msg: `Emitted: ${action}`
  })
  if (logs.value.length > 5) logs.value.pop()
}

const code = `<script setup>
const emit = defineEmits(['update'])

const handleClick = () => {
  emit('update', 'data')
}
<\/script>

<template>
  <button @click="handleClick">
    Submit
  </button>
</template>`
</script>

<template>
  <SectionWrapper 
    title="Events & Emitters" 
    description="Interaction in Vue flows through events. Use @click or other triggers to handle local logic, and $emit to pass messages up to parent components."
    reversed
  >
    <template #demo>
      <div class="events-demo">
        <div class="tab-bar">
          <button 
            v-for="tab in tabs" 
            :key="tab.name"
            class="tab-btn"
            :class="{ active: activeTab === tab.name }"
            @click="activeTab = tab.name; emitAction(`Switched to ${tab.name}`)"
          >
            <component :is="tab.icon" :size="18" />
            <span>{{ tab.name }}</span>
          </button>
        </div>

        <div class="tab-content glass-panel">
          <div v-if="activeTab" class="content-preview">
            <h3>{{ activeTab }} View</h3>
            <p>Interactive dashboard area demonstrating @click handlers.</p>
            <button class="btn btn-primary small" @click="emitAction('Custom Trigger')">
              Trigger Event
            </button>
          </div>
        </div>

        <div class="event-log">
          <div class="log-title">Live Event Stream</div>
          <div v-for="log in logs" :key="log.id" class="log-entry">
            <span class="log-time">{{ log.time }}</span>
            <span class="log-msg">{{ log.msg }}</span>
          </div>
          <div v-if="logs.length === 0" class="log-empty">No events yet...</div>
        </div>
      </div>
    </template>
    
    <template #code>
      <CodeSnippetCard :code="code" filename="Events.vue" />
    </template>
  </SectionWrapper>
</template>

<style scoped>
.events-demo {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.tab-bar {
  display: flex;
  background: var(--surface-color);
  padding: 4px;
  border-radius: 12px;
  border: 1px solid var(--border-color);
}

.tab-btn {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 10px;
  background: transparent;
  border: none;
  color: var(--text-muted);
  cursor: pointer;
  border-radius: 8px;
  font-size: 0.9rem;
  transition: var(--transition-smooth);
}

.tab-btn.active {
  background: var(--surface-hover);
  color: var(--primary);
  box-shadow: 0 4px 12px rgba(0,0,0,0.2);
}

.tab-content {
  padding: 2rem;
  min-height: 154px;
}

.content-preview h3 {
  margin-bottom: 0.5rem;
}

.content-preview p {
  color: var(--text-muted);
  font-size: 0.9rem;
  margin-bottom: 1.5rem;
}

.event-log {
  background: rgba(0,0,0,0.3);
  border-radius: 12px;
  padding: 1rem;
  font-family: monospace;
}

.log-title {
  font-size: 0.75rem;
  color: var(--primary);
  text-transform: uppercase;
  margin-bottom: 0.5rem;
  border-bottom: 1px solid var(--border-color);
  padding-bottom: 4px;
}

.log-entry {
  font-size: 0.8rem;
  display: flex;
  gap: 12px;
  padding: 4px 0;
  animation: slideIn 0.3s ease-out;
}

.log-time { color: var(--text-muted); }
.log-msg { color: var(--text-main); }

.log-empty {
  font-size: 0.8rem;
  color: var(--text-muted);
  text-align: center;
  padding: 0.5rem;
}

.btn.small {
  padding: 8px 16px;
  font-size: 0.8rem;
}

@keyframes slideIn {
  from { opacity: 0; transform: translateX(-10px); }
  to { opacity: 1; transform: translateX(0); }
}
</style>
