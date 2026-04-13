<script setup>
import { onMounted } from 'vue'

defineProps({
  loading: {
    type: Boolean,
    default: true
  }
})
</script>

<template>
  <Transition name="fade">
    <div v-if="loading" class="loader-overlay">
      <div class="loader-content">
        <div class="logo-container">
          <svg viewBox="0 0 128 128" width="80" height="80">
            <path fill="#42b883" d="M78.8,10L64,35.4L49.2,10H0l64,110l64-110H78.8z"/>
            <path fill="#35495e" d="M78.8,10L64,35.4L49.2,10H25.6L64,76.8L102.4,10H78.8z"/>
          </svg>
          <div class="ring"></div>
        </div>
        <div class="loader-text">
          <span class="word">Vue</span><span class="word accent">Showcase</span>
        </div>
        <div class="pulse-bar"></div>
      </div>
    </div>
  </Transition>
</template>

<style scoped>
.loader-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  background-color: #0b0e14;
  z-index: 9999;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}

.loader-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 2rem;
}

.logo-container {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
}

.ring {
  position: absolute;
  width: 120px;
  height: 120px;
  border-radius: 50%;
  border: 2px solid transparent;
  border-top-color: #42b883;
  animation: spin 1.5s linear infinite;
}

.loader-text {
  font-family: 'Outfit', sans-serif;
  font-size: 1.5rem;
  font-weight: 700;
  letter-spacing: -0.5px;
  display: flex;
  gap: 4px;
}

.word { color: #f0f6fc; }
.word.accent { color: #42b883; }

.pulse-bar {
  width: 40px;
  height: 2px;
  background: #42b883;
  border-radius: 4px;
  animation: pulse 1s ease-in-out infinite;
}

@keyframes spin {
  0% { transform: rotate(0deg); border-width: 2px; }
  50% { border-width: 4px; border-top-color: #35495e; }
  100% { transform: rotate(360deg); border-width: 2px; }
}

@keyframes pulse {
  0%, 100% { transform: scaleX(1); opacity: 0.5; }
  50% { transform: scaleX(2.5); opacity: 1; }
}

.fade-leave-active {
  transition: opacity 0.8s cubic-bezier(0.4, 0, 0.2, 1);
}

.fade-leave-to {
  opacity: 0;
}
</style>
