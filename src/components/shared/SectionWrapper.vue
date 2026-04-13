<script setup>
defineProps({
  title: String,
  description: String,
  reversed: {
    type: Boolean,
    default: false
  }
})
</script>

<template>
  <div class="section-wrapper" :class="{ reversed }">
    <div class="content-side">
      <div class="text-content">
        <h2 class="section-title">{{ title }}</h2>
        <p class="description">{{ description }}</p>
      </div>
      <div class="demo-area">
        <slot name="demo"></slot>
      </div>
    </div>
    <div class="code-side">
      <slot name="code"></slot>
    </div>
  </div>
</template>

<style scoped>
.section-wrapper {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  align-items: center;
  max-width: var(--container-max-width);
  margin: 0 auto;
  padding: 4rem 2rem;
}

.section-wrapper.reversed {
  direction: rtl;
}

.section-wrapper.reversed > * {
  direction: ltr;
}

.text-content {
  margin-bottom: 2rem;
}

.description {
  color: var(--text-muted);
  font-size: 1.1rem;
  max-width: 500px;
}

.demo-area {
  margin-top: 2rem;
  padding: 2rem;
  border-radius: 20px;
  background: var(--surface-color);
  border: 1px solid var(--border-color);
  position: relative;
  overflow: hidden;
}

.demo-area::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 4px;
  height: 100%;
  background: var(--primary);
}

@media (max-width: 1024px) {
  .section-wrapper {
    grid-template-columns: 1fr;
    gap: 2rem;
  }
  .section-wrapper.reversed {
    direction: ltr;
  }
}
</style>
