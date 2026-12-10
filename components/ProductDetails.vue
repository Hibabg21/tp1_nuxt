<template>
  <div>
    <NuxtLink to="/products" class="inline-block mb-4 text-indigo-700">Retour aux produits</NuxtLink>
    <div class="card grid md:grid-cols-2 gap-10 md:p-10">
      <img :src="product.image" :alt="product.title" class="h-96 w-full object-contain">
      <div>
        <span class="bg-indigo-100 text-indigo-800 rounded-full px-3 py-1 text-sm">{{ product.category }}</span>
        <h1 class="text-3xl font-bold mt-4">{{ product.title }}</h1>
        <p class="text-3xl font-bold text-indigo-700 my-5">${{ product.price }}</p>
        <h2 class="font-bold border-t pt-4 mb-2">Product description</h2>
        <p class="text-slate-600 leading-relaxed">{{ product.description }}</p>
      </div>
    </div>
  </div>
</template>

<script setup>
const { product } = defineProps(['product'])
</script>