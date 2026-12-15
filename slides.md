---
theme: default
colorSchema: dark
routerMode: hash
title: Mecanismos causales dentro de AlphaFold 3
info: |
  Activation patching sobre un AlphaFold 3 congelado:
  de una característica interna a un cambio selectivo y reproducible en la geometría 3D final.
  Emilio Bardán · Diciembre 2026.
fonts:
  sans: Inter
  serif: Cinzel
  mono: IBM Plex Mono
  weights: '200,300,400,500,600'
drawings:
  persist: false
transition: fade
duration: 30min
layout: default
class: theme-solar tone-sun
---

<Cover
  kicker="Comunicación Profesional para Matemáticas Aplicadas"
  title="Mecanismos causales dentro de AlphaFold 3"
  subtitle="Activation patching para conectar una característica interna con la geometría 3D predicha"
  author="Emilio Bardán"
  :meta="['Presentación final', 'Diciembre 2026']"
/>

<!--
Completar en la portada: meta → universidad, docente, fecha.
Basado en el field assessment del 14 oct 2026 (assessment.pdf).
-->

---
class: theme-solar tone-leaf sum-slide
---

# Mecanismos causales de AlphaFold 3 vía activation patching

<div class="sum-sub">Resumen</div>

<p class="sum-lead">
AlphaFold 3 predice estructuras con gran precisión, pero no sabemos <b>cómo</b> lo decide.
Esta tesis interviene sus activaciones internas para encontrar <b>qué característica causa</b> un cambio concreto en la estructura 3D final.
</p>


<!--
Resumen en una frase: conectar una característica o vía interna de AF3 con un cambio selectivo y reproducible en las
coordenadas generadas por difusión (no sólo en el distograma).
Selectivo: cambia el contacto objetivo y el resto de la estructura se preserva.
Reproducible: se sostiene entre seeds, controles pareados y proteínas held-out.
Caso de estudio: un contacto (i, j) que aparece con MSA profundo y se pierde con MSA superficial; copiamos la
activación del run profundo al superficial y medimos si el contacto vuelve.
-->

---
class: theme-solar tone-teal toc-slide
---

# Índice

<TocMap class="toc-center" />

---
class: theme-solar tone-sun af-slide
clicks: 1
---

# El problema del plegamiento

<p class="lead">La secuencia de aminoácidos determina la estructura 3D de la proteína, pero <b>predecirla fue un problema abierto durante 50 años</b>.</p>

<AlphaFoldIntro class="af-center" />

<p class="note">La forma determina la función.</p>

<!--
Anfinsen (1961–1973, Nobel 1972): en condiciones fisiológicas, la secuencia contiene la información para el plegamiento.
Paradoja de Levinthal: una cadena no puede probar todas las conformaciones posibles, así que el plegamiento no es una
búsqueda aleatoria — pero eso no dice cómo predecir el resultado.
Brecha: cientos de millones de secuencias conocidas vs. ~200 mil estructuras experimentales en el PDB.
La animación: la cadena recta se pliega en una hélice α y una horquilla β (ilustrativa, no es una proteína real).
Al entrar se ve la cadena recta; el clic (avanzar) dispara el plegado. Clic sobre la figura para repetirlo.
-->

---
class: theme-solar tone-leaf af2-slide
---

# AlphaFold 3

<Slashes :items="['secuencia', 'estructura', 'all-atom']" />

<AfComplex class="af2-fig" />

<p class="note af2-key">Nobel de Química 2024</p>

---
class: theme-solar tone-sun mi-slide
clicks: 1
---

# Interpretabilidad <span v-click="1" class="mi-mech">mecanística</span>

<p class="lead lead-strong">Entrenamos a los modelos para que aprendan, pero <b>no decidimos qué aprenden</b>.</p>

<BehavMech class="mi-push" />

<p class="note refs">Barez et al. · Understanding AI from the Inside · §4.1</p>

---
class: theme-solar tone-leaf fd-slide
---

# ¿Qué es una característica?

<FeatureDefs class="fd-center" />

<p class="fd-key">Una <b>unidad fundamental de representación</b>.</p>

