<script setup>
import { ref } from 'vue'
import Header from './components/Header.vue'
import CourseCard from './components/CourseCard.vue'
import courses from './data/courses'

const wishlistCount = ref(0)

function saveCourse() {
  wishlistCount.value++
}
</script>

<template>
  <Header :wishlistCount="wishlistCount" />

  <div class="catalogue">
    <CourseCard
      v-for="course in courses"
      :key="course.id"
      :course="course"
      @save-course="saveCourse"
    />
  </div>
</template>

<style>
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #f5f5f5;
}

.catalogue {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 20px;
  padding: 20px;
}
</style>