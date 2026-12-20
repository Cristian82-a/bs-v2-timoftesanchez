# 📚 Librería Página Abierta — Catálogo con carrito (BS-V2)

Aplicación web de una librería online desarrollada con **Vue 3** y **Bootstrap 5**. Muestra un catálogo de 12 libros cargados desde un archivo JSON, con buscador en tiempo real, filtro por género, ordenación por precio, paginación y un carrito lateral (offcanvas) que guarda su contenido en `localStorage`.

**Autor:** Cristian Timofte Sánchez — DAW, IES L'Estació
**Módulo:** Diseño de Interfaces Web (DIW) — Tarea 2, nivel medio

---

## ✨ Funcionalidades

### Obligatorias
- **Catálogo de 12 libros** cargado desde `src/data/libros.json`, mostrado en tarjetas (`card`) con una rejilla responsive.
- **Buscador en tiempo real** por título o autor, sin distinguir mayúsculas ni tildes, con un mensaje cuando no hay resultados.
- **Filtro por género**: las opciones del `select` se generan automáticamente a partir del JSON.
- **Ordenación por precio**, de menor a mayor o de mayor a menor. Se puede combinar con el buscador y con el filtro.
- **Carrito en panel lateral (offcanvas)** con botón "Añadir" en cada tarjeta y contador en la barra de navegación.
- **Control de cantidades** con botones **+/−** (de 1 a 10 unidades), subtotal por línea, número de unidades y **precio total**.
- Botones para **eliminar** un libro del carrito y para **vaciarlo** entero.

### Ampliaciones
- **Persistencia del carrito** en `localStorage` mediante `watch` con `deep: true`. Se conserva al recargar la página.
- **Paginación del catálogo** (6 libros por página) con el componente `pagination` de Bootstrap. Al buscar o filtrar vuelve a la página 1, y se oculta cuando todos los libros caben en una sola página.

---

## 🛠️ Tecnologías
- [Vue 3](https://vuejs.org/) con `<script setup>` (Composition API)
- [Vite](https://vitejs.dev/) como herramienta de desarrollo
- [Bootstrap 5.3](https://getbootstrap.com/) (CSS y JavaScript, necesario para el offcanvas)

---

## 🚀 Instalación y ejecución

```bash
# 1. Clonar el repositorio
git clone https://github.com/Cristian82-a/bs-v2-timoftesanchez.git

# 2. Entrar en la carpeta
cd bs-v2-timoftesanchez

# 3. Instalar las dependencias
npm install

# 4. Arrancar el servidor de desarrollo
npm run dev
```

Después se abre en el navegador la dirección que indica la terminal (normalmente `http://localhost:5173`).

> La carpeta `node_modules` no se incluye en el repositorio (está en `.gitignore`). Se genera con `npm install`.

---

## 🧩 Estructura de componentes

```
src/
├── data/
│   └── libros.json          → Datos de los 12 libros
├── components/
│   ├── Buscador.vue         → Campo de búsqueda (v-model)
│   ├── Filtros.vue          → Select de género y de ordenación (dos v-model)
│   ├── ListaLibros.vue      → Rejilla de tarjetas y mensaje de "sin resultados"
│   ├── TarjetaLibro.vue     → Tarjeta de un libro con botón "Añadir"
│   ├── Paginacion.vue       → Paginación de Bootstrap (v-model)
│   └── Carrito.vue          → Offcanvas con cantidades, total y vaciar
├── App.vue                  → Componente principal: estado y lógica
└── main.js                  → Punto de entrada; importa Bootstrap
```

```
App.vue
├── Buscador        (v-model="busqueda")
├── Filtros         (v-model:genero, v-model:orden, :generos)
├── ListaLibros     (:libros, :mensaje-vacio, @anadir)
│   └── TarjetaLibro   (:libro, @anadir)
├── Paginacion      (v-model="paginaActual", :total-paginas)
└── Carrito         (:items, :maximo, @incrementar, @decrementar, @eliminar, @vaciar)
```

### Comunicación entre componentes
- **Props** (padre → hijo): `App` pasa a cada componente los datos que necesita mostrar.
- **Eventos con `emit`** (hijo → padre): `TarjetaLibro` emite `anadir`, `ListaLibros` lo reenvía a `App`, y `Carrito` emite `incrementar`, `decrementar`, `eliminar` y `vaciar`.
- **`v-model` en componentes** con `defineModel()`: `Buscador`, `Filtros` (con dos modelos con nombre) y `Paginacion`.
- Todo el estado vive en `App.vue`, que es la única fuente de verdad.

---

## 📦 Estado y lógica (App.vue)

| Estado | Tipo | Descripción |
|---|---|---|
| `libros` | `ref` | Lista de libros cargada del JSON |
| `busqueda` | `ref` | Texto del buscador |
| `genero` | `ref` | Género seleccionado (`''` = todos) |
| `orden` | `ref` | `''`, `'asc'` o `'desc'` |
| `paginaActual` | `ref` | Página visible del catálogo |
| `carrito` | `ref` | Array de `{ id, titulo, autor, precio, cantidad }` |

| Valor calculado (`computed`) | Descripción |
|---|---|
| `generos` | Géneros sin repetir (`new Set`) |
| `librosFiltrados` | Búsqueda + género + ordenación (sobre una copia del array) |
| `totalPaginas` / `librosPagina` | Paginación con `slice()` |
| `textoResultados` | Texto "Mostrando X–Y de N libros" |
| `totalUnidades` | Contador del botón del carrito |

| `watch` | Función |
|---|---|
| `carrito` (`deep: true`) | Guarda el carrito en `localStorage` |
| `[busqueda, genero, orden]` | Vuelve a la página 1 |
| `paginaActual` | Sube al principio de la página |

---

## 🎨 Componentes de Bootstrap utilizados
`navbar` · `card` · `badge` · `form-control` · `form-select` · `input-group` · `alert` · `offcanvas` · `list-group` · `pagination` · `btn` / `btn-close` · rejilla `row-cols-*` · utilidades de espaciado, color y flex.

## 📱 Diseño responsive
| Dispositivo | Columnas del catálogo | Buscador y filtros |
|---|---|---|
| Móvil (< 576 px) | 1 | Uno debajo de otro |
| Tablet (≥ 576 px) | 2 | Uno debajo de otro |
| Escritorio (≥ 992 px) | 3 | En una misma fila |
| Pantalla grande (≥ 1200 px) | 4 | En una misma fila |

## ♿ Accesibilidad
- `label` asociado a cada campo, y `aria-label` en los botones que solo tienen icono (🗑️, +, −).
- `aria-current="page"` en la página activa y `aria-live` en la cantidad del carrito.
- Texto `visually-hidden` en el contador del carrito para lectores de pantalla.

---

## 🤖 Uso de IA y origen del código
Este proyecto se ha desarrollado con la ayuda de **Claude (Anthropic)** como asistente:
- La IA propuso la estructura de componentes y el código de cada fase, que he revisado, probado en el navegador (escritorio, tablet y móvil) y subido paso a paso con un commit por funcionalidad.
- La función `normalizar()` (quitar tildes con `normalize('NFD')` y una expresión regular) es una técnica habitual de JavaScript documentada en MDN.
- Los títulos, autores, años y número de páginas de los libros son reales; los **precios son inventados** para el ejercicio.
- No se ha copiado código de otros repositorios. Las clases de Bootstrap siguen la documentación oficial.