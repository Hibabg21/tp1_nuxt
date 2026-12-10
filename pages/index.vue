<template>
  <div class="space-y-20">
    <section class="grid md:grid-cols-2 items-center bg-[#f2f2f0]">
      <div class="p-8 md:p-16">
        <h1 class="text-5xl md:text-6xl font-medium tracking-tight leading-tight">L'essentiel, bien choisi.</h1>
        <p class="mt-5 mb-8 text-lg text-neutral-600">Mode, bijoux et technologie pour tous les jours.</p>
        <NuxtLink to="/products" class="inline-block bg-black text-white px-10 py-4 text-sm font-medium hover:bg-neutral-700 transition">
          Découvrir la collection
        </NuxtLink>
      </div>
      <div class="p-10 overflow-hidden">
        <img v-if="hero" :src="hero.image" :alt="hero.title" class="h-[28rem] w-full object-contain mix-blend-multiply transition duration-700 hover:scale-105">
      </div>
    </section>

    <section>
      <div class="flex justify-between items-baseline mb-6">
        <h2 class="text-2xl font-medium">Notre sélection</h2>
        <NuxtLink to="/products" class="underline underline-offset-4">Tout voir</NuxtLink>
      </div>
      <div class="grid grid-cols-2 md:grid-cols-4 gap-4">
        <NuxtLink v-for="p in selection" :key="p.id" :to="`/products/${p.id}`" class="group">
          <div class="bg-[#f2f2f0] p-6">
            <img :src="p.image" :alt="p.title" class="h-52 w-full object-contain mix-blend-multiply transition duration-500 group-hover:scale-110">
          </div>
          <p class="mt-3 truncate">{{ p.title }}</p>
          <p class="font-medium">${{ p.price }}</p>
        </NuxtLink>
      </div>
    </section>
  </div>
</template>

<script setup>
const { data: products } = await useFetch('https://fakestoreapi.com/products')
const hero = computed(() => products.value?.find(p => p.id === 3))
const selection = computed(() => products.value?.filter(p => [1, 2, 5, 7].includes(p.id)) ?? [])
</script>