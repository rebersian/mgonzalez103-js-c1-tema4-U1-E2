<template>
  <div class="card car">
    <div class="icon">🚗</div>

    <h3>Vehículo eléctrico</h3>

    <p>{{ connected ? 'Cargando - 55%' : 'Desconectado - 42%' }}</p>

    <button @click="toggle">
      {{ connected ? 'Desconectar' : 'Conectar' }}
    </button>

    <progress value="42" max="100"></progress>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const connected = ref(false)

function toggle() {
  connected.value = !connected.value
}
</script>
