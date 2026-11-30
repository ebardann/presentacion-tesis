<script setup lang="ts">
// Ejemplo de un resultado concreto (HIPOTÉTICO: valores ilustrativos, todavía no hay datos).
// Distancia Cβ–Cβ entre i y j en las coordenadas finales, por condición, contra el umbral τ = 8 Å.
const TAU = 8, MAX = 16
const rows = [
  { t: 'MSA profundo', d: 6.2, k: 'good' },
  { t: 'MSA superficial', d: 14.1, k: 'bad' },
  { t: 'patch · Z_ij, bloque ℓ', d: 7.1, k: 'patch' },
  { t: 'control · dirección aleatoria', d: 13.8, k: 'ctrl' },
  { t: 'ablación en MSA profundo', d: 12.6, k: 'ctrl' },
]
const X0 = 250, W = 560, RH = 46, Y0 = 34
const x = (d: number) => X0 + (d / MAX) * W
const ticks = [0, 4, 8, 12, 16]
const stats = [
  { v: '89 %', t: 'de la distancia recuperada' },
  { v: '0.98', t: 'lDDT fuera de (i, j)' },
  { v: '5 / 5', t: 'seeds con el mismo efecto' },
]
</script>

<template>
  <div class="ex">
    <svg viewBox="0 0 900 290" class="fig" role="img" aria-label="ejemplo hipotético: distancia entre i y j por condición; sólo el patch de Z_ij en el bloque ℓ recupera el contacto">
      <!-- eje y grilla -->
      <g v-for="t in ticks" :key="t">
        <line :x1="x(t)" :y1="Y0 - 10" :x2="x(t)" :y2="Y0 + rows.length * RH - 6" class="grid" />
        <text :x="x(t)" :y="Y0 + rows.length * RH + 12" class="tick" text-anchor="middle">{{ t }} Å</text>
      </g>
      <!-- zona de contacto y umbral -->
      <rect :x="X0" :y="Y0 - 10" :width="x(TAU) - X0" :height="rows.length * RH + 4" class="zone" />
      <line :x1="x(TAU)" :y1="Y0 - 16" :x2="x(TAU)" :y2="Y0 + rows.length * RH - 6" class="tau" />
      <text :x="x(TAU)" :y="Y0 - 20" class="tau-l" text-anchor="middle">τ = 8 Å · contacto</text>

      <!-- barras -->
      <g v-for="(r, i) in rows" :key="r.t">
        <text :x="X0 - 14" :y="Y0 + i * RH + 17" class="lab" :class="{ strong: r.k === 'patch' }" text-anchor="end">{{ r.t }}</text>
        <rect :x="X0" :y="Y0 + i * RH + 2" :width="x(r.d) - X0" height="22" rx="4" class="bar" :class="'b-' + r.k" />
        <!-- bajo τ: el valor va dentro de la barra (así la línea de τ no lo cruza) -->
        <text v-if="r.d < TAU" :x="x(r.d) - 10" :y="Y0 + i * RH + 18" class="val in" text-anchor="end">{{ r.d.toFixed(1) }} Å ✓</text>
        <text v-else :x="x(r.d) + 8" :y="Y0 + i * RH + 18" class="val">{{ r.d.toFixed(1) }} Å <tspan class="no">✗</tspan></text>
      </g>
      <text :x="X0 + W / 2" :y="Y0 + rows.length * RH + 32" class="axis" text-anchor="middle">d(i, j) · Cβ–Cβ en las coordenadas finales</text>
    </svg>

    <div class="stats">
      <div v-for="s in stats" :key="s.t" class="st"><span class="v">{{ s.v }}</span><span class="t">{{ s.t }}</span></div>
    </div>
  </div>
</template>

<style scoped>
.ex { display: flex; flex-direction: column; gap: 1rem; }
.fig { width: 100%; height: auto; display: block; overflow: visible; color: var(--ink); }
.grid { stroke: var(--ink); stroke-width: 1; opacity: .08; }
.tick { fill: var(--ink); font-family: var(--font-mono); font-size: 11px; opacity: .5; }
.axis { fill: var(--ink); font-family: var(--font-mono); font-size: 11.5px; opacity: .6; }
.zone { fill: var(--leaf); opacity: .06; }
.tau { stroke: var(--leaf); stroke-width: 1.5; stroke-dasharray: 4 4; }
.tau-l { fill: var(--leaf); font-family: var(--font-mono); font-size: 11.5px; }
.lab { fill: var(--ink); font-family: var(--font-mono); font-size: 13px; opacity: .8; }
.lab.strong { opacity: 1; font-weight: 600; }
.val { fill: var(--ink); font-family: var(--font-mono); font-size: 12.5px; }
.val.in { fill: #08130f; font-weight: 600; }
.ok { fill: var(--leaf); } .no { fill: var(--coral); }
.bar { stroke: var(--bg); stroke-width: 2; }
.b-good { fill: var(--leaf); }
.b-bad { fill: var(--coral); }
.b-patch { fill: var(--sun); filter: drop-shadow(0 0 8px rgba(255, 194, 75, .45)); }
.b-ctrl { fill: rgba(241, 236, 216, .3); }

.stats { display: grid; grid-template-columns: repeat(3, 1fr); gap: 1rem; }
.st { display: flex; flex-direction: column; align-items: center; gap: .15rem; padding-top: .6rem; border-top: 1px dashed var(--accent-soft); }
.st .v { font-size: 1.6rem; font-weight: 400; color: var(--accent); }
.st .t { font-family: var(--font-mono); font-size: .72rem; opacity: .7; }
</style>