<!--
La interpretabilidad mecanística busca entender características, idealmente asociadas a conceptos interpretables por humanos.
Visión tradicional (Bishop, 2006): un atributo de los datos de entrada, con significado semántico.
Visión amplia: cualquier propiedad medible de un fenómeno, aunque no sea interpretable por humanos; basta que la red la perciba.
Ilustración: cada punto es una activación en el espacio de neuronas (n₁, n₂); la característica es una dirección.
Todavía no hay una definición consensuada, pero sí en que es la unidad fundamental de representación.
-->

---
class: theme-solar tone-teal two-slide
---

# Dos enfoques

<Slashes :items="['desde la red',  'desde las características']" />

<TwoApproaches class="two-center" />


---
class: theme-solar tone-leaf
---

# Activation patching

<Slashes :items="['contrast pairs', 'patch', 'localizar']" />

<div style="margin-top:-.4rem">
<div class="box hot"><h3>Idea clave: contrast pairs</h3><p>Prompts lo más parecidos posible, <b>salvo</b> la propiedad que nos importa → el patch aísla solo esa diferencia.</p></div>
</div>

<ContrastPatching class="mt-3" />

<p class="note refs mt-2">Ejemplo en un LLM · h' = h_B + m ⊙ (h_A − h_B) · m = token del nombre, capa ℓ · variantes: ablación, rescate, steering</p>

---
class: theme-solar tone-violet ts-slide
---

# Tesis

<p class="ts-quote">
Usar <b>activation patching</b> sobre un <b>AlphaFold 3 congelado</b> para conectar
<b>una característica o vía interna</b> con un <b>cambio selectivo y reproducible</b>
en las coordenadas 3D generadas por difusión.
</p>

<ThesisStrip class="ts-strip" />

<!--
El assessment lo identifica como la oportunidad abierta más fuerte en MI de predictores de estructura (p.5).
selectivo: cambia la propiedad objetivo · el resto de la estructura se preserva.
reproducible: se sostiene entre seeds, controles pareados y proteínas held-out.
-->

---
class: theme-solar tone-teal mot-slide
transition: view-transition
---

# Motivación

<Motivaciones class="mot-center" />

<!--
01 Interpretabilidad: entrenamos a los modelos para que aprendan pero no decidimos qué aprenden; la brecha
entre lo que hacen y lo que entendemos crece con la escala (Barez et al.). La MI busca el cómo: afirmaciones causales.
02 AlphaFold 3: predicción all-atom de complejos (proteínas, ácidos nucleicos, ligandos, modificaciones).
Base para diseño de fármacos y enzimas; Nobel de Química 2024 (Hassabis, Jumper; con Baker). Si se usa para decidir,
importa saber en qué evidencia interna se apoya cada predicción.
03 La brecha: AlphaInterp (Feldman & Skolnick 2026) edita el pair final y cambia la entropía del distograma, no las
coordenadas de difusión. Pair scaling (Suzuki & Amagasa 2026) es una perilla global que edita todas las características a la vez.
SAEs en proteínas (PairSAE, InterPLM) descubren características pero casi no intervienen. Esa es la oportunidad (assessment p.5).
-->

---
class: theme-solar tone-sun gap-slide
transition: view-transition
---

# La brecha de interpretabilidad

<MotTrack :active="1" />

<InterpGap class="gap-center" />

<p class="note refs">Barez et al. · Understanding AI from the Inside · §1</p>

<!--
Interpretability gap: la disparidad entre lo que los modelos hacen (capacidades y comportamientos)
y lo que entendemos de cómo lo hacen (sus mecanismos internos). Al escalar, la brecha tiende a crecer:
razonamiento que no podemos rastrear, comportamientos engañosos sin detectar, garantías de seguridad
construidas sobre una comprensión incompleta.
-->

---
class: theme-solar tone-leaf imp-slide
transition: view-transition
---

# Si entendiéramos AlphaFold

<MotTrack :active="2" />

<AfImplications class="imp-center" />

<p class="note imp-key">Cada predicción con su <b>porqué</b></p>

