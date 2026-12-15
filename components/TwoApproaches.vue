<script setup lang="ts">
// Dos enfoques de interpretabilidad mecanística, dibujados con la misma escalera de tres niveles
// (concepto · intermedio · neuronas) para que se lea la dirección:
// A · bottom-up: se parte de las neuronas, se arma un circuito y se sube hasta un concepto (todavía "?").
// B · top-down: se parte de un concepto hipotetizado, se baja a una característica (SAE / probe) y se ubica en las neuronas.

const Y = { top: 30, mid: 90, bot: 148 }
const neurons = Array.from({ length: 10 }, (_, k) => 128 + k * 22)

// --- A · bottom-up ---
const aHot = [2, 4, 7]
const aMid = [{ x: 182, from: [1, 2, 4] }, { x: 266, from: [4, 7, 8] }]
const aFaint = aMid.flatMap(m => neurons.map(x => ({ x1: x, y1: Y.bot - 6, x2: m.x, y2: Y.mid + 6 })))
const aHotE = [
  { x1: neurons[2], y1: Y.bot - 6, x2: 182, y2: Y.mid + 6 }, { x1: neurons[4], y1: Y.bot - 6, x2: 182, y2: Y.mid + 6 },
  { x1: neurons[4], y1: Y.bot - 6, x2: 266, y2: Y.mid + 6 }, { x1: neurons[7], y1: Y.bot - 6, x2: 266, y2: Y.mid + 6 },
  { x1: 182, y1: Y.mid - 6, x2: 224, y2: Y.top + 14 }, { x1: 266, y1: Y.mid - 6, x2: 224, y2: Y.top + 14 },
]
const aPaths = [
  `M${neurons[2]},${Y.bot} L182,${Y.mid} L224,${Y.top + 14}`,
  `M${neurons[7]},${Y.bot} L266,${Y.mid} L224,${Y.top + 14}`,
]

// --- B · top-down ---
const atoms = Array.from({ length: 7 }, (_, k) => 158 + k * 22)
const atomHot = 3
// la característica se reparte en varias neuronas con distinta intensidad (superposición)
const bW = [0.15, 0.55, 0.1, 0.9, 0.3, 0.7, 0.1, 0.45, 0.2, 0.1]
const bPaths = [3, 5, 1].map(k => `M224,${Y.top + 14} L${atoms[atomHot]},${Y.mid} L${neurons[k]},${Y.bot}`)
</script>

<template>
  <div class="ta">
    <!-- A · bottom-up -->
    <div class="panel">
      <div class="hd"><span class="n">01</span><span class="t">Ciencia normal sobre la red</span></div>
      <div class="tag">bottom-up · desde el modelo</div>
      <svg viewBox="0 0 380 170" class="fig" aria-label="bottom-up: desde las neuronas se arma un circuito y se sube hasta un concepto">
        <defs>
          <marker id="ta-up" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="fa" /></marker>
        </defs>
        <!-- eje de dirección -->
        <line x1="24" :y1="Y.bot + 8" x2="24" :y2="Y.top - 6" class="axis" marker-end="url(#ta-up)" />
        <text x="40" :y="Y.top + 4" class="lv">concepto</text>
        <text x="40" :y="Y.mid + 4" class="lv">circuito</text>
        <text x="40" :y="Y.bot + 4" class="lv">neuronas</text>

        <!-- red -->
        <line v-for="(e, i) in aFaint" :key="'f' + i" v-bind="e" class="e" />
        <line v-for="(e, i) in aHotE" :key="'h' + i" v-bind="e" class="eh" />
        <circle v-for="(x, k) in neurons" :key="'n' + k" :cx="x" :cy="Y.bot" r="6" :class="aHot.includes(k) ? 'nh' : 'n'" />
        <circle v-for="m in aMid" :key="m.x" :cx="m.x" :cy="Y.mid" r="7" class="nh" />
        <!-- lupa sobre las neuronas -->
        <circle :cx="neurons[4]" :cy="Y.bot" r="15" class="lens" />
        <line :x1="neurons[4] + 11" :y1="Y.bot + 11" :x2="neurons[4] + 21" :y2="Y.bot + 21" class="lens-h" />

        <!-- concepto: aún desconocido -->
        <rect x="174" :y="Y.top - 16" width="100" height="30" rx="15" class="concept-q" />
        <text x="224" :y="Y.top + 4" class="cq" text-anchor="middle">¿concepto?</text>

        <!-- señal subiendo -->
        <circle v-for="(p, i) in aPaths" :key="'p' + i" r="3.5" class="pulse">
          <animateMotion dur="2.4s" :begin="`${i * 1.2}s`" repeatCount="indefinite" :path="p" />
        </circle>
      </svg>
      <p>Partir de neuronas y circuitos y <b>subir</b> hasta el concepto.</p>
    </div>

    <!-- B · top-down -->
    <div class="panel">
      <div class="hd"><span class="n">02</span><span class="t">Partir de una hipótesis</span></div>
      <div class="tag">top-down · desde la hipótesis</div>
      <svg viewBox="0 0 380 170" class="fig" aria-label="top-down: desde un concepto hipotetizado se baja a una característica y se la ubica en las neuronas">
        <defs>
          <marker id="ta-dn" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="fa" /></marker>
        </defs>
        <line x1="24" :y1="Y.top - 8" x2="24" :y2="Y.bot + 6" class="axis" marker-end="url(#ta-dn)" />
        <text x="40" :y="Y.top + 4" class="lv">hipótesis</text>
        <text x="40" :y="Y.mid + 4" class="lv">característica</text>
        <text x="40" :y="Y.bot + 4" class="lv">neuronas</text>

        <!-- concepto conocido de antemano -->
        <rect x="174" :y="Y.top - 16" width="100" height="30" rx="15" class="concept" />
        <text x="224" :y="Y.top + 4" class="cc" text-anchor="middle">contacto i–j</text>

        <!-- diccionario de características (SAE / probe) -->
        <line x1="224" :y1="Y.top + 14" :x2="atoms[atomHot]" :y2="Y.mid - 8" class="eh" />
        <rect v-for="(x, k) in atoms" :key="'a' + k" :x="x - 8" :y="Y.mid - 8" width="16" height="16" rx="3" :class="k === atomHot ? 'atom-h' : 'atom'" />
        <text :x="atoms[6] + 18" :y="Y.mid + 4" class="lv dim">SAE · probe</text>

        <!-- la característica se reparte en las neuronas -->
        <line v-for="(x, k) in neurons" :key="'b' + k" :x1="atoms[atomHot]" :y1="Y.mid + 8" :x2="x" :y2="Y.bot - 6" class="eh" :style="{ opacity: bW[k] }" />
        <circle v-for="(x, k) in neurons" :key="'m' + k" :cx="x" :cy="Y.bot" r="6" class="n" />
        <circle v-for="(x, k) in neurons" :key="'mh' + k" :cx="x" :cy="Y.bot" r="6" class="nh" :style="{ opacity: bW[k] }" />

        <!-- señal bajando -->
        <circle v-for="(p, i) in bPaths" :key="'q' + i" r="3.5" class="pulse">
          <animateMotion dur="2.4s" :begin="`${i * 0.8}s`" repeatCount="indefinite" :path="p" />
        </circle>
      </svg>
      <p>Partir de un concepto hipotetizado y <b>bajar</b> a buscarlo en la red.</p>
    </div>
  </div>
