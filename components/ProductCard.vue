<template>
  <div class="card flex flex-col transition hover:border-indigo-500 hover:shadow-lg">
    <img :src="product.image" :alt="product.title" class="h-44 w-full object-contain">
    <p class="mt-5 font-medium line-clamp-2 min-h-12">{{ product.title }}</p>
    <div class="mt-auto pt-4 flex justify-between items-center gap-2">
      <span class="text-xl font-bold">${{ product.price }}</span>
      <NuxtLink :to="`/products/${product.id}`" class="btn">View details</NuxtLink>
    </div>
  </div>
</template>

<script setup>
const { product } = defineProps(['product'])
</script>