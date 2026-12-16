<script setup lang="ts">
// Primer resultado medido (11-12 dic 2026, A100): probe lineal sobre z_ij -> contacto Cb-Cb < 8 A en 1UBQ.
// Valores anclados del research log: r0 = 0.70 en l0, ~0.89 hacia l15, meseta 0.84-0.90 hasta l47; r10 = 0.997 plano.
// La curva entre anclas es ESQUEMATICA: sustituir por figures/contact_auc_r00_r10.png antes de presentar.
const r0 = [[0, .70], [3, .77], [6, .82], [9, .855], [12, .878], [15, .89]]
const PLAT = { from: 15, to: 47, lo: .84, hi: .90 }
const R10 = .997

const X0 = 90, X1 = 760, Y0 = 26, Y1 = 250
const YMIN = .6, YMAX = 1.02
const px = (l: number) => X0 + (l / 47) * (X1 - X0)
const py = (a: number) => Y1 - ((a - YMIN) / (YMAX - YMIN)) * (Y1 - Y0)
const path = (pts: number[][]) => pts.map((p, i) => `${i ? 'L' : 'M'}${px(p[0]).toFixed(1)},${py(p[1]).toFixed(1)}`).join(' ')
const yticks = [.6, .7, .8, .9, 1]
</script>

<template>
  <div class="pr">
    <svg viewBox="0 0 800 300" class="fig" role="img"
      aria-label="acierto al leer el contacto frente a lo avanzado del cálculo interno. En la primera pasada sube de 0.70 al inicio a cerca de 0.89 hacia un tercio del recorrido, y a partir de ahí ya no mejora. Después de diez repasos el acierto es casi perfecto desde el principio.">
      <!-- rejilla -->
      <g v-for="t in yticks" :key="t">
        <line :x1="X0" :y1="py(t)" :x2="X1" :y2="py(t)" class="grid" />
        <text :x="X0 - 12" :y="py(t) + 4" class="tick" text-anchor="end">{{ t.toFixed(1) }}</text>
      </g>
      <text :x="X0 - 12" :y="py(1) - 16" class="tick" text-anchor="end">acierto</text>
      <text :x="X0 - 12" :y="py(.6) + 22" class="tick faint" text-anchor="end">0.5 = al azar</text>

      <!-- recycle 10: plano en el techo -->
      <line :x1="X0" :y1="py(R10)" :x2="X1" :y2="py(R10)" class="ln r10" />
      <text :x="X1 - 6" :y="py(R10) - 11" class="lbl r10" text-anchor="end">después de 10 repasos · casi perfecto de principio a fin</text>

      <!-- recycle 0: subida + meseta medida (banda 0.84-0.90) -->
      <rect :x="px(PLAT.from)" :y="py(PLAT.hi)" :width="px(PLAT.to) - px(PLAT.from)" :height="py(PLAT.lo) - py(PLAT.hi)" class="band" />
      <text :x="(px(PLAT.from) + px(PLAT.to)) / 2" :y="py(PLAT.lo) + 17" class="lbl r0" text-anchor="middle">a partir de aquí ya no mejora</text>
      <path :d="path(r0)" class="ln r0" />
      <text :x="px(5)" :y="py(.74) + 20" class="lbl r0">en la primera pasada</text>

      <circle :cx="px(0)" :cy="py(.70)" r="4.5" class="dot r0" />
      <text :x="px(0) + 11" :y="py(.70) + 5" class="val r0">0.70</text>
      <circle :cx="px(15)" :cy="py(.89)" r="4.5" class="dot r0" />
      <text :x="px(15) + 10" :y="py(.89) - 10" class="val r0">0.89</text>

      <!-- eje x -->
      <line :x1="px(15)" :y1="py(.89)" :x2="px(15)" :y2="Y1" class="mark" />
      <line :x1="X0" :y1="Y1" :x2="X1" :y2="Y1" class="axis-l" />
      <text :x="X0" :y="Y1 + 20" class="tick" text-anchor="middle">inicio</text>
      <text :x="px(15)" :y="Y1 + 20" class="tick hot" text-anchor="middle">un tercio</text>
      <text :x="X1" :y="Y1 + 20" class="tick" text-anchor="middle">final</text>
      <text :x="(X0 + X1) / 2" :y="Y1 + 40" class="axis" text-anchor="middle">cómo de avanzado está el cálculo interno · 48 pasos</text>
    </svg>

    <p class="read">
      El modelo sabe qué piezas se tocan ya en el <b>primer tercio</b> del cálculo. Lo que afina esa respuesta no es
      pensar más hondo, sino <b>repasar</b>.
    </p>
    <p class="caveat">resultado preliminar · una sola proteína · falta repetirlo</p>
  </div>
</template>

<style scoped>
.pr { display: flex; flex-direction: column; }
.fig { width: 100%; height: auto; display: block; overflow: visible; }

.grid { stroke: var(--ink); stroke-width: 1; opacity: .08; }
.axis-l { stroke: var(--ink); stroke-width: 1; opacity: .25; }
.mark { stroke: var(--sun); stroke-width: 1; stroke-dasharray: 3 3; opacity: .35; }
.tick { fill: var(--ink); font-family: var(--font-mono); font-size: 12px; opacity: .5; }
.tick.hot { fill: var(--sun); opacity: .9; }
.tick.faint { opacity: .35; font-size: 11px; }
.axis { fill: var(--ink); font-family: var(--font-mono); font-size: 12.5px; opacity: .6; }

.ln { fill: none; stroke-width: 2.5; stroke-linejoin: round; stroke-linecap: round; }
.ln.r0 { stroke: var(--sun); }
.ln.r10 { stroke: var(--teal); }
.band { fill: var(--sun); opacity: .13; }
.dot.r0 { fill: var(--sun); }
.val { font-family: var(--font-mono); font-size: 13px; font-weight: 500; }
.val.r0 { fill: var(--sun); }
.lbl { font-family: var(--font-mono); font-size: 12.5px; }
.lbl.r0 { fill: var(--sun); opacity: .85; }
.lbl.r10 { fill: var(--teal); opacity: .9; }

.read { margin: .9rem 0 0; font-size: 1.05rem; font-weight: 300; line-height: 1.45; }
.read b { color: var(--accent); font-weight: 500; }
.caveat { margin: .5rem 0 0; font-family: var(--font-mono); font-size: .76rem; opacity: .55; line-height: 1.4; }
</style>
