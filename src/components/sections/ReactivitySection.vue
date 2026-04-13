<script setup>
import { ref } from 'vue'
import SectionWrapper from '../shared/SectionWrapper.vue'
import CodeSnippetCard from '../shared/CodeSnippetCard.vue'
import { Plus, Minus, RefreshCcw } from 'lucide-vue-next'

const count = ref(0)
const rotation = ref(0)

const increment = () => {
  count.value++
  rotation.value += 15
}

const decrement = () => {
  count.value--
  rotation.value -= 15
}

const reset = () => {
  count.value = 0
  rotation.value = 0
}

const code = `<script setup>
import { ref } from 'vue'

const count = ref(0)

const increment = () => count.value++
const decrement = () => count.value--
<\/script>

<template>
  <button @click="decrement">-</button>
  <span>{{ count }}</span>
  <button @click="increment">+</button>
</template>`
</script>

<template>
  <SectionWrapper 
    title="Reactive State" 
    description="Vue's reactivity system automatically tracks dependency changes and updates the DOM efficiently when state changes. Using ref(), you create observable data that just works."
  >
    <template #demo>
      <div class="reactivity-demo">
        <div class="counter-display">
          <div class="glow-ring" :style="{ transform: `rotate(${rotation}deg)` }"></div>
          <span class="count">{{ count }}</span>
        </div>
        
        <div class="controls">
          <button class="btn-icon" @click="decrement">
            <Minus :size="20" />
          </button>
          <button class="btn-icon reset" @click="reset">
            <RefreshCcw :size="20" />
          </button>
          <button class="btn-icon" @click="increment">
            <Plus :size="20" />
          </button>
        </div>

        <div class="slider-group">
          <label>Manual Rotation Control</label>
          <input type="range" v-model="rotation" min="-360" max="360" />
          <p class="hint">Adjusting 'rotation' ref reacts instantly to the UI</p>
        </div>
      </div>
    </template>
    
    <template #code>
      <CodeSnippetCard :code="code" filename="Counter.vue" />
    </template>
  </SectionWrapper>
</template>

<style scoped>
.reactivity-demo {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 2rem;
}

.counter-display {
  position: relative;
  width: 150px;
  height: 150px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.glow-ring {
  position: absolute;
  width: 100%;
  height: 100%;
  border-radius: 50%;
  border: 4px dashed var(--primary);
  opacity: 0.3;
  transition: transform 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}

.count {
  font-size: 3.5rem;
  font-weight: 700;
  color: var(--primary);
}

.controls {
  display: flex;
  gap: 1rem;
}

.btn-icon {
  width: 48px;
  height: 48px;
  border-radius: 12px;
  background: var(--surface-hover);
  border: 1px solid var(--border-color);
  color: var(--text-main);
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: var(--transition-smooth);
}

.btn-icon:hover {
  background: var(--primary);
  color: var(--bg-color);
  transform: scale(1.1);
}

.btn-icon.reset:hover {
  background: #ffbd2e;
}

.slider-group {
  width: 100%;
  text-align: center;
}

.slider-group label {
  display: block;
  font-size: 0.9rem;
  color: var(--text-muted);
  margin-bottom: 0.5rem;
}

input[type="range"] {
  width: 100%;
  accent-color: var(--primary);
}

.hint {
  font-size: 0.8rem;
  color: var(--text-muted);
  margin-top: 0.5rem;
  font-style: italic;
}
</style>