<!--
Qué cambiaría si entendiéramos el cómputo de AF3 por completo:
Precisión: si sabemos por qué falla una predicción (poca evidencia en el MSA, template engañoso, una vía interna que
no se activa) podemos corregir la causa en el input o en el modelo, en vez de sólo muestrear más. Ojo: pLDDT/PAE son
confianza, no precisión.
Control: intervenir a propósito — cambiar un contacto, recuperar un estado alternativo — en vez de perillas globales
(pair scaling) o más samples.
Diseño de fármacos: AF3 predice complejos proteína–ligando; entender qué evidencia interna sostiene una pose
(y cuándo es una alucinación con confianza alta) permitiría priorizar mejores candidatos antes de sintetizarlos.
Descubrimiento: si el modelo aprendió reglas geométricas útiles, extraerlas como hipótesis — que hay que verificar
experimentalmente: un mecanismo del predictor no es la física del plegamiento.
-->

---
class: theme-solar tone-coral pw-slide
---

# Trabajo previo

<MotTrack :active="3" />

<PriorWork class="pw-center" />

<p class="note pw-key">Nadie conecta una característica <b>localizada</b> con las <b>coordenadas 3D</b> finales.</p>

<!--
InterPLM · Adams et al. · ESM-2: características interpretables en PLMs; sobre el lenguaje, no el plegador.
PairSAE · Migliorini et al. 2026 · Boltz-2: SAE sobre pair comprimido, características alineadas con anotaciones; sin intervenciones, sin MSAs.
SAEFold · Parsan et al. 2025 · ESMFold: edit SAE aumenta accesibilidad al solvente; ¿estado válido o daño / desorden? (por eso coords = parcial).
AlphaInterp · Feldman & Skolnick 2026 · AF3: probes en H y Z; edits PCA del pair final cambian la entropía del distograma, no las coordenadas de difusión.
Pair scaling · Suzuki & Amagasa 2026 · AF3 + Boltz-2: escalar Z amplía el sampling y recupera estados alternativos (86 proteínas); perilla global, edita todas las características a la vez.
El descubrimiento de características está más maduro que la explicación a nivel circuito. Contribución: explicar un efecto selectivo y su transmisión, con held-out y controles.
-->

---
class: theme-solar tone-teal dp-slide
---

# Diseño principal

<ContactGlyph />

<PatchingRuns class="dp-center" />

<!--
Contacto: Cβ–Cβ, τ = 8 Å, medido en las coordenadas finales (difusión), no en el distograma.
-->

---
class: theme-solar tone-teal iv-slide
---

# La intervención

<div class="iv">

<div class="iv-step">

