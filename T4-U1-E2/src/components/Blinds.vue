<template>
  <div class="card">
    <div class="icon">🔲</div>

    <h3>Persianas</h3>

    <p>{{ open ? 'Abiertas' : 'Cerradas' }}</p>

    <button @click="toggle">
      {{ open ? 'Cerrar' : 'Abrir' }}
    </button>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const open = ref(true)

function toggle() {
  open.value = !open.value
}
</script>
