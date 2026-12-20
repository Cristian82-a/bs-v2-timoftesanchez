<script setup>
import { ref, computed, watch } from 'vue'
import datosLibros from './data/libros.json'
import Buscador from './components/Buscador.vue'
import Filtros from './components/Filtros.vue'
import ListaLibros from './components/ListaLibros.vue'
import Paginacion from './components/Paginacion.vue'
import Carrito from './components/Carrito.vue'

const CANTIDAD_MAXIMA = 10
const LIBROS_POR_PAGINA = 6
const CLAVE_STORAGE = 'libreria-carrito'

// Lee el carrito guardado; si no hay o está dañado, empieza vacío
function cargarCarrito() {
  try {
    const guardado = JSON.parse(localStorage.getItem(CLAVE_STORAGE))
    return Array.isArray(guardado) ? guardado : []
  } catch {
    return []
  }
}

const libros = ref(datosLibros)
const busqueda = ref('')
const genero = ref('')
const orden = ref('')
const paginaActual = ref(1)
const carrito = ref(cargarCarrito())

// Guarda el carrito cada vez que cambia (deep: también al cambiar cantidades)
watch(carrito, (nuevoCarrito) => {
  localStorage.setItem(CLAVE_STORAGE, JSON.stringify(nuevoCarrito))
}, { deep: true })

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

// ----- Paginación -----
const totalPaginas = computed(() =>
  Math.max(1, Math.ceil(librosFiltrados.value.length / LIBROS_POR_PAGINA))
)

const librosPagina = computed(() => {
  const inicio = (paginaActual.value - 1) * LIBROS_POR_PAGINA
  return librosFiltrados.value.slice(inicio, inicio + LIBROS_POR_PAGINA)
})

const textoResultados = computed(() => {
  const total = librosFiltrados.value.length
  if (total === 0) return `Mostrando 0 de ${libros.value.length} libros`
  const inicio = (paginaActual.value - 1) * LIBROS_POR_PAGINA + 1
  const fin = Math.min(paginaActual.value * LIBROS_POR_PAGINA, total)
  return `Mostrando ${inicio}–${fin} de ${total} libros`
})

// Al buscar, filtrar u ordenar volvemos a la primera página
watch([busqueda, genero, orden], () => {
  paginaActual.value = 1
})

// Al cambiar de página subimos al principio del catálogo
watch(paginaActual, () => {
  window.scrollTo({ top: 0, behavior: 'smooth' })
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

// ----- Carrito -----
const totalUnidades = computed(() =>
  carrito.value.reduce((suma, item) => suma + item.cantidad, 0)
)

function buscarEnCarrito(id) {
  return carrito.value.find(item => item.id === id)
}

function anadirAlCarrito(libro) {
  const existente = buscarEnCarrito(libro.id)
  if (existente) {
    if (existente.cantidad < CANTIDAD_MAXIMA) existente.cantidad++
  } else {
    carrito.value.push({
      id: libro.id,
      titulo: libro.titulo,
      autor: libro.autor,
      precio: libro.precio,
      cantidad: 1
    })
  }
}

function incrementar(id) {
  const item = buscarEnCarrito(id)
  if (item && item.cantidad < CANTIDAD_MAXIMA) item.cantidad++
}

function decrementar(id) {
  const item = buscarEnCarrito(id)
  if (item && item.cantidad > 1) item.cantidad--
}

function eliminarDelCarrito(id) {
  carrito.value = carrito.value.filter(item => item.id !== id)
}

function vaciarCarrito() {
  carrito.value = []
}
</script>

<template>
  <nav class="navbar navbar-dark bg-dark sticky-top">
    <div class="container">
      <span class="navbar-brand fw-bold">📚 Página Abierta</span>
      <button
        type="button"
        class="btn btn-outline-light position-relative"
        data-bs-toggle="offcanvas"
        data-bs-target="#carrito"
        aria-controls="carrito"
      >
        🛒 Carrito
        <span
          v-if="totalUnidades > 0"
          class="position-absolute top-0 start-100 translate-middle badge rounded-pill bg-danger"
        >
          {{ totalUnidades }}
          <span class="visually-hidden">libros en el carrito</span>
        </span>
      </button>
    </div>
  </nav>

  <main class="container py-4">
    <header class="mb-4">
      <h1 class="h2 fw-bold">Catálogo de libros</h1>
      <p class="text-secondary mb-0">{{ textoResultados }}</p>
    </header>

    <section class="card shadow-sm mb-4">
      <div class="card-body">
        <div class="row g-3">
          <div class="col-lg-6">
            <Buscador v-model="busqueda" />
          </div>
          <div class="col-lg-6">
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

    <ListaLibros
      :libros="librosPagina"
      :mensaje-vacio="mensajeVacio"
      @anadir="anadirAlCarrito"
    />

    <Paginacion v-model="paginaActual" :total-paginas="totalPaginas" />
  </main>

  <Carrito
    :items="carrito"
    :maximo="CANTIDAD_MAXIMA"
    @incrementar="incrementar"
    @decrementar="decrementar"
    @eliminar="eliminarDelCarrito"
    @vaciar="vaciarCarrito"
  />
</template>