<script setup>
import TarjetaLibro from './TarjetaLibro.vue'

defineProps({
  libros: { type: Array, required: true }
})
</script>

<template>
  <div class="row row-cols-1 row-cols-sm-2 row-cols-lg-3 row-cols-xl-4 g-4">
    <div v-for="libro in libros" :key="libro.id" class="col">
      <TarjetaLibro :libro="libro" />
    </div>
  </div>
</template>