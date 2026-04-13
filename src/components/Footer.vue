<script setup>
import { Heart, Github } from 'lucide-vue-next'
</script>

<template>
  <footer class="footer">
    <div class="container footer-content">
      <div class="footer-info">
        <div class="logo">
          <span class="logo-text">Vue</span><span class="logo-accent">Showcase</span>
        </div>
        <p>© 2026 Interactive Vue Showcase. Portfolio Quality Demo.</p>
      </div>
      
      <div class="footer-meta">
        <a href="https://github.com/admatieh/Vue.js-Showcase" target="_blank" rel="noopener noreferrer" class="footer-link">
          <Github :size="16" /> Repository
        </a>
        <span>Built with</span>
        <Heart :size="14" class="heart-icon" />
        <span>and Vue 3</span>
      </div>
    </div>
  </footer>
</template>

<style scoped>
.footer {
  padding: 4rem 0;
  border-top: 1px solid var(--border-color);
  background: rgba(0, 0, 0, 0.2);
}

.footer-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  font-size: 1.25rem;
  font-weight: 700;
  margin-bottom: 0.5rem;
}

.logo-text { color: var(--text-main); }
.logo-accent { color: var(--primary); }

.footer-info p {
  font-size: 0.85rem;
  color: var(--text-muted);
}

.footer-meta {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 0.9rem;
  color: var(--text-muted);
}

.heart-icon {
  color: #ff5f56;
}

@media (max-width: 768px) {
  .footer-content {
    flex-direction: column;
    gap: 2rem;
    text-align: center;
  }
}
</style>
