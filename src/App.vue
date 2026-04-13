<script setup>
import { ref, onMounted } from 'vue'
import AppLoader from './components/shared/AppLoader.vue'
import Navigation from './components/Navigation.vue'
import HeroSection from './components/HeroSection.vue'
import ReactivitySection from './components/sections/ReactivitySection.vue'
import DirectivesSection from './components/sections/DirectivesSection.vue'
import ComponentsSection from './components/sections/ComponentsSection.vue'
import EventsSection from './components/sections/EventsSection.vue'
import MotionSection from './components/sections/MotionSection.vue'
import ComputedSection from './components/sections/ComputedSection.vue'
import CtaSection from './components/sections/CtaSection.vue'
import FooterSection from './components/Footer.vue'

const isLoading = ref(true)

onMounted(() => {
  // Simulate loading time for premium feel
  setTimeout(() => {
    isLoading.value = false
  }, 1200)

  const observerOptions = {
    threshold: 0.1,
    rootMargin: '0px 0px -50px 0px'
  }

  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('active')
      }
    })
  }, observerOptions)

  document.querySelectorAll('.reveal').forEach(el => observer.observe(el))
})
</script>

<template>
  <AppLoader :loading="isLoading" />
  
  <div class="app-wrapper" :class="{ 'content-ready': !isLoading }">
    <Navigation />
    
    <main>
      <HeroSection />
      
      <div id="reactivity" class="reveal">
        <ReactivitySection />
      </div>
      
      <div id="directives" class="reveal">
        <DirectivesSection />
      </div>
      
      <div id="components" class="reveal">
        <ComponentsSection />
      </div>
      
      <div id="events" class="reveal">
        <EventsSection />
      </div>
      
      <div id="motion" class="reveal">
        <MotionSection />
      </div>
      
      <div id="computed" class="reveal">
        <ComputedSection />
      </div>

      <div id="cta" class="reveal">
        <CtaSection />
      </div>
    </main>
    
    <FooterSection />
  </div>
</template>

<style scoped>
.app-wrapper {
  background-image: 
    radial-gradient(circle at 0% 0%, rgba(66, 184, 131, 0.05) 0%, transparent 50%),
    radial-gradient(circle at 100% 100%, rgba(53, 73, 94, 0.05) 0%, transparent 50%);
  opacity: 0;
  transition: opacity 1s ease-in;
}

.app-wrapper.content-ready {
  opacity: 1;
}
</style>
