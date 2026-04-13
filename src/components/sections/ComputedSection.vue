<script setup>
import { ref, computed } from 'vue'
import SectionWrapper from '../shared/SectionWrapper.vue'
import CodeSnippetCard from '../shared/CodeSnippetCard.vue'
import { Calculator, TrendingUp, ShoppingCart } from 'lucide-vue-next'

const price = ref(120)
const quantity = ref(1)
const taxRate = 0.08

const subtotal = computed(() => price.value * quantity.value)
const taxTotal = computed(() => subtotal.value * taxRate)
const total = computed(() => subtotal.value + taxTotal.value)

const code = `const price = ref(120)
const quantity = ref(1)

const subtotal = computed(() => 
  price.value * quantity.value
)

const total = computed(() => 
  subtotal.value * 1.08
)`
</script>

<template>
  <SectionWrapper 
    title="Computed Logic" 
    description="Computed properties are cached based on their reactive dependencies. They only re-evaluate when a dependency changes, making them perfect for derived state and heavy calculations."
    reversed
  >
    <template #demo>
      <div class="computed-demo">
        <div class="calc-card glass-panel">
          <div class="calc-header">
            <ShoppingCart :size="20" />
            <span>Summary Calculator</span>
          </div>
          
          <div class="calc-inputs">
            <div class="input-field">
              <label>Unit Price ($)</label>
              <input type="number" v-model.number="price" />
            </div>
            <div class="input-field">
              <label>Quantity</label>
              <input type="number" v-model.number="quantity" />
            </div>
          </div>

          <div class="results">
            <div class="result-row">
              <span>Subtotal</span>
              <span>${{ subtotal.toFixed(2) }}</span>
            </div>
            <div class="result-row">
              <span>Tax (8%)</span>
              <span>${{ taxTotal.toFixed(2) }}</span>
            </div>
            <div class="result-row total">
              <span>Total Amount</span>
              <span class="text-gradient">${{ total.toFixed(2) }}</span>
            </div>
          </div>
          
          <div class="computed-badge">
            <TrendingUp :size="14" /> Recalculated on every keystroke
          </div>
        </div>
      </div>
    </template>
    
    <template #code>
      <CodeSnippetCard :code="code" filename="Computed.vue" />
    </template>
  </SectionWrapper>
</template>

<style scoped>
.computed-demo {
  display: flex;
  justify-content: center;
}

.calc-card {
  width: 100%;
  max-width: 320px;
  padding: 1.5rem;
}

.calc-header {
  display: flex;
  align-items: center;
  gap: 10px;
  font-weight: 600;
  margin-bottom: 2rem;
  color: var(--primary);
}

.calc-inputs {
  display: flex;
  flex-direction: column;
  gap: 1.25rem;
  margin-bottom: 2rem;
}

.input-field label {
  display: block;
  font-size: 0.8rem;
  color: var(--text-muted);
  margin-bottom: 0.5rem;
}

.input-field input {
  width: 100%;
  padding: 10px;
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid var(--border-color);
  border-radius: 8px;
  color: var(--text-main);
}

.results {
  border-top: 1px solid var(--border-color);
  padding-top: 1.5rem;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.result-row {
  display: flex;
  justify-content: space-between;
  font-size: 0.9rem;
  color: var(--text-muted);
}

.result-row.total {
  margin-top: 0.5rem;
  font-weight: 700;
  font-size: 1.1rem;
  color: var(--text-main);
}

.computed-badge {
  margin-top: 1.5rem;
  padding: 6px;
  background: var(--primary-glow);
  color: var(--primary);
  font-size: 0.7rem;
  text-align: center;
  border-radius: 6px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 4px;
}
</style>
