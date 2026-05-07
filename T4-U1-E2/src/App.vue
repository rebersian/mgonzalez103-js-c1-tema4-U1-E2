<template>
  <div class="container">
    <Section title="Habitación">
      <Lamps />
      <Blinds />
      <Music />
    </Section>

    <Section title="Coche eléctrico">
      <Car />
      <LastCharge />
    </Section>
  </div>
</template>

<script setup lang="ts">
import Section from './components/Section.vue'
import Lamps from './components/Lamps.vue'
import Blinds from './components/Blinds.vue'
import Music from './components/Music.vue'
import Car from './components/Car.vue'
import LastCharge from './components/LastCharge.vue'
</script>

<style>
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #f5f5f5;
}

.container {
  padding: 30px;
}

.section {
  background: white;
  padding: 20px;
  border-radius: 16px;
  margin-bottom: 30px;
}

.cards {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}

.card {
  width: 220px;
  padding: 20px;
  border-radius: 14px;
  background: #ececec;
}

.lamps {
  background: #f7f1dc;
}

.music {
  background: #dfe8f7;
}

.car {
  background: #dff5df;
}

.charge {
  background: #e5f7df;
}

.icon {
  font-size: 30px;
  cursor: pointer;
}

button {
  margin-top: 10px;
  padding: 6px 12px;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  background-color: rgb(207, 191, 191);
}

.buttons {
  display: flex;
  gap: 10px;
}

input[type='range'] {
  width: 100%;
}
</style>
