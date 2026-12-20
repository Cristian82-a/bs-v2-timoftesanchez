<script setup>
import { computed } from 'vue'

const props = defineProps({
  items: { type: Array, required: true },
  maximo: { type: Number, default: 10 }
})

const emit = defineEmits(['incrementar', 'decrementar', 'eliminar', 'vaciar'])

function formatear(precio) {
  return precio.toLocaleString('es-ES', { style: 'currency', currency: 'EUR' })
}

const unidades = computed(() =>
  props.items.reduce((suma, item) => suma + item.cantidad, 0)
)

const total = computed(() =>
  props.items.reduce((suma, item) => suma + item.precio * item.cantidad, 0)
)
</script>

<template>
  <div id="carrito" class="offcanvas offcanvas-end" tabindex="-1" aria-labelledby="carrito-titulo">
    <div class="offcanvas-header border-bottom">
      <h2 id="carrito-titulo" class="offcanvas-title h5">🛒 Tu carrito</h2>
      <button type="button" class="btn-close" data-bs-dismiss="offcanvas" aria-label="Cerrar"></button>
    </div>

    <div class="offcanvas-body">
      <div v-if="items.length === 0" class="text-center text-secondary py-5">
        <div class="display-4 mb-2" aria-hidden="true">🛒</div>
        <p class="mb-0">Tu carrito está vacío.</p>
      </div>

      <ul v-else class="list-group list-group-flush">
        <li v-for="item in items" :key="item.id" class="list-group-item px-0 py-3">
          <div class="d-flex justify-content-between align-items-start gap-2 mb-2">
            <div>
              <h3 class="h6 mb-1">{{ item.titulo }}</h3>
              <p class="small text-secondary mb-0">
                {{ item.autor }} · {{ formatear(item.precio) }}/ud.
              </p>
            </div>
            <button
              type="button"
              class="btn btn-sm btn-outline-danger"
              :aria-label="`Eliminar ${item.titulo} del carrito`"
              @click="emit('eliminar', item.id)"
            >
              🗑️
            </button>
          </div>

          <div class="d-flex justify-content-between align-items-center">
            <div class="input-group input-group-sm w-auto" role="group" :aria-label="`Cantidad de ${item.titulo}`">
              <button
                type="button"
                class="btn btn-outline-secondary"
                :disabled="item.cantidad <= 1"
                aria-label="Quitar una unidad"
                @click="emit('decrementar', item.id)"
              >
                −
              </button>
              <span class="input-group-text bg-white fw-semibold px-3" aria-live="polite">
                {{ item.cantidad }}
              </span>
              <button
                type="button"
                class="btn btn-outline-secondary"
                :disabled="item.cantidad >= maximo"
                aria-label="Añadir una unidad"
                @click="emit('incrementar', item.id)"
              >
                +
              </button>
            </div>
            <span class="fw-bold">{{ formatear(item.precio * item.cantidad) }}</span>
          </div>
        </li>
      </ul>
    </div>

    <div v-if="items.length > 0" class="border-top bg-light p-3">
      <div class="d-flex justify-content-between small text-secondary mb-1">
        <span>Unidades</span>
        <span>{{ unidades }}</span>
      </div>
      <div class="d-flex justify-content-between align-items-center mb-3">
        <span class="fs-5 fw-semibold">Total</span>
        <span class="fs-4 fw-bold text-primary">{{ formatear(total) }}</span>
      </div>
      <button type="button" class="btn btn-outline-danger w-100" @click="emit('vaciar')">
        Vaciar carrito
      </button>
    </div>
  </div>
</template>