$$f(x) = \underbrace{g}_{\mathclap{\textcolor{#3fd9c7}{\text{resto de AF3}}}}\;\;\big(\underbrace{h(x)}_{\textcolor{#3fd9c7}{Z_\ell}}\big)$$

</div>

<div v-click class="iv-step iv-patch">

$$\textcolor{#ffc24b}{h'} = \underbrace{h_{\text{target}}}_{\mathclap{\textcolor{#3fd9c7}{\text{MSA superficial}}}} \;\;+\;\; \underbrace{m}_{\textcolor{#3fd9c7}{(i,\,j)}} \odot \;\big(\underbrace{h_{\text{source}}}_{\mathclap{\textcolor{#3fd9c7}{\text{MSA profundo}}}} - h_{\text{target}}\big)$$

</div>

<div v-click class="iv-cmp">
<div class="c bad">

$g(h) \;\rightarrow\; d_{ij} > \tau$

</div>
<div class="vs">vs</div>
<div class="c good">

$g(\textcolor{#ffc24b}{h'}) \;\rightarrow\; d_{ij} < \tau\ ?$

</div>
</div>

</div>

<!--
f se escribe como composición: h es la activación en el punto que intervenimos (Z en el bloque ℓ, en un recycle),
g es todo lo que viene después (el resto del Pairformer y la difusión, que genera las coordenadas).
Click 1: reemplazamos h por h'. h' es la activación de la corrida "mala" (MSA superficial) a la que le copiamos,
sólo donde m = 1, la de la corrida "buena" (MSA profundo). m selecciona pares (i, j), canales, bloque y recycle.
Click 2: comparamos g(h) con g(h'): misma entrada, misma seed; lo único distinto es h'. Si el contacto vuelve y el
resto de la estructura no cambia, esa parte de h es causal para el contacto.
-->

---
class: theme-solar tone-sun er-slide
---

# Resultado esperado

<script setup>
import ExpectedResult from './components/ExpectedResult.vue'
</script>

<ExpectedResult class="er-center" />

<!--
Niveles de evidencia (assessment p.3). Cada afirmación dice a cuál llega.
Decodificable: un probe lee el contacto desde Z_ij. No es causal.
Causal: copiar la característica del run con MSA profundo al run con MSA superficial devuelve el contacto en las
coordenadas finales (no sólo en el distograma), y la ablación lo quita; el rescate lo restaura.
Mecanístico: path patching muestra por qué bloques / componentes (triangle updates vs attention) viaja la señal
hasta la difusión.
Selectivo: el resto de la estructura queda intacto (lDDT fuera de (i, j)). Reproducible: seeds, controles de igual
norma y proteínas held-out.
Criterio de éxito (p.16): la explicación predice cuándo funciona la intervención, cuándo falla y qué queda intacto.
-->

---
class: theme-solar tone-sun ex-slide
---

# Ejemplo de resultado

<script setup>
import ExampleResult from './components/ExampleResult.vue'
</script>

<p class="note ex-tag">ejemplo hipotético · valores ilustrativos</p>

<div class="ex-unit"><b>Å</b> · ångström<br/>1 Å = 0.1 nm = 10⁻¹⁰ m</div>

<ExampleResult class="ex-center" />

<!--
Así se vería un resultado positivo para un contacto (i, j) de una proteína. Los números son ilustrativos: todavía no
hay datos (falta acceso a la GPU).
Con MSA profundo el contacto está (6.2 Å < τ); con MSA superficial se pierde (14.1 Å).
Copiar Z_ij en el bloque ℓ desde la corrida profunda a la superficial lo devuelve (7.1 Å): recupera ~89 % de la
distancia, (14.1 − 7.1) / (14.1 − 6.2).
Controles: una dirección aleatoria de igual norma no lo recupera (13.8 Å) → no es daño genérico; la ablación en la
corrida profunda lo rompe (12.6 Å) → la característica es necesaria, no sólo suficiente.
Selectivo: lDDT fuera de (i, j) ≈ 0.98, el resto de la estructura no cambia. Reproducible: mismo efecto en 5 / 5 seeds.
Nivel de evidencia: causal. Para llegar a mecanístico falta path patching.
-->

---
class: theme-solar tone-coral dl-slide
---

# Discusión y limitaciones

<script setup>
import Limitations from './components/Limitations.vue'
</script>

<Limitations class="dl-center" />

<!--
Riesgo principal (assessment p.16): que la información esté repartida en muchos componentes. Aun así es un resultado:
mostraría que no hay un atajo localizado y acotaría dónde no está.
Un mecanismo dentro del predictor describe al predictor (p.4–5); las hipótesis biológicas se verifican aparte.
Controles: no-change patch bit a bit, edits random de igual norma, baseline de pair scaling global (p.7).
Leakage (p.11): una fecha de liberación posterior no excluye homólogos cercanos en el entrenamiento.
Storage (p.15): N=512, fp16 → 64 MiB por tensor, 48 capas → 3 GiB por recycle, 10 recycles → 30 GiB. Capturar
sólo lugares seleccionados.
Licencia (p.9): revisar términos para activaciones guardadas o SAEs derivados.
-->

---
class: theme-solar tone-teal cc-slide
---

# Conclusión

<p class="cc-quote">
Conectar <b>una característica interna</b> de AlphaFold 3 con un <b>cambio selectivo</b> en la <b>estructura 3D final</b>:
pasar de <i>qué</i> predice a <i>cómo</i> lo decide.
</p>

<p class="note cc-caveat">Alcance: "AF3 usa la característica x para acercar i y j" ≠ "así se pliega la proteína". El mecanismo describe al predictor, no la biología.</p>


---
layout: center
class: theme-solar tone-teal text-center
---

<GlitchBg image="closing-bg-solar.png" still :opacity="0.35" :dim="0.75" />

<h1 class="closing-title">Gracias</h1>

<p class="closing-sub">¿Preguntas?</p>

<p class="closing-author">Emilio Bardán · Mecanismos causales dentro de AlphaFold 3</p>
