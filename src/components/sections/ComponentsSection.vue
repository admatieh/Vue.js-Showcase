<script setup>
import SectionWrapper from '../shared/SectionWrapper.vue'
import CodeSnippetCard from '../shared/CodeSnippetCard.vue'
import { Layers, Rocket, ShieldCheck } from 'lucide-vue-next'

// Mock sub-component logic demonstration
const features = [
  { title: 'Fast', desc: 'Optimized Virtual DOM', icon: Rocket },
  { title: 'Modular', desc: 'SFC Support', icon: Layers },
  { title: 'Reliable', desc: 'TypeScript Ready', icon: ShieldCheck },
]

const code = `<!-- Parent.vue -->
<template>
  <div class="grid">
    <FeatureCard 
      v-for="f in features" 
      :title="f.title" 
      :icon="f.icon"
    />
  </div>
</template>

<!-- FeatureCard.vue -->
<script setup>
defineProps(['title', 'icon'])
<\/script>`
</script>

<template>
  <SectionWrapper 
    title="Component Architecture" 
    description="Vue apps are built by nesting reusable components. This encapsulation makes your codebase easier to maintain, test, and scale while keeping UI logic clean."
  >
    <template #demo>
      <div class="components-demo">
        <div class="component-label">Mock Feature Cards</div>
        <div class="card-grid">
          <div v-for="feature in features" :key="feature.title" class="feature-card glass-panel">
            <div class="icon-box">
              <component :is="feature.icon" :size="24" />
            </div>
            <h3>{{ feature.title }}</h3>
            <p>{{ feature.desc }}</p>
          </div>
        </div>
        <div class="nesting-visual">
          <div class="p-block">Parent Component</div>
          <div class="arrow"></div>
          <div class="c-blocks">
            <div class="c-block">Child</div>
            <div class="c-block">Child</div>
            <div class="c-block">Child</div>
          </div>
        </div>
      </div>
    </template>
    
    <template #code>
      <CodeSnippetCard :code="code" filename="Components.vue" />
    </template>
  </SectionWrapper>
</template>

<style scoped>
.components-demo {
  display: flex;
  flex-direction: column;
  gap: 2rem;
}

.component-label {
  font-size: 0.8rem;
  text-transform: uppercase;
  color: var(--text-muted);
  letter-spacing: 1px;
}

.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
  gap: 1rem;
}

.feature-card {
  padding: 1.5rem;
  text-align: center;
  border-radius: 16px;
  transition: var(--transition-smooth);
}

.feature-card:hover {
  transform: translateY(-8px);
  border-color: var(--primary);
  background: rgba(66, 184, 131, 0.05);
}

.icon-box {
  width: 48px;
  height: 48px;
  background: var(--primary-glow);
  color: var(--primary);
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto 1rem;
}

.feature-card h3 {
  font-size: 1.1rem;
  margin-bottom: 0.5rem;
}

.feature-card p {
  font-size: 0.85rem;
  color: var(--text-muted);
}

.nesting-visual {
  margin-top: 2rem;
  padding: 1.5rem;
  background: rgba(0, 0, 0, 0.2);
  border-radius: 12px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1rem;
}

.p-block {
  padding: 8px 16px;
  border: 1px solid var(--primary);
  border-radius: 6px;
  font-size: 0.8rem;
}

.arrow {
  width: 1px;
  height: 20px;
  background: var(--border-color);
}

.c-blocks {
  display: flex;
  gap: 1rem;
}

.c-block {
  padding: 4px 12px;
  background: var(--surface-hover);
  border-radius: 4px;
  font-size: 0.7rem;
}
</style>
