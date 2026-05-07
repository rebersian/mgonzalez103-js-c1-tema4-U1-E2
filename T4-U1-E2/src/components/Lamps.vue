<template>
  <div class="card lamps">
    <div class="icon" @click="toggle">💡</div>

    <h3>Luces</h3>

    <p v-if="!on">Encender</p>

    <div v-else>
      <p>{{ intensity }}%</p>

      <input type="range" min="0" max="100" v-model="intensity" />
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const on = ref(false)
const intensity = ref(70)

function toggle() {
  on.value = !on.value
}
</script>
