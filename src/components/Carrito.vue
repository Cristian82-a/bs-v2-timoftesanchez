<script setup>
defineProps({
  items: { type: Array, required: true }
})

const emit = defineEmits(['eliminar'])

function formatear(precio) {
  return precio.toLocaleString('es-ES', { style: 'currency', currency: 'EUR' })
}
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
        <li v-for="item in items" :key="item.id" class="list-group-item px-0">
          <div class="d-flex justify-content-between align-items-start gap-2">
            <div>
              <h3 class="h6 mb-1">{{ item.titulo }}</h3>
              <p class="small text-secondary mb-1">{{ item.autor }}</p>
              <span class="badge text-bg-light border">Cantidad: {{ item.cantidad }}</span>
            </div>
            <div class="text-end">
              <div class="fw-semibold">{{ formatear(item.precio) }}</div>
              <button
                type="button"
                class="btn btn-sm btn-outline-danger mt-2"
                :aria-label="`Eliminar ${item.titulo} del carrito`"
                @click="emit('eliminar', item.id)"
              >
                🗑️
              </button>
            </div>
          </div>
        </li>
      </ul>
    </div>
  </div>
</template>