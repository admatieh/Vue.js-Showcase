<script setup>
import { Github, ExternalLink } from 'lucide-vue-next'
</script>

<template>
  <section class="cta-section">
    <div class="container">
      <div class="cta-card glass-panel reveal">
        <h2 class="section-title">Ready to build with <span class="text-gradient">Vue?</span></h2>
        <p>
          This entire showcase was built using the concepts demonstrated above. 
          Vue's simplicity and power make it the perfect choice for modern web development.
        </p>
        <div class="cta-actions">
          <a href="https://github.com/admatieh/Vue.js-Showcase" target="_blank" rel="noopener noreferrer" class="btn btn-primary">
            <Github :size="18" /> View Source Code
          </a>
          <a href="https://vuejs.org/guide/introduction.html" target="_blank" class="btn btn-outline">
            Documentation <ExternalLink :size="18" />
          </a>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.cta-section {
  padding: 120px 0;
}

.cta-card {
  text-align: center;
  padding: 4rem 2rem;
  max-width: 900px;
  margin: 0 auto;
  border: 1px solid var(--primary-glow);
}

.cta-card p {
  font-size: 1.2rem;
  color: var(--text-muted);
  max-width: 600px;
  margin: 0 auto 3rem;
}

.cta-actions {
  display: flex;
  gap: 1.5rem;
  justify-content: center;
}

@media (max-width: 640px) {
  .cta-actions {
    flex-direction: column;
  }
}
</style>
