<script setup>
import { ref, computed } from 'vue'
import datosLibros from './data/libros.json'
import Buscador from './components/Buscador.vue'
import Filtros from './components/Filtros.vue'
import ListaLibros from './components/ListaLibros.vue'

const libros = ref(datosLibros)
const busqueda = ref('')
const genero = ref('')
const orden = ref('')

// Quita tildes y pasa a minúsculas para comparar sin errores
function normalizar(texto) {
  return texto.normalize('NFD').replace(/[\u0300-\u036f]/g, '').toLowerCase().trim()
}

// Lista de géneros sin repetir, sacada del JSON
const generos = computed(() => [...new Set(libros.value.map(libro => libro.genero))])

const librosFiltrados = computed(() => {
  const termino = normalizar(busqueda.value)

  const resultado = libros.value.filter(libro => {
    const coincideTexto = !termino ||
      normalizar(libro.titulo).includes(termino) ||
      normalizar(libro.autor).includes(termino)
    const coincideGenero = !genero.value || libro.genero === genero.value
    return coincideTexto && coincideGenero
  })

  // Ordenamos una copia para no modificar el array original
  if (orden.value === 'asc') return [...resultado].sort((a, b) => a.precio - b.precio)
  if (orden.value === 'desc') return [...resultado].sort((a, b) => b.precio - a.precio)
  return resultado
})

const hayFiltros = computed(() => busqueda.value !== '' || genero.value !== '' || orden.value !== '')

const mensajeVacio = computed(() =>
  busqueda.value.trim()
    ? `No hay resultados para «${busqueda.value.trim()}». Prueba con otro título o autor.`
    : 'No hay libros que coincidan con los filtros seleccionados.'
)

function quitarFiltros() {
  busqueda.value = ''
  genero.value = ''
  orden.value = ''
}
</script>

<template>
  <nav class="navbar navbar-dark bg-dark sticky-top">
    <div class="container">
      <span class="navbar-brand fw-bold">📚 Página Abierta</span>
    </div>
  </nav>

  <main class="container py-4">
    <header class="mb-4">
      <h1 class="h2 fw-bold">Catálogo de libros</h1>
      <p class="text-secondary mb-0">
        Mostrando {{ librosFiltrados.length }} de {{ libros.length }} libros
      </p>
    </header>

    <section class="card shadow-sm mb-4">
      <div class="card-body">
        <div class="row g-3">
          <div class="col-md-6">
            <Buscador v-model="busqueda" />
          </div>
          <div class="col-md-6">
            <Filtros v-model:genero="genero" v-model:orden="orden" :generos="generos" />
          </div>
        </div>
        <div v-if="hayFiltros" class="text-end mt-3">
          <button type="button" class="btn btn-sm btn-outline-danger" @click="quitarFiltros">
            ✖ Quitar filtros
          </button>
        </div>
      </div>
    </section>

    <ListaLibros :libros="librosFiltrados" :mensaje-vacio="mensajeVacio" />
  </main>
</template>