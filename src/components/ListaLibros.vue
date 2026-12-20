<script setup>
import TarjetaLibro from './TarjetaLibro.vue'

defineProps({
  libros: { type: Array, required: true },
  mensajeVacio: { type: String, default: 'No hay resultados.' }
})

const emit = defineEmits(['anadir'])
</script>

<template>
  <div v-if="libros.length === 0" class="alert alert-info text-center py-5" role="status">
    <div class="display-4 mb-2" aria-hidden="true">📭</div>
    <p class="mb-0">{{ mensajeVacio }}</p>
  </div>

  <div v-else class="row row-cols-1 row-cols-sm-2 row-cols-lg-3 row-cols-xl-4 g-4">
    <div v-for="libro in libros" :key="libro.id" class="col">
      <TarjetaLibro :libro="libro" @anadir="emit('anadir', $event)" />
    </div>
  </div>
</template>