<script setup lang="ts">
import { ref } from 'vue'
import DatePicker from './components/DatePicker.vue'

const initial = new Date()
const yyyy = initial.getFullYear()
const mm = String(initial.getMonth() + 1).padStart(2, '0')
const dd = String(initial.getDate()).padStart(2, '0')
const initialISO = `${yyyy}-${mm}-${dd}`

const picked = ref<string>(initialISO)

function onSelect(date: string) {
  picked.value = date
}
</script>

<template>
  <div style="display:flex; gap:24px; align-items:flex-start;">
    <DatePicker :date="picked" locale="en" @select="onSelect" />
    <div>
      <h2>Selected date</h2>
      <p>{{ picked }}</p>
    </div>
  </div>
</template>

<style scoped></style>
