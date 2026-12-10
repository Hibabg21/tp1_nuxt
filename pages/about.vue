<template>
  <section class="stage relative overflow-hidden rounded-3xl px-4 py-16 text-white text-center">
    <span class="blob bg-fuchsia-500 -top-10 -left-10" />
    <span class="blob bg-cyan-400 -bottom-10 -right-10" style="animation-delay: -4s" />

    <div class="glass relative mx-auto max-w-xl rounded-3xl p-8" :style="tilt" @mousemove="move" @mouseleave="reset">
      <div class="avatar mx-auto w-28 h-28 rounded-full p-1">
        <div class="w-full h-full rounded-full bg-slate-900 grid place-items-center text-5xl font-bold">H</div>
      </div>
      <p class="mt-6 text-slate-300">Réalisé par</p>
      <h1 class="name text-6xl font-bold">BENGUARA Hiba</h1>
      <p class="mt-2 text-lg">Filière : Génie informatique</p>
      <p class="mt-6 text-slate-200">Application réalisée avec Nuxt 3 et Tailwind CSS dans le cadre du TP 1.</p>

      <div class="mt-8 flex flex-wrap justify-center gap-3">
        <button v-for="t in techs" :key="t.name" type="button"
          class="px-4 py-2 rounded-full border border-white/40 transition hover:-translate-y-1"
          :class="{ 'bg-white text-slate-900': active.name === t.name }"
          @click="active = t">
          {{ t.icon }} {{ t.name }}
        </button>
      </div>
      <Transition name="pop" mode="out-in">
        <p :key="active.name" class="mt-5 min-h-12 text-amber-300">{{ active.text }}</p>
      </Transition>
    </div>
  </section>
</template>

<script setup>
const techs = [
  { name: 'Nuxt 3', icon: '⚡', text: 'Le framework Vue qui crée les routes à partir du dossier pages.' },
  { name: 'Tailwind CSS', icon: '🎨', text: 'Des classes utilitaires pour créer le design directement dans le HTML.' },
  { name: 'Fake Store API', icon: '🛍️', text: "L'API qui fournit les produits de la boutique." }
]
const active = ref(techs[0])
const tilt = ref({})

function move (e) {
  const r = e.currentTarget.getBoundingClientRect()
  const x = (e.clientX - r.left) / r.width - 0.5
  const y = (e.clientY - r.top) / r.height - 0.5
  tilt.value = { transform: `perspective(900px) rotateY(${x * 10}deg) rotateX(${-y * 10}deg)` }
}
function reset () { tilt.value = {} }
</script>

<style scoped>
.stage { background: #0f172a; }
.blob { position: absolute; width: 18rem; height: 18rem; border-radius: 50%; filter: blur(60px); opacity: .6; animation: float 8s ease-in-out infinite; }
.glass { background: rgba(255,255,255,.08); border: 1px solid rgba(255,255,255,.2); backdrop-filter: blur(16px); transition: transform .15s; animation: enter .8s ease-out backwards; }
.avatar { background: conic-gradient(#fbbf24, #d946ef, #22d3ee, #fbbf24); animation: spin 4s linear infinite; }
.avatar > div { animation: spin 4s linear infinite reverse; }
.name { background: linear-gradient(90deg, #fbbf24, #f0abfc, #67e8f9, #fbbf24); background-size: 200% auto; -webkit-background-clip: text; background-clip: text; color: transparent; animation: shine 3s linear infinite; }
.pop-enter-active, .pop-leave-active { transition: .25s; }
.pop-enter-from, .pop-leave-to { opacity: 0; transform: translateY(10px); }
@keyframes float { 50% { transform: translate(40px, 30px) scale(1.2); } }
@keyframes spin { to { transform: rotate(360deg); } }
@keyframes shine { to { background-position: 200% center; } }
@keyframes enter { from { opacity: 0; transform: translateY(40px) scale(.95); } }
@media (prefers-reduced-motion: reduce) { * { animation: none !important; } }
</style>