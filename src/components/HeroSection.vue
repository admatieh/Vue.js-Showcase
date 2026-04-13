<script setup>
import { ChevronRight, Play } from 'lucide-vue-next'
import CodeSnippetCard from './shared/CodeSnippetCard.vue'

const heroCode = `import { createApp } from 'vue'
import App from './App.vue'

// Minimalistic setup
const app = createApp(App)
app.mount('#app')`
</script>

<template>
  <section class="hero">
    <div class="container grid">
      <div class="hero-content reveal">
        <div class="badge">Version 3.0 Ready</div>
        <h1 class="hero-title">
          Build <span class="text-gradient">Progressive</span><br />
          Web Interfaces
        </h1>
        <p class="hero-subtitle">
          Experience the elegance of Vue 3. A framework that scales with you, 
          combining approachability with powerful performance.
        </p>
        <div class="hero-actions">
          <a href="#reactivity" class="btn btn-primary">
            Explore Demo <Play :size="16" />
          </a>
          <a href="https://github.com/admatieh/Vue.js-Showcase" target="_blank" rel="noopener noreferrer" class="btn btn-outline">
            View Source <Github :size="16" />
          </a>
        </div>
      </div>
      
      <div class="hero-visual reveal">
        <div class="floating-code">
          <CodeSnippetCard 
            :code="heroCode" 
            filename="main.js" 
          />
        </div>
        <div class="vue-glow"></div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.hero {
  min-height: 100vh;
  display: flex;
  align-items: center;
  padding-top: var(--header-height);
  position: relative;
  overflow: hidden;
}

.grid {
  display: grid;
  grid-template-columns: 1.2fr 0.8fr;
  gap: 4rem;
  align-items: center;
}

.badge {
  display: inline-block;
  padding: 6px 12px;
  background: var(--primary-glow);
  color: var(--primary);
  border-radius: 100px;
  font-size: 0.85rem;
  font-weight: 600;
  margin-bottom: 2rem;
  border: 1px solid rgba(66, 184, 131, 0.3);
}

.hero-title {
  font-size: 4.5rem;
  margin-bottom: 1.5rem;
}

.hero-subtitle {
  font-size: 1.25rem;
  color: var(--text-muted);
  margin-bottom: 3rem;
  max-width: 600px;
}

.hero-actions {
  display: flex;
  gap: 1.5rem;
}

.hero-visual {
  position: relative;
  display: flex;
  justify-content: center;
}

.floating-code {
  position: relative;
  z-index: 2;
  transform: perspective(1000px) rotateY(-10deg) rotateX(5deg);
  animation: float 6s ease-in-out infinite;
}

.vue-glow {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 400px;
  height: 400px;
  background: radial-gradient(circle, var(--primary-glow) 0%, transparent 70%);
  z-index: 1;
  filter: blur(40px);
}

@keyframes float {
  0%, 100% { transform: perspective(1000px) rotateY(-10deg) rotateX(5deg) translateY(0); }
  50% { transform: perspective(1000px) rotateY(-10deg) rotateX(5deg) translateY(-20px); }
}

@media (max-width: 1024px) {
  .grid {
    grid-template-columns: 1fr;
    text-align: center;
  }
  .hero-subtitle { margin-inline: auto; }
  .hero-actions { justify-content: center; }
  .hero-title { font-size: 3.5rem; }
}
</style>
