<template>
  <div class="text-center py-20">
    <h1 class="text-4xl font-bold mb-4">{{ error.statusCode }}</h1>
    <p class="mb-8">{{ error.statusMessage }}</p>
    <button class="btn" @click="clearError({ redirect: '/' })">Back to home</button>
  </div>
</template>

<script setup>
defineProps(['error'])
</script>
