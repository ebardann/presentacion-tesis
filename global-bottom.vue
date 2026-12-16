<script setup lang="ts">
import { computed } from 'vue'
import { useNav } from '@slidev/client'

const { currentPage, total } = useNav()
// Oculto en portada y cierre
const visible = computed(() => currentPage.value > 1 && currentPage.value < total.value)
const pad = (n: number) => String(n).padStart(2, '0')
</script>

<template>
  <div v-if="visible" class="page-counter">
    <span class="cur">{{ pad(currentPage) }}</span>
    <span class="sep">/</span>
    <span class="tot">{{ pad(total) }}</span>
  </div>
</template>

<style scoped>
.page-counter {
  position: absolute;
  right: 1.4rem;
  bottom: 0.9rem;
  z-index: 40;
  font-family: var(--font-mono);
  font-size: 0.7rem;
  letter-spacing: 0.12em;
  color: var(--ink);
  opacity: 0.45;
  pointer-events: none;
  font-variant-numeric: tabular-nums;
}
.cur { color: var(--sun); opacity: 1; }
.sep { margin: 0 0.3em; opacity: 0.6; }
</style>
