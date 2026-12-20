<script setup>
import { computed } from 'vue'

const props = defineProps({
  libro: { type: Object, required: true }
})

const emit = defineEmits(['anadir'])

const ESTILOS_GENERO = {
  'Novela': { color: 'bg-primary-subtle', icono: '📖' },
  'Fantasía': { color: 'bg-success-subtle', icono: '🐉' },
  'Ciencia ficción': { color: 'bg-info-subtle', icono: '🚀' },
  'Misterio': { color: 'bg-warning-subtle', icono: '🔍' }
}

const estilo = computed(() => ESTILOS_GENERO[props.libro.genero] ?? { color: 'bg-light', icono: '📚' })

const precioFormateado = computed(() =>
  props.libro.precio.toLocaleString('es-ES', { style: 'currency', currency: 'EUR' })
)
</script>

<template>
  <div class="card h-100 shadow-sm">
    <div class="card-img-top d-flex align-items-center justify-content-center display-1 py-4" :class="estilo.color">
      <span aria-hidden="true">{{ estilo.icono }}</span>
    </div>
    <div class="card-body d-flex flex-column">
      <span class="badge text-bg-secondary align-self-start mb-2">{{ libro.genero }}</span>
      <h2 class="card-title h5">{{ libro.titulo }}</h2>
      <p class="card-text text-secondary mb-1">{{ libro.autor }}</p>
      <p class="card-text small text-body-tertiary">{{ libro.anio }} · {{ libro.paginas }} páginas</p>
    </div>
    <div class="card-footer bg-white d-flex justify-content-between align-items-center">
      <span class="fs-5 fw-bold text-primary">{{ precioFormateado }}</span>
      <button type="button" class="btn btn-primary btn-sm" @click="emit('anadir', libro)">
        🛒 Añadir
      </button>
    </div>
  </div>
</template>