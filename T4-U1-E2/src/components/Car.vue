<template>
  <div class="card car">
    <div class="icon">🚗</div>

    <h3>Vehículo eléctrico</h3>

    <p>{{ connected ? `Cargando - ${carga}%` : `Desconectado - ${carga}%` }}</p>

    <button @click="toggle">
      {{ connected ? 'Desconectar' : 'Conectar' }}
    </button>

    <progress :value="carga" max="100"></progress>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const connected = ref(false)
const carga = ref(42)
let interval = null

function toggle() {
  connected.value = !connected.value

  if (connected.value) {
    if (interval) return
    interval = setInterval(() => {
      if (!connected.value) {
        clearInterval(interval)
        interval = null
        return
      }

      if (carga.value < 100) {
        carga.value++
      } else {
        clearInterval(interval)
        interval = null
      }
    }, 2000)
  } else {
    if (interval) {
      clearInterval(interval)
      interval = null
    }
  }
}
</script>
