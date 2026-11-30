<script setup lang="ts">
import { ref, onMounted, onBeforeUnmount } from 'vue'
// AlphaFold 3 en una figura: secuencia → AF3 → geometría final.
// Cada pocos segundos cambia la secuencia y, con ella, el plegamiento que AF3 "decide".
// Secuencias y plegamientos son ilustrativos (no son proteínas reales).

type P = [number, number]
type El = { t: 'H' | 'E' | 'L', d: string, arrow?: string }

// hélice: espiral entre a y b, proyectada (senoidal perpendicular al eje)
function H(a: P, b: P, turns = 5, amp = 9): El {
  const dx = b[0] - a[0], dy = b[1] - a[1], L = Math.hypot(dx, dy), nx = -dy / L, ny = dx / L
  let d = ''
  for (let k = 0; k <= 80; k++) {
    const u = k / 80, s = amp * Math.sin(u * turns * 2 * Math.PI)
    d += `${k ? 'L' : 'M'}${(a[0] + dx * u + nx * s).toFixed(1)},${(a[1] + dy * u + ny * s).toFixed(1)} `
  }
  return { t: 'H', d }
}
// hebra β: flecha ancha
function E(a: P, b: P): El {
  const dx = b[0] - a[0], dy = b[1] - a[1], L = Math.hypot(dx, dy), ux = dx / L, uy = dy / L, nx = -uy, ny = ux
  const c: P = [b[0] - ux * 14, b[1] - uy * 14]
  return {
    t: 'E', d: `M${a[0]},${a[1]} L${c[0]},${c[1]}`,
    arrow: `M${c[0] + nx * 10},${c[1] + ny * 10} L${b[0]},${b[1]} L${c[0] - nx * 10},${c[1] - ny * 10} Z`,
  }
}
// loop: curva suave
const Lp = (a: P, c: P, b: P): El => ({ t: 'L', d: `M${a[0]},${a[1]} Q${c[0]},${c[1]} ${b[0]},${b[1]}` })

const proteins = [
  { name: 'haz de hélices', color: 'var(--teal)', seq: 'MKELLEKAREAL', els: [
    H([680, 60], [680, 190]), Lp([680, 190], [710, 222], [740, 190]), H([740, 190], [740, 60]),
    Lp([740, 60], [770, 28], [800, 60]), H([800, 60], [800, 190]) ] },
  { name: 'hoja β', color: 'var(--sun)', seq: 'TKVTVYVEGNTY', els: [
    E([680, 70], [680, 182]), Lp([680, 182], [700, 212], [720, 182]), E([720, 182], [720, 70]),
    Lp([720, 70], [740, 40], [760, 70]), E([760, 70], [760, 182]), Lp([760, 182], [780, 212], [800, 182]), E([800, 182], [800, 70]) ] },
  { name: 'α / β', color: 'var(--coral)', seq: 'MSPEELAKRVTV', els: [
    H([660, 68], [820, 68], 6), Lp([820, 68], [865, 100], [820, 125]), E([820, 125], [668, 125]),
    Lp([668, 125], [625, 150], [668, 175]), E([668, 175], [822, 175]) ] },
  { name: 'triángulo de hélices', color: '#6fa8ff', seq: 'GSWLEELIKKAE', els: [
    H([670, 185], [735, 55], 5), Lp([735, 55], [742, 30], [762, 52]), H([762, 52], [830, 185], 5),
    Lp([830, 185], [850, 212], [815, 208]), H([815, 208], [690, 208], 4, 7) ] },
  { name: 'α + β', color: '#c58cff', seq: 'MNPDKVTYRIEV', els: [
    H([660, 190], [660, 60]), Lp([660, 60], [690, 26], [715, 62]), E([715, 62], [715, 182]),
    Lp([715, 182], [735, 212], [755, 182]), E([755, 182], [755, 62]), Lp([755, 62], [790, 26], [820, 60]), H([820, 60], [820, 190]) ] },
]

// color de cada aminoácido según su química, para que se note el cambio de secuencia
const KIND: Record<string, string> = {}
for (const a of 'AVLIMFWC') KIND[a] = 'hyd'   // hidrofóbicos
for (const a of 'STNQYH') KIND[a] = 'pol'     // polares
for (const a of 'KR') KIND[a] = 'pos'         // carga +
for (const a of 'DE') KIND[a] = 'neg'         // carga −
for (const a of 'GP') KIND[a] = 'spc'         // glicina / prolina

const cur = ref(0)
const pulse = ref(0)
let timer: ReturnType<typeof setInterval> | undefined
onMounted(() => {
  if (window.matchMedia?.('(prefers-reduced-motion: reduce)').matches) return
  timer = setInterval(() => { cur.value = (cur.value + 1) % proteins.length; pulse.value++ }, 2800)
})
onBeforeUnmount(() => clearInterval(timer))
</script>

