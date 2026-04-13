<script setup>
import { ref } from 'vue'
import SectionWrapper from '../shared/SectionWrapper.vue'
import CodeSnippetCard from '../shared/CodeSnippetCard.vue'
import { CheckCircle2, Circle, Search, Eye, EyeOff } from 'lucide-vue-next'

const showList = ref(true)
const searchQuery = ref('')
const items = ref([
  { id: 1, text: 'Modular Architecture', done: true },
  { id: 2, text: 'Reactive State Management', done: true },
  { id: 3, text: 'Composition API', done: false },
  { id: 4, text: 'Built-in Transitions', done: false },
  { id: 5, text: 'Virtual DOM performance', done: true },
])

const toggleItem = (id) => {
  const item = items.value.find(i => i.id === id)
  if (item) item.done = !item.done
}

const code = `<template>
  <button @click="show = !show">Toggle</button>
  
  <ul v-if="show">
    <li v-for="item in filteredItems" :key="item.id">
      <input type="checkbox" v-model="item.done" />
      {{ item.text }}
    </li>
  </ul>
</template>

<script setup>
const show = ref(true)
const items = ref([...])
<\/script>`
</script>

<template>
  <SectionWrapper 
    title="Built-in Directives" 
    description="Directives like v-if, v-for, and v-model provide powerful ways to connect your data to the DOM. They handle conditional rendering, list iteration, and two-way data binding with minimal syntax."
    reversed
  >
    <template #demo>
      <div class="directives-demo">
        <div class="demo-header">
          <button class="btn btn-outline small" @click="showList = !showList">
            <component :is="showList ? EyeOff : Eye" :size="16" />
            {{ showList ? 'Hide' : 'Show' }} List
          </button>
          
          <div class="search-box">
            <Search :size="16" class="search-icon" />
            <input 
              v-model="searchQuery" 
              type="text" 
              placeholder="Filter items..." 
            />
          </div>
        </div>

        <div class="list-container">
          <TransitionGroup name="list" tag="ul" v-if="showList" class="todo-list">
            <li 
              v-for="item in items.filter(i => i.text.toLowerCase().includes(searchQuery.toLowerCase()))" 
              :key="item.id"
              :class="{ completed: item.done }"
              @click="toggleItem(item.id)"
            >
              <CheckCircle2 v-if="item.done" :size="20" class="status-icon" />
              <Circle v-else :size="20" class="status-icon" />
              <span>{{ item.text }}</span>
            </li>
          </TransitionGroup>
          <div v-else class="empty-state">
            <p>List is hidden using v-if</p>
          </div>
        </div>
      </div>
    </template>
    
    <template #code>
      <CodeSnippetCard :code="code" filename="Directives.vue" />
    </template>
  </SectionWrapper>
</template>

<style scoped>
.directives-demo {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.demo-header {
  display: flex;
  gap: 1rem;
  align-items: center;
}

.search-box {
  flex: 1;
  position: relative;
}

.search-icon {
  position: absolute;
  left: 12px;
  top: 50%;
  transform: translateY(-50%);
  color: var(--text-muted);
}

input {
  width: 100%;
  padding: 10px 10px 10px 40px;
  background: var(--surface-hover);
  border: 1px solid var(--border-color);
  border-radius: 8px;
  color: var(--text-main);
  outline: none;
}

input:focus {
  border-color: var(--primary);
}

.todo-list {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

li {
  padding: 12px 16px;
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid var(--border-color);
  border-radius: 12px;
  display: flex;
  align-items: center;
  gap: 12px;
  cursor: pointer;
  transition: var(--transition-smooth);
}

li:hover {
  background: rgba(255, 255, 255, 0.05);
  border-color: var(--primary);
  transform: translateX(5px);
}

li.completed {
  opacity: 0.6;
}

li.completed span {
  text-decoration: line-through;
}

.status-icon {
  color: var(--primary);
}

.empty-state {
  height: 200px;
  display: flex;
  align-items: center;
  justify-content: center;
  border: 2px dashed var(--border-color);
  border-radius: 12px;
  color: var(--text-muted);
}

.btn.small {
  padding: 8px 16px;
  font-size: 0.85rem;
}

/* List Transitions */
.list-enter-active, .list-leave-active {
  transition: all 0.3s ease;
}
.list-enter-from, .list-leave-to {
  opacity: 0;
  transform: translateY(10px);
}
</style>
