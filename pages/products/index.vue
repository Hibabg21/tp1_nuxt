<template>
  <p v-if="error">Impossible de charger les produits. Réessayez plus tard.</p>
  <div v-else class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5">
    <div v-for="product in products" :key="product.id">
      <ProductCard :product="product" />
    </div>
  </div>
</template>

<script setup>
definePageMeta({ layout: 'product' })

const { data: products, error } = await useFetch('https://fakestoreapi.com/products')
</script>
