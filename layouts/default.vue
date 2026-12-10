<template>
  <div class="min-h-screen">
    <header class="bg-slate-900 text-white">
      <nav class="max-w-6xl mx-auto p-4 flex flex-wrap gap-3 justify-between items-center">
        <NuxtLink to="/" class="text-xl font-bold">Nuxt Store</NuxtLink>
        <ul class="flex gap-2">
          <li v-for="l in links" :key="l.to">
            <NuxtLink :to="l.to" class="item flex items-center gap-2 px-3 py-2 rounded-full text-slate-300 hover:bg-white/10">
              <svg class="icon w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                <path :d="l.icon" />
              </svg>
              {{ l.label }}
            </NuxtLink>
          </li>
        </ul>
      </nav>
    </header>
    <main class="max-w-6xl mx-auto px-4 py-8">
      <slot />
    </main>
  </div>
</template>

<script setup>
const links = [
  { to: '/', label: 'Accueil', icon: 'M3 11l9-8 9 8M5 10v10h5v-6h4v6h5V10' },
  { to: '/about', label: 'About', icon: 'M12 3a9 9 0 100 18 9 9 0 000-18zM12 11v6M12 7v.01' },
  { to: '/products', label: 'Products', icon: 'M5 8h14l-1 13H6L5 8zM9 8V6a3 3 0 016 0v2' }
]
</script>

<style scoped>
.router-link-active.item { background: #fbbf24; color: #0f172a; }
.item:hover .icon { animation: wiggle .5s; }
@keyframes wiggle { 25% { transform: rotate(-15deg) scale(1.2); } 75% { transform: rotate(15deg) scale(1.2); } }
</style>