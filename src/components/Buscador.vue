<script setup>
const busqueda = defineModel({ type: String, default: '' })
</script>

<template>
  <div>
    <label for="buscador" class="form-label fw-semibold">Buscar libro</label>
    <div class="input-group">
      <span class="input-group-text" aria-hidden="true">🔎</span>
      <input
        id="buscador"
        v-model="busqueda"
        type="search"
        class="form-control"
        placeholder="Título o autor..."
        autocomplete="off"
      >
      <button
        v-if="busqueda"
        type="button"
        class="btn btn-outline-secondary"
        @click="busqueda = ''"
      >
        Limpiar
      </button>
    </div>
  </div>
</template>