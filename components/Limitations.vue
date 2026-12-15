<script setup lang="ts">
// Discusión y limitaciones: cuatro riesgos, cada uno con un ícono pequeño.
const items = [
  { k: 'dist', t: 'información distribuida', d: 'puede no existir una característica pequeña y localizada' },
  { k: 'bio', t: 'predictor ≠ biología', d: 'el mecanismo describe a AF3, no al plegamiento real' },
  { k: 'noise', t: 'daño genérico', d: 'un cambio puede ser ruido → controles de igual norma' },
  { k: 'mem', t: 'cómputo', d: '~30 GiB de tensores pair por proteína' },
]
// celdas para el ícono de información distribuida: muchas encendidas a medias, ninguna dominante
const cells = Array.from({ length: 16 }, (_, k) => ({ x: 4 + (k % 4) * 8.5, y: 4 + Math.floor(k / 4) * 8.5, o: [0.25, 0.6, 0.4, 0.75][(k * 7) % 4] }))
</script>

<template>
  <div class="lim">
    <div v-for="(it, i) in items" :key="it.k" class="card" :style="{ animationDelay: `${i * 90}ms` }">
      <svg class="ico" viewBox="0 0 40 40" aria-hidden="true">
        <template v-if="it.k === 'dist'">
          <rect v-for="(c, j) in cells" :key="j" :x="c.x" :y="c.y" width="6.5" height="6.5" rx="1.2" class="cell" :style="{ opacity: c.o }" />
        </template>
        <template v-else-if="it.k === 'bio'">
          <rect x="2" y="12" width="13" height="16" rx="2" class="ln" />
          <text x="8.5" y="23.5" class="tx" text-anchor="middle">AF3</text>
          <line x1="18" y1="17" x2="23" y2="17" class="hot" /><line x1="18" y1="23" x2="23" y2="23" class="hot" />
          <line x1="22" y1="13" x2="19" y2="27" class="hot" />
          <path d="M26,30 C26,18 32,18 32,24 S38,30 38,12" class="ln" />
        </template>
        <template v-else-if="it.k === 'noise'">
          <path d="M3,20 L8,20 L10,11 L13,29 L16,8 L19,32 L22,14 L25,24 L27,20 L37,20" class="hot" />
        </template>
        <template v-else>
          <ellipse cx="20" cy="9" rx="13" ry="4.5" class="ln" />
          <path d="M7,9 V31 C7,34 33,34 33,31 V9" class="ln" />
          <path d="M7,16.5 C7,19.5 33,19.5 33,16.5" class="ln soft" />
          <path d="M7,24 C7,27 33,27 33,24" class="ln soft" />
          <circle cx="27" cy="12.5" r="1.6" class="dot" />
        </template>
      </svg>
      <div class="txt">
        <div class="t">{{ it.t }}</div>
        <div class="d">{{ it.d }}</div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.lim { display: grid; grid-template-columns: 1fr 1fr; gap: 1.4rem 1.6rem; }
.card { display: flex; align-items: center; gap: 1.3rem; padding: 1.5rem 1.5rem; border: 1px solid var(--accent-soft); border-left: 3px solid var(--accent);
  border-radius: 6px; background: linear-gradient(90deg, color-mix(in srgb, var(--accent) 8%, transparent), rgba(0, 0, 0, .25) 60%);
  opacity: 0; animation: rise .5s ease forwards; }
.ico { width: 3.6rem; height: 3.6rem; flex: 0 0 auto; overflow: visible; }
.ln { fill: none; stroke: var(--ink); stroke-width: 1.6; stroke-linecap: round; stroke-linejoin: round; opacity: .75; }
.ln.soft { opacity: .35; }
.hot { fill: none; stroke: var(--accent); stroke-width: 2; stroke-linecap: round; stroke-linejoin: round; }
.cell { fill: var(--accent); }
.dot { fill: var(--accent); }
.tx { fill: var(--ink); font-family: var(--font-mono); font-size: 5px; opacity: .8; }
.t { font-size: 1.55rem; font-weight: 400; color: var(--accent); line-height: 1.2; }
.d { font-family: var(--font-mono); font-size: .95rem; line-height: 1.4; opacity: .8; margin-top: .35rem; }
@keyframes rise { from { opacity: 0; transform: translateY(8px); } to { opacity: 1; transform: none; } }
@media (prefers-reduced-motion: reduce) { .card { animation: none; opacity: 1; } }
</style>
