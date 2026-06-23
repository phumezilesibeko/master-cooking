<template>
  <header>
    <h1>Cooking Masterclass Catalogue</h1>
    <p>Wishlist: {{ wishlistCount }}</p>
  </header>
</template>

<script setup>
defineProps({
  wishlistCount: Number
})
</script>

<style scoped>
header {
  text-align: center;
  padding: 20px;
  background-color: #f4a261;
  color: white;
}
</style>