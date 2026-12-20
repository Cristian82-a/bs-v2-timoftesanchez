<script setup>
import { ref } from 'vue'
import datosLibros from './data/libros.json'
import ListaLibros from './components/ListaLibros.vue'

const libros = ref(datosLibros)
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
      <p class="text-secondary mb-0">Mostrando {{ libros.length }} libros</p>
    </header>

    <ListaLibros :libros="libros" />
  </main>
</template>