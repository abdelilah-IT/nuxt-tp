<template>
  <div>
    <ProductDetails :product="product" />
  </div>
</template>

<script setup>
definePageMeta({ layout: 'product' })

const { id } = useRoute().params

// A unique key per id, so each product gets its own fetch
const { data: product } = await useFetch(`https://fakestoreapi.com/products/${id}`, {
  key: `product-${id}`
})

if (!product.value)
  throw createError({ statusCode: 404, statusMessage: 'Product does not exist', fatal: true })
</script>
