<template>
  <div class="card charge">
    <div class="icon">⚡</div>

    <h3>Última carga</h3>

    <p>16.3 kWh</p>

    <small>{{ date }}</small>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const date = ref('')

date.value = new Date().toLocaleString('es-ES', {
  day: '2-digit',
  month: '2-digit',
  year: '2-digit',
  hour: '2-digit',
  minute: '2-digit',
})
</script>
