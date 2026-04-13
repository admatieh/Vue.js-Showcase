<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import { Github, Menu, X } from 'lucide-vue-next'

const isScrolled = ref(false)
const isMobileMenuOpen = ref(false)

const handleScroll = () => {
  isScrolled.value = window.scrollY > 50
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})

const navLinks = [
  { name: 'Reactivity', href: '#reactivity' },
  { name: 'Directives', href: '#directives' },
  { name: 'Components', href: '#components' },
  { name: 'Events', href: '#events' },
  { name: 'Motion', href: '#motion' },
  { name: 'Computed', href: '#computed' },
]
</script>

<template>
  <header class="header" :class="{ 'header-scrolled': isScrolled || isMobileMenuOpen }">
    <div class="container nav-container">
      <a href="#" class="logo">
        <span class="logo-text">Vue</span><span class="logo-accent">Showcase</span>
      </a>

      <nav class="desktop-nav">
        <ul class="nav-list">
          <li v-for="link in navLinks" :key="link.name">
            <a :href="link.href" class="nav-link">{{ link.name }}</a>
          </li>
        </ul>
      </nav>

      <div class="actions">
        <a href="https://github.com/admatieh/Vue.js-Showcase" target="_blank" class="github-link">
          <Github :size="20" />
        </a>
        <button class="menu-toggle" @click="isMobileMenuOpen = !isMobileMenuOpen">
          <Menu v-if="!isMobileMenuOpen" :size="24" />
          <X v-else :size="24" />
        </button>
      </div>
    </div>

    <!-- Mobile Menu -->
    <Transition name="slide">
      <div v-if="isMobileMenuOpen" class="mobile-menu">
        <ul class="mobile-nav-list">
          <li v-for="link in navLinks" :key="link.name" @click="isMobileMenuOpen = false">
            <a :href="link.href" class="mobile-nav-link">{{ link.name }}</a>
          </li>
        </ul>
      </div>
    </Transition>
  </header>
</template>

<style scoped>
.header {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: var(--header-height);
  z-index: 1000;
  transition: var(--transition-smooth);
  display: flex;
  align-items: center;
}

.header-scrolled {
  background: rgba(11, 14, 20, 0.8);
  backdrop-filter: blur(8px);
  border-bottom: 1px solid var(--border-color);
  height: 60px;
}

.nav-container {
  display: flex;
  justify-content: space-between;
  align-items: center;
  width: 100%;
}

.logo {
  font-size: 1.5rem;
  font-weight: 700;
  letter-spacing: -1px;
}

.logo-text { color: var(--text-main); }
.logo-accent { color: var(--primary); }

.nav-list {
  display: flex;
  gap: 2rem;
}

.nav-link {
  font-size: 0.95rem;
  font-weight: 500;
  color: var(--text-muted);
}

.nav-link:hover {
  color: var(--primary);
}

.actions {
  display: flex;
  align-items: center;
  gap: 1.5rem;
}

.github-link {
  color: var(--text-muted);
}

.github-link:hover {
  color: var(--text-main);
}

.menu-toggle {
  display: none;
  background: transparent;
  border: none;
  color: var(--text-main);
  cursor: pointer;
}

.mobile-menu {
  position: fixed;
  top: var(--header-height);
  left: 0;
  width: 100%;
  height: calc(100vh - var(--header-height));
  background: var(--bg-color);
  padding: 2rem;
  z-index: 999;
}

.mobile-nav-list {
  display: flex;
  flex-direction: column;
  gap: 2rem;
}

.mobile-nav-link {
  font-size: 1.5rem;
  font-weight: 600;
}

/* Transitions */
.slide-enter-active, .slide-leave-active {
  transition: transform 0.3s ease;
}
.slide-enter-from, .slide-leave-to {
  transform: translateX(100%);
}

@media (max-width: 768px) {
  .desktop-nav { display: none; }
  .menu-toggle { display: block; }
}
</style>
