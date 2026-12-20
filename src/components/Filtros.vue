<script setup>
defineProps({
  generos: { type: Array, required: true }
})

const genero = defineModel('genero', { type: String, default: '' })
const orden = defineModel('orden', { type: String, default: '' })
</script>

<template>
  <div class="row g-3">
    <div class="col-sm-6">
      <label for="filtro-genero" class="form-label fw-semibold">Género</label>
      <select id="filtro-genero" v-model="genero" class="form-select">
        <option value="">Todos los géneros</option>
        <option v-for="g in generos" :key="g" :value="g">{{ g }}</option>
      </select>
    </div>
    <div class="col-sm-6">
      <label for="orden-precio" class="form-label fw-semibold">Ordenar por precio</label>
      <select id="orden-precio" v-model="orden" class="form-select">
        <option value="">Sin ordenar</option>
        <option value="asc">Menor a mayor</option>
        <option value="desc">Mayor a menor</option>
      </select>
    </div>
  </div>
</template>