</template>

<style scoped>
.ta { display: grid; grid-template-columns: 1fr 1fr; gap: 1.6rem; }
.panel { border: 1px solid var(--accent-soft); border-radius: 6px; padding: 1.2rem 1.3rem 1.1rem; background: rgba(0, 0, 0, .25); }
.hd { display: flex; gap: .7rem; align-items: baseline; font-family: var(--font-mono); }
.n { color: var(--accent); font-size: .8rem; font-weight: 500; }
.t { font-size: 1rem; }
.tag { font-family: var(--font-mono); font-size: .68rem; letter-spacing: .08em; opacity: .5; margin: .15rem 0 1rem 1.75rem; }
.fig { width: 100%; height: auto; display: block; overflow: visible; color: var(--ink); }
.panel p { font-size: .95rem !important; line-height: 1.45 !important; margin: 1.1rem 0 .1rem; opacity: .9; text-align: center; }

.axis { stroke: var(--accent); stroke-width: 2; stroke-dasharray: 5 4; animation: flow 1s linear infinite; }
@keyframes flow { to { stroke-dashoffset: -9; } }
.fa { fill: var(--accent); }
.lv { fill: currentColor; font-family: var(--font-mono); font-size: 10px; opacity: .55; }
.lv.dim { opacity: .4; }

.e { stroke: var(--ink); stroke-width: .5; opacity: .1; }
.eh { stroke: var(--accent); stroke-width: 1.8; }
circle.n { fill: var(--bg); stroke: var(--ink); stroke-width: 1; opacity: .45; }
.nh { fill: var(--accent); filter: drop-shadow(0 0 4px var(--accent)); }
.lens { fill: rgba(63, 217, 199, .08); stroke: var(--teal); stroke-width: 1.6; }
.lens-h { stroke: var(--teal); stroke-width: 3; stroke-linecap: round; }

.concept-q { fill: none; stroke: var(--ink); stroke-width: 1.2; stroke-dasharray: 4 3; opacity: .6; }
.cq { fill: var(--ink); font-family: var(--font-mono); font-size: 11px; opacity: .7; }
.concept { fill: rgba(63, 217, 199, .15); stroke: var(--teal); stroke-width: 1.4; filter: drop-shadow(0 0 6px rgba(63, 217, 199, .4)); }
.cc { fill: var(--teal); font-family: var(--font-mono); font-size: 11px; font-weight: 500; }

.atom { fill: rgba(255, 194, 75, .06); stroke: var(--accent); stroke-width: 1; opacity: .5; }
.atom-h { fill: var(--accent); stroke: var(--accent); filter: drop-shadow(0 0 5px var(--accent)); }

.pulse { fill: var(--ink); filter: drop-shadow(0 0 5px var(--ink)); }
@media (prefers-reduced-motion: reduce) { .axis { animation: none; } }
</style>
