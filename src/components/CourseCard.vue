<template>
  <div class="card">
    <h2>{{ course.title }}</h2>

    <p><strong>Chef:</strong> {{ course.chef }}</p>

    <p><strong>Level:</strong> {{ course.level }}</p>

    <p><strong>Price:</strong> R{{ course.price }}</p>

    <p v-if="course.available" class="available">
      Available
    </p>

    <p v-else class="sold-out">
      Sold Out
    </p>

    <button
      @click="$emit('save-course')"
      :disabled="!course.available"
    >
      Save to Wishlist
    </button>
  </div>
</template>

<script setup>
defineProps({
  course: Object
})

defineEmits(['save-course'])
</script>

<style scoped>
.card {
  border: 1px solid #ddd;
  padding: 15px;
  border-radius: 10px;
  background: white;
}

.available {
  color: green;
  font-weight: bold;
}

.sold-out {
  color: red;
  font-weight: bold;
}

button {
  margin-top: 10px;
  padding: 8px 12px;
}
</style>