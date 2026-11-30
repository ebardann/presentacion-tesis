<script setup lang="ts">
// Resultado esperado como una escalera de evidencia: decodificable → causal → mecanístico.
// La meta de la tesis es el escalón causal y, si se puede, el mecanístico.
const steps = [
  { n: '01', t: 'decodificable', d: 'un probe lee el contacto en Z', h: 5.5, goal: false },
  { n: '02', t: 'causal', d: 'el patch devuelve el contacto en las coordenadas 3D', h: 8.5, goal: true },
  { n: '03', t: 'mecanístico', d: 'la vía que lleva la señal hasta la difusión', h: 11.5, goal: true },
]
</script>

<template>
  <div class="er">
    <div class="stairs">
      <div v-for="(s, i) in steps" :key="s.n" class="step" :class="{ goal: s.goal }" :style="{ animationDelay: `${i * 160}ms` }">
        <div class="lab">
          <span class="n">{{ s.n }}</span>
          <span class="t">{{ s.t }}</span>
          <span class="d">{{ s.d }}</span>
        </div>
        <div class="bar" :style="{ height: s.h + 'rem' }" />
      </div>
    </div>
    <div class="chips">
      <span class="chip">selectivo · el resto de la estructura intacto</span>
      <span class="chip">reproducible · seeds · controles · held-out</span>
    </div>
  </div>
</template>

<style scoped>
.er { display: flex; flex-direction: column; gap: 1.4rem; }
.stairs { display: grid; grid-template-columns: repeat(3, 1fr); gap: 1rem; align-items: end; }
.step { display: flex; flex-direction: column; gap: .7rem; opacity: 0; animation: rise .5s ease forwards; }
.lab { display: flex; flex-direction: column; gap: .2rem; }
.n { font-family: var(--font-mono); font-size: .75rem; color: var(--ink); opacity: .5; }
.t { font-size: 1.35rem; font-weight: 400; }
.d { font-family: var(--font-mono); font-size: .74rem; opacity: .65; min-height: 2.2em; }
.bar { border-radius: 6px 6px 0 0; border: 1px solid rgba(241, 236, 216, .2); border-bottom: 0;
  background: linear-gradient(180deg, rgba(241, 236, 216, .08), rgba(241, 236, 216, .02)); }
.goal .t, .goal .n { color: var(--accent); opacity: 1; }
.goal .bar { border-color: var(--accent); background: linear-gradient(180deg, color-mix(in srgb, var(--accent) 28%, transparent), color-mix(in srgb, var(--accent) 4%, transparent));
  box-shadow: 0 0 24px var(--accent-soft); }
.chips { display: flex; gap: .8rem; justify-content: center; flex-wrap: wrap; }
.chip { font-family: var(--font-mono); font-size: .78rem; padding: .35rem .9rem; border: 1px solid var(--accent-soft); border-radius: 999px; color: var(--accent); }
@keyframes rise { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: none; } }
@media (prefers-reduced-motion: reduce) { .step { animation: none; opacity: 1; } }
</style>
