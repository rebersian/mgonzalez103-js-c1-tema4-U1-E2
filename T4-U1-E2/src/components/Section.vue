<template>
  <div class="section">
    <h2>{{ title }}</h2>

    <div class="cards">
      <slot />
    </div>
  </div>
</template>

<script setup>
defineProps({
  title: String,
})
</script>
