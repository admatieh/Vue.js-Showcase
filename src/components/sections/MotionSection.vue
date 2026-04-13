<script setup>
import { ref } from 'vue'
import SectionWrapper from '../shared/SectionWrapper.vue'
import CodeSnippetCard from '../shared/CodeSnippetCard.vue'
import { Sparkles, Zap, Star } from 'lucide-vue-next'

const showCards = ref(true)
const items = [
  { id: 1, color: '#42b883', icon: Zap },
  { id: 2, color: '#35495e', icon: Sparkles },
  { id: 3, color: '#42b883', icon: Star },
]

const code = `<template>
  <TransitionGroup name="fade">
    <div v-if="show" v-for="i in 3" :key="i">
      Card {{ i }}
    </div>
  </TransitionGroup>
</template>

<style>
.fade-enter-active {
  transition: all 0.5s ease;
}
.fade-enter-from {
  opacity: 0;
  transform: scale(0.9);
}
</style>`
</script>

<template>
  <SectionWrapper 
    title="Motion & Transitions" 
    description="Vue's built-in <Transition> components make it incredibly easy to add professional animations when elements enter or leave the DOM. Smooth UI leads to better UX."
  >
    <template #demo>
      <div class="motion-demo">
        <button class="btn btn-primary" @click="showCards = !showCards">
          {{ showCards ? 'Animate Out' : 'Animate In' }}
        </button>

        <div class="motion-grid">
          <TransitionGroup name="stagger">
            <div 
              v-if="showCards" 
              v-for="(item, index) in items" 
              :key="item.id"
              class="motion-card glass-panel"
              :style="{ '--delay': index * 0.1 + 's' }"
            >
              <div class="motion-icon" :style="{ color: item.color }">
                <component :is="item.icon" :size="32" />
              </div>
              <div class="motion-bars">
                <div class="bar"></div>
                <div class="bar short"></div>
              </div>
            </div>
          </TransitionGroup>
        </div>
        
        <div class="transition-tip">
          <Sparkles :size="14" /> Logic: Transition hooks apply CSS classes automatically.
        </div>
      </div>
    </template>
    
    <template #code>
      <CodeSnippetCard :code="code" filename="Motion.vue" />
    </template>
  </SectionWrapper>
</template>

<style scoped>
.motion-demo {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 2.5rem;
}

.motion-grid {
  display: flex;
  gap: 1.5rem;
  min-height: 120px;
}

.motion-card {
  padding: 1.5rem;
  width: 120px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1rem;
}

.motion-bars {
  width: 100%;
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.bar {
  height: 6px;
  background: var(--border-color);
  border-radius: 3px;
}

.bar.short { width: 60%; }

.transition-tip {
  font-size: 0.8rem;
  color: var(--text-muted);
  display: flex;
  align-items: center;
  gap: 6px;
}

/* Staggered Transition */
.stagger-enter-active {
  transition: all 0.5s cubic-bezier(0.34, 1.56, 0.64, 1);
  transition-delay: var(--delay);
}

.stagger-leave-active {
  transition: all 0.3s ease;
}

.stagger-enter-from {
  opacity: 0;
  transform: translateY(30px) scale(0.8);
}

.stagger-leave-to {
  opacity: 0;
  transform: translateY(-20px) scale(0.8);
}
</style>
