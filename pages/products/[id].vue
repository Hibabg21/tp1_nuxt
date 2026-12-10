<template>
  <ProductDetails :product="product" />
</template>

<script setup>
definePageMeta({ layout: 'product' })

const { id } = useRoute().params

// "key" différente par id : évite de réafficher le produit précédent
const { data: product } = await useFetch(`https://fakestoreapi.com/products/${id}`, {
  key: `product-${id}`
})

if (!product.value)
  throw createError({ statusCode: 404, statusMessage: 'Product does not exist', fatal: true })
</script>
