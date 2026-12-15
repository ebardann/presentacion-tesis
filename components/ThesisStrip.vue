<script setup lang="ts">
// Tesis en tres íconos: AF3 congelado → intervenir una característica → cambio en la geometría 3D.
const N = 5, S = 15
const grid = Array.from({ length: N * N }, (_, k) => ({ x: 450 - (N * S) / 2 + (k % N) * S, y: 28 + Math.floor(k / N) * S }))
const HOT = 8
</script>

<template>
  <svg class="ts" viewBox="66 12 784 132" role="img" aria-label="AF3 congelado, intervenir una característica, cambio en la geometría 3D">
    <defs>
      <marker id="ts-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto">
        <path d="M0,0 L10,5 L0,10 z" class="ah" />
      </marker>
    </defs>

    <!-- 1 · AF3 congelado -->
    <rect x="100" y="28" width="100" height="74" rx="8" class="box" />
    <text x="150" y="72" class="af" text-anchor="middle">AF3</text>
    <g transform="translate(194,22)" class="lock">
      <path d="M-6,0 V-5 A6,6 0 0 1 6,-5 V0" />
      <rect x="-9" y="0" width="18" height="13" rx="2" />
    </g>
    <text x="150" y="134" class="lab" text-anchor="middle">AF3 congelado</text>

    <line x1="236" y1="65" x2="372" y2="65" class="flow" marker-end="url(#ts-arr)" />

    <!-- 2 · intervenir una característica -->
    <rect v-for="(g, k) in grid" :key="k" :x="g.x" :y="g.y" width="12" height="12" rx="2" :class="k === HOT ? 'hot' : 'cell'" />
    <circle :cx="grid[HOT].x + 6" :cy="grid[HOT].y + 6" r="10" class="ring" />
    <text x="450" y="134" class="lab" text-anchor="middle">intervenir una característica</text>

    <line x1="528" y1="65" x2="664" y2="65" class="flow" marker-end="url(#ts-arr)" />

    <!-- 3 · cambio en la geometría -->
    <path d="M700,40 L780,40 C812,40 812,90 780,90 L700,90" class="chain" />
    <line x1="730" y1="46" x2="730" y2="84" class="d" />
    <circle cx="730" cy="40" r="6" class="res" />
    <circle cx="730" cy="90" r="6" class="res" />
    <text x="716" y="30" class="ij">i</text>
    <text x="716" y="110" class="ij">j</text>
    <text x="750" y="134" class="lab" text-anchor="middle">cambio en la geometría 3D</text>
  </svg>
</template>

<style scoped>
.ts { width: 100%; max-width: 60rem; margin: 0 auto; height: auto; display: block; color: var(--ink); overflow: visible; }
.lab { fill: currentColor; font-family: var(--font-mono); font-size: 14px; opacity: .8; }
.box { fill: rgba(0, 0, 0, .3); stroke: var(--ink); stroke-width: 1.4; opacity: .8; }
.af { fill: currentColor; font-family: var(--font-mono); font-size: 20px; font-weight: 500; }
.lock { fill: var(--bg); stroke: var(--accent); stroke-width: 2; }
.flow { stroke: var(--accent); stroke-width: 1.6; stroke-dasharray: 5 5; opacity: .7; }
.ah { fill: var(--accent); }
.cell { fill: var(--ink); opacity: .14; }
.hot { fill: var(--accent); filter: drop-shadow(0 0 6px var(--accent)); }
.ring { fill: none; stroke: var(--accent); stroke-width: 1.5; animation: ring 2s ease-out infinite; transform-box: fill-box; transform-origin: center; }
@keyframes ring { from { opacity: .9; transform: scale(.6); } to { opacity: 0; transform: scale(1.8); } }
.chain { fill: none; stroke: var(--ink); stroke-width: 4; stroke-linecap: round; opacity: .55; }
.res { fill: var(--accent); filter: drop-shadow(0 0 5px var(--accent)); }
.d { stroke: var(--accent); stroke-width: 1.6; stroke-dasharray: 4 4; }
.ij { fill: var(--accent); font-family: var(--font-mono); font-size: 13px; font-style: italic; }
@media (prefers-reduced-motion: reduce) { .ring { animation: none; } }
</style>
