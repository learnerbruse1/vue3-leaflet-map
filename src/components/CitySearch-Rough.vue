<script setup>
import { ref } from 'vue'

const search = ref('')

function filterCities() {
  // 简单过滤，只匹配开头
  return cities.value.filter(c => c.name.includes(search.value))
}
</script>

<template>
  <input v-model="search" placeholder="搜索" />
  <ul>
    <li v-for="c in filterCities()" :key="c.name">{{ c.name }}</li>
  </ul>
</template>
