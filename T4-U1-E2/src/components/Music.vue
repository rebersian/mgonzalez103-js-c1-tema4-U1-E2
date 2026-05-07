<template>
  <div class="card music">
    <div class="icon">🎧</div>

    <h3>Música</h3>

    <p>{{ estado }}</p>

    <div class="buttons">
      <button @click="pausar">{{ estado === 'Reproduciendo' ? 'Pausa' : 'Reproducir' }}</button>
      <button @click="next">Siguiente</button>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const estado = ref('Reproduciendo')

function pausar() {
  estado.value = estado.value === 'Reproduciendo' ? 'Pausado' : 'Reproduciendo'
}

function next() {
  estado.value = 'Siguiente canción'
  setTimeout(() => {
    pausar()
  }, 2000)
}
</script>
