<script setup>
import { ref, computed } from 'vue'
import datosLibros from './data/libros.json'
import Buscador from './components/Buscador.vue'
import ListaLibros from './components/ListaLibros.vue'

const libros = ref(datosLibros)
const busqueda = ref('')

// Quita tildes y pasa a minúsculas para comparar sin errores
function normalizar(texto) {
  return texto.normalize('NFD').replace(/[\u0300-\u036f]/g, '').toLowerCase().trim()
}

const librosFiltrados = computed(() => {
  const termino = normalizar(busqueda.value)
  if (!termino) return libros.value
  return libros.value.filter(libro =>
    normalizar(libro.titulo).includes(termino) ||
    normalizar(libro.autor).includes(termino)
  )
})

const mensajeVacio = computed(() =>
  `No hay resultados para «${busqueda.value.trim()}». Prueba con otro título o autor.`
)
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
        </div>
      </div>
    </section>

    <ListaLibros :libros="librosFiltrados" :mensaje-vacio="mensajeVacio" />
  </main>
</template>