<template>
  <svg viewBox="0 0 900 250" class="afc" role="img" aria-label="una secuencia de aminoácidos entra a AlphaFold 3, que decide la geometría final; la secuencia y la estructura cambian entre cinco ejemplos">
    <defs>
      <marker id="afc-ar" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto">
        <path d="M0,0 L10,5 L0,10 Z" class="ah" />
      </marker>
    </defs>

    <!-- secuencia -->
    <text x="30" y="96" class="lab">secuencia</text>
    <g v-for="(p, k) in proteins" :key="'s' + k" class="fade" :style="{ opacity: cur === k ? 1 : 0 }">
      <g v-for="(a, i) in p.seq" :key="i">
        <circle :cx="40 + (i % 6) * 26" :cy="120 + Math.floor(i / 6) * 28" r="11" class="bead" :class="'k-' + KIND[a]" />
        <text :x="40 + (i % 6) * 26" :y="124 + Math.floor(i / 6) * 28" class="aa" text-anchor="middle">{{ a }}</text>
      </g>
    </g>

    <!-- modelo -->
    <path d="M200,132 L352,132" class="flow" marker-end="url(#afc-ar)" />
    <rect x="360" y="86" width="170" height="92" rx="10" class="box" />
    <rect :key="pulse" x="360" y="86" width="170" height="92" rx="10" class="box-pulse" />
    <text x="445" y="128" class="ttl" text-anchor="middle">AlphaFold 3</text>
    <text x="445" y="152" class="sub" text-anchor="middle">pairformer → difusión</text>
    <path d="M538,132 L612,132" class="flow" marker-end="url(#afc-ar)" />

    <!-- geometría final -->
    <g v-for="(p, k) in proteins" :key="'p' + k" class="fade" :style="{ opacity: cur === k ? 1 : 0, '--pc': p.color }">
      <template v-for="(e, j) in p.els" :key="j">
        <path :d="e.d" class="edge" :class="'w-' + e.t" />
        <path :d="e.d" class="rib" :class="['w-' + e.t, 'c-' + e.t]" />
        <path v-if="e.arrow" :d="e.arrow" class="arrow" />
      </template>
      <text x="745" y="242" class="name" text-anchor="middle">{{ p.name }}</text>
    </g>
    <text x="745" y="16" class="lab" text-anchor="middle">geometría final</text>
  </svg>
</template>

<style scoped>
.afc { width: 100%; height: auto; display: block; overflow: visible; }
.lab { fill: var(--ink); opacity: .65; font-family: var(--font-mono); font-size: 12px; letter-spacing: .06em; }
.name { fill: var(--ink); opacity: .45; font-family: var(--font-mono); font-size: 11px; }
.fade { transition: opacity .6s ease; }

.bead { fill: var(--leaf); stroke: #07100c; stroke-width: 1.5; }
.k-hyd { fill: var(--sun); }
.k-pol { fill: var(--teal); }
.k-pos { fill: #6fa8ff; }
.k-neg { fill: var(--coral); }
.k-spc { fill: #cfc9b4; }
.aa { fill: #08130f; font-family: var(--font-mono); font-size: 10.5px; font-weight: 600; }

.flow { fill: none; stroke: var(--ink); stroke-width: 1.4; stroke-dasharray: 4 4; opacity: .55; }
.ah { fill: var(--ink); opacity: .7; }
.box { fill: rgba(0, 0, 0, .3); stroke: var(--accent); stroke-width: 1.5; filter: drop-shadow(0 0 10px var(--accent-soft)); }
.box-pulse { fill: none; stroke: var(--accent); stroke-width: 2; animation: pulse .9s ease-out forwards; transform-box: fill-box; transform-origin: center; }
@keyframes pulse { from { opacity: .9; transform: scale(1); } to { opacity: 0; transform: scale(1.12); } }
.ttl { fill: var(--accent); font-family: var(--font-mono); font-size: 19px; font-weight: 600; }
.sub { fill: var(--ink); opacity: .6; font-family: var(--font-mono); font-size: 11px; }

.edge, .rib { fill: none; stroke-linecap: round; stroke-linejoin: round; }
.edge { stroke: #07100c; }
.w-H.edge { stroke-width: 7.5; } .w-H.rib { stroke-width: 5; }
.w-E.edge { stroke-width: 11.5; } .w-E.rib { stroke-width: 9; stroke-linecap: butt; }
.w-L.edge { stroke-width: 4.5; } .w-L.rib { stroke-width: 2.5; }
.c-H { stroke: var(--pc); }
.c-E { stroke: color-mix(in srgb, var(--pc) 80%, white); }
.c-L { stroke: color-mix(in srgb, var(--pc) 45%, #cfc9b4); }
.arrow { fill: color-mix(in srgb, var(--pc) 80%, white); stroke: #07100c; stroke-width: 1; stroke-linejoin: round; }

@media (prefers-reduced-motion: reduce) { .box-pulse { display: none; } }
</style>
