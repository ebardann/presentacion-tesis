<script setup lang="ts">
// ¿Qué es una característica? Una dirección en el espacio de activaciones.
// 01 · centrada en humanos: la dirección tiene nombre ("gato").
// 02 · centrada en la red: la red la usa, pero no tiene nombre humano.
const noise = [[-6, 5], [4, -7], [-3, 9], [7, -4], [-8, -3], [2, 8], [6, 3], [-5, -8],
  [3, 6], [-7, 2], [8, -6], [-2, -5], [5, 7], [-4, 4], [1, -9], [-6, -2], [4, 2], [-3, -6]]
const O = { x: 40, y: 150 }                       // origen de los ejes
const T = { x: 190, y: 60 }                       // punta de la dirección
const pts = noise.map(([dx, dy], k) => {
  const t = 0.25 + k * 0.042
  return { x: O.x + (T.x - O.x) * t + dx * 1.3, y: O.y + (T.y - O.y) * t + dy * 1.3 }
})
const panels = [
  { n: '01', t: 'Centrada en humanos', tag: 'gato', named: true, cap: 'tiene nombre' },
  { n: '02', t: 'Centrada en la red', tag: '?', named: false, cap: 'solo la red la percibe' },
]
</script>

<template>
  <div class="fd">
    <div v-for="p in panels" :key="p.n" class="panel">
      <div class="hd"><span class="n">{{ p.n }}</span><span class="t">{{ p.t }}</span></div>
      <svg viewBox="0 0 330 175" class="fig" :aria-label="`dirección en el espacio de activaciones: ${p.cap}`">
        <defs>
          <marker :id="`fd-ax-${p.n}`" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="ax-h" /></marker>
          <marker :id="`fd-dir-${p.n}`" viewBox="0 0 10 10" refX="7" refY="5" markerWidth="5" markerHeight="5" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="dir-h" /></marker>
        </defs>
        <!-- ejes: espacio de activaciones -->
        <line :x1="O.x" :y1="O.y" :x2="O.x + 200" :y2="O.y" class="ax" :marker-end="`url(#fd-ax-${p.n})`" />
        <line :x1="O.x" :y1="O.y" :x2="O.x" :y2="O.y - 140" class="ax" :marker-end="`url(#fd-ax-${p.n})`" />
        <text :x="O.x + 204" :y="O.y + 4" class="axl">n₁</text>
        <text :x="O.x - 6" :y="O.y - 146" class="axl" text-anchor="end">n₂</text>

        <!-- activaciones y dirección -->
        <circle v-for="(q, i) in pts" :key="i" :cx="q.x" :cy="q.y" r="3.2" class="pt" />
        <line :x1="O.x" :y1="O.y" :x2="T.x" :y2="T.y" class="dir" :marker-end="`url(#fd-dir-${p.n})`" />

        <!-- etiqueta -->
        <line :x1="T.x + 8" :y1="T.y - 4" :x2="T.x + 36" :y2="T.y - 18" class="lead-l" />
        <rect :x="T.x + 38" :y="T.y - 36" width="84" height="30" rx="15" class="lbl-box" :class="{ q: !p.named }" />
        <text :x="T.x + 80" :y="T.y - 16" class="lbl" :class="{ q: !p.named }" text-anchor="middle">{{ p.tag }}</text>
      </svg>
      <div class="cap">{{ p.cap }}</div>
    </div>
  </div>
</template>

<style scoped>
.fd { display: grid; grid-template-columns: 1fr 1fr; gap: 1.6rem; }
.panel { border: 1px solid var(--accent-soft); border-radius: 6px; padding: 1.1rem 1.3rem 1.1rem; background: rgba(0, 0, 0, .25); display: flex; flex-direction: column; }
.hd { display: flex; gap: .7rem; align-items: baseline; font-family: var(--font-mono); }
.n { color: var(--accent); font-size: .8rem; font-weight: 500; }
.t { font-size: 1rem; }
.fig { width: 100%; max-width: 23rem; height: auto; display: block; margin: .8rem auto .4rem; overflow: visible; }
.cap { font-family: var(--font-mono); font-size: .85rem; letter-spacing: .04em; text-align: center; opacity: .7; }

.ax { stroke: var(--ink); stroke-width: 1; opacity: .35; }
.ax-h { fill: var(--ink); opacity: .35; }
.axl { fill: var(--ink); font-family: var(--font-mono); font-size: 11px; opacity: .5; }
.pt { fill: var(--ink); opacity: .35; }
.dir { stroke: var(--accent); stroke-width: 2.4; stroke-linecap: round; }
.dir-h { fill: var(--accent); }
.lead-l { stroke: var(--ink); stroke-width: 1; stroke-dasharray: 3 3; opacity: .4; }
.lbl-box { fill: color-mix(in srgb, var(--accent) 14%, transparent); stroke: var(--accent); stroke-width: 1.3; }
.lbl-box.q { fill: none; stroke: var(--ink); stroke-dasharray: 4 3; opacity: .55; }
.lbl { fill: var(--accent); font-family: var(--font-mono); font-size: 14px; font-weight: 500; }
.lbl.q { fill: var(--ink); opacity: .7; }
</style>
