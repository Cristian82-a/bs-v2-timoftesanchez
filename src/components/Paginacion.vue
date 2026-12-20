<script setup>
import { computed } from 'vue'

const props = defineProps({
  totalPaginas: { type: Number, required: true }
})

const pagina = defineModel({ type: Number, default: 1 })

const paginas = computed(() =>
  Array.from({ length: props.totalPaginas }, (_, i) => i + 1)
)

function irA(numero) {
  if (numero >= 1 && numero <= props.totalPaginas) pagina.value = numero
}
</script>

<template>
  <nav v-if="totalPaginas > 1" aria-label="Paginación del catálogo" class="mt-4">
    <ul class="pagination justify-content-center flex-wrap mb-0">
      <li class="page-item" :class="{ disabled: pagina === 1 }">
        <button
          type="button"
          class="page-link"
          :disabled="pagina === 1"
          aria-label="Página anterior"
          @click="irA(pagina - 1)"
        >
          « Anterior
        </button>
      </li>

      <li
        v-for="numero in paginas"
        :key="numero"
        class="page-item"
        :class="{ active: numero === pagina }"
      >
        <button
          type="button"
          class="page-link"
          :aria-current="numero === pagina ? 'page' : null"
          @click="irA(numero)"
        >
          {{ numero }}
        </button>
      </li>

      <li class="page-item" :class="{ disabled: pagina === totalPaginas }">
        <button
          type="button"
          class="page-link"
          :disabled="pagina === totalPaginas"
          aria-label="Página siguiente"
          @click="irA(pagina + 1)"
        >
          Siguiente »
        </button>
      </li>
    </ul>
  </nav>
</template>