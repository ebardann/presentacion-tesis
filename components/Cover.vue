<script setup lang="ts">
import { computed } from 'vue'

// portada sobria: datos del trabajo a la izquierda, imagen fija y atenuada de fondo
const props = defineProps<{
  title: string
  subtitle?: string
  kicker?: string            // p.ej. "Proyecto final · Nombre de la materia"
  author?: string
  meta?: string[]            // p.ej. ['Universidad', 'Docente: …', 'Diciembre 2026']
  image?: string             // archivo en assets/
}>()

const images = import.meta.glob('../assets/*.{png,jpg,jpeg,webp}', { eager: true, import: 'default' }) as Record<string, string>
const src = computed(() => images[`../assets/${props.image ?? 'cover-bg.png'}`])
</script>

<template>
  <div class="cover-wrap">
    <img :src="src" class="bg" alt="">
    <div class="shade" />

    <div class="content">
      <div v-if="kicker" class="kicker">{{ kicker }}</div>
      <h1 class="title">{{ title }}</h1>
      <p v-if="subtitle" class="subtitle">{{ subtitle }}</p>
      <div class="rule" />
      <div v-if="author" class="author">{{ author }}</div>
      <div v-if="meta?.length" class="meta">
        <span v-for="(m, i) in meta" :key="i">{{ m }}</span>
      </div>
    </div>
  </div>
</template>

<style scoped>
.cover-wrap { position: absolute; inset: 0; overflow: hidden; background: var(--bg); }
.bg {
  position: absolute; top: 0; right: -8%; height: 100%; width: 75%;
  object-fit: cover; opacity: .38; filter: saturate(.7);
}
.shade {
  position: absolute; inset: 0;
  background: linear-gradient(90deg, var(--bg) 30%, rgba(8, 19, 15, .7) 55%, rgba(8, 19, 15, .25) 100%);
}
.content {
  position: absolute; left: 4rem; top: 50%; transform: translateY(-50%); z-index: 2;
  max-width: 46rem; color: var(--ink);
}
.kicker {
  font-size: .78rem; letter-spacing: .12em; white-space: nowrap; text-transform: uppercase;
  color: var(--sun); opacity: .9; margin-bottom: 1.2rem; font-weight: 500;
}
.title {
  font-family: var(--font-body); font-size: 3rem !important; font-weight: 300; line-height: 1.12 !important;
  letter-spacing: -.02em; color: var(--ink) !important; margin: 0 0 1rem !important; text-shadow: none !important;
}
.subtitle { font-size: 1.15rem !important; font-weight: 300; line-height: 1.5 !important; opacity: .8; margin: 0 !important; }
.rule { width: 3.5rem; height: 2px; background: var(--sun); margin: 2rem 0 1.2rem; opacity: .85; }
.author { font-size: 1.05rem; font-weight: 500; }
.meta { display: flex; flex-wrap: wrap; gap: .3rem 1.4rem; margin-top: .4rem; font-size: .85rem; opacity: .65; }
</style>
