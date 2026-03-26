# 📚 BookList SPA — Editorial Nova

> Gestor de libros interactivo desarrollado con Vue.js 3 como evaluación del **Módulo 6: Desarrollo de Interfaces Interactivas con Framework Vue** — [Alkemy](https://www.alkemy.org)

![Vue.js](https://img.shields.io/badge/Vue.js-3.x-4FC08D?style=flat-square&logo=vue.js&logoColor=white)
![Vanilla](https://img.shields.io/badge/Build-Single%20File%20SPA-c8392b?style=flat-square)
![Status](https://img.shields.io/badge/Status-Completado-success?style=flat-square)
![Module](https://img.shields.io/badge/Módulo-6-2b6cb0?style=flat-square)

---

## 🎯 Descripción del Proyecto

**BookList** es una Single Page Application (SPA) desarrollada para la Editorial Nova, que permite gestionar un catálogo de libros de manera interactiva y fluida. El proyecto fue construido como prototipo funcional aplicando todos los conceptos del Módulo 6 de Alkemy.

---

## ✨ Funcionalidades

| Feature | Descripción |
|---|---|
| ➕ Agregar libros | Formulario con título, autor, categoría y descripción |
| 📋 Catálogo reactivo | Lista de libros con actualización en tiempo real |
| 🔍 Filtros dinámicos | Búsqueda por texto + filtro por categoría |
| 👁️ Detalle del libro | Vista individual con ruta dinámica por ID |
| 🗑️ Eliminar libros | Eliminación con feedback visual (toast) |
| ⌨️ Atajos de teclado | Enter para agregar libros desde el formulario |
| 📱 Responsive | Adaptable a móvil y escritorio |

---

## 🗂️ Estructura del Proyecto

```
booklist-spa/
├── src/
│   └── index.html          # SPA completa (Vue 3 CDN)
├── docs/
│   └── entrega.pdf         # Documento de entrega con decisiones
├── assets/
│   └── demo-preview.png    # Captura de pantalla
├── README.md               # Este archivo
└── .gitignore
```

> **Nota arquitectural:** El proyecto utiliza Vue 3 via CDN en un único archivo HTML, lo que permite ejecutarlo directamente en el browser sin necesidad de build tools. En un entorno de producción real, se migraría a una estructura Vue CLI / Vite con componentes `.vue` separados.

---

## 🏗️ Arquitectura Vue — Decisiones Técnicas

### Lección 1: Introducción a Vue.js
- Uso de **Vue 3 Composition API** con `setup()`
- Datos reactivos con `ref()` y `reactive()`
- Patrón **MVVM**: el estado es la única fuente de verdad; la UI refleja el modelo automáticamente

### Lección 2: Templates y Rendering
- `v-for` para renderizar la lista de libros con `:key` único
- `v-if` / `v-else` para el estado vacío del catálogo
- `v-show` para descripción del libro y preview del formulario
- `v-bind` (`:class`, `:disabled`) para atributos dinámicos

### Lección 3: Binding de Formularios
- `v-model` en `input`, `select` y `textarea`
- Preview en tiempo real de los datos ingresados
- Validación reactiva con `:disabled` en el botón de submit

### Lección 4: Manejo de Eventos
- `@click.prevent` en el formulario para evitar recarga
- `@keyup.enter` para agregar libros con la tecla Enter
- `@click` con `.once` implícito en acciones de una sola vez
- Feedback con sistema de **toast notifications**

### Lección 5: Manejo de Rutas
- Router SPA personalizado con `ref('inicio' | 'libros' | 'detalle')`
- Rutas simuladas: `/` → inicio, `/libros` → catálogo, `/libros/:id` → detalle
- Navegación programática con función `navigate(route)`
- Paso de parámetros dinámicos por `selectedBookId`

---

## 🚀 Cómo ejecutar

### Opción 1: Directamente en el browser
```bash
# Clonar el repositorio
git clone https://github.com/tu-usuario/booklist-spa.git
cd booklist-spa

# Abrir en el browser
open src/index.html
# o doble click en el archivo
```

### Opción 2: Con servidor local (recomendado)
```bash
# Con Python
python3 -m http.server 8080 --directory src

# Con Node.js (npx)
npx serve src

# Con VS Code
# Instalar extensión "Live Server" → click derecho → "Open with Live Server"
```

Luego abrir: `http://localhost:8080`

---

## 🧪 Conceptos Vue Demostrados

```javascript
// Composition API con setup()
const { createApp, ref, computed, reactive } = Vue;

// Datos reactivos
const books = ref([...]);
const newBook = reactive({ title: '', author: '', category: '', description: '' });

// Computed properties
const filteredBooks = computed(() => books.value.filter(...));
const uniqueAuthors = computed(() => new Set(books.value.map(b => b.author)).size);

// v-model en formulario (binding bidireccional)
// <input v-model="newBook.title" @keyup.enter="addBook" />

// Evento con modificador
// <button @click.prevent="addBook" :disabled="!newBook.title">Agregar</button>

// v-for con key
// <div v-for="book in filteredBooks" :key="book.id">

// Ruta dinámica simulada
function viewDetail(id) {
  selectedBookId.value = id;
  navigate('detalle'); // → /libros/:id
}
```

---

## 📸 Demo

| Vista | Descripción |
|---|---|
| 🏠 Inicio | Hero con estadísticas del catálogo en tiempo real |
| 📚 Catálogo | Sidebar con formulario + grid de libros + filtros |
| 🔍 Detalle | Vista individual con metadata del libro |

---

## 🛠️ Tecnologías

- **Vue.js 3** (Composition API, CDN)
- **Vue Router** (simulado con estado reactivo)
- **HTML5 / CSS3** (CSS Custom Properties, Grid, Flexbox)
- **Google Fonts** (Playfair Display + DM Mono + DM Sans)

---

## 📋 Criterios de Evaluación Cumplidos

- [x] Estructura de componentes Vue correcta
- [x] Binding reactivo con `v-model`
- [x] Directivas `v-if`, `v-for`, `v-show`
- [x] Eventos `@click`, `@keyup.enter`, modificadores
- [x] Rutas y vistas funcionales (Inicio, Lista, Detalle)
- [x] Código modular y reutilizable
- [x] Patrón MVVM aplicado
- [x] Navegación fluida entre vistas

---

## 👤 Autor

Desarrollado como parte del programa **Alkemy — Módulo 6**  
Editorial Nova — Área de Desarrollo Frontend

---

## 📄 Licencia

MIT — libre para uso educativo y de portafolio.
