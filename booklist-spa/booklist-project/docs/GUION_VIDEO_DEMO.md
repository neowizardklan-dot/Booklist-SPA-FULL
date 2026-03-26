# 🎬 GUION — Video Demo BookList SPA
## Módulo 6 Alkemy · Duración estimada: 3–4 minutos

---

## INTRO [0:00 – 0:20]

**[Pantalla: escritorio limpio, abrir index.html en el browser]**

> "Hola, soy [tu nombre]. Les presento **BookList**, mi proyecto del Módulo 6 de Alkemy,
> una Single Page Application para gestionar catálogos de libros, construida con Vue.js 3."

---

## VISTA INICIO [0:20 – 0:45]

**[Pantalla: Vista Home]**

> "La app arranca en la vista de **Inicio**, donde podemos ver las estadísticas del
> catálogo en tiempo real: cantidad de libros registrados, autores únicos y
> categorías disponibles. Todo esto se calcula con **computed properties** de Vue."

*→ Señalar el contador de libros y autores en las tarjetas de estadísticas.*

---

## NAVEGACIÓN AL CATÁLOGO [0:45 – 1:05]

**[Click en "Ver catálogo"]**

> "Al hacer click en 'Ver catálogo', Vue Router nos lleva a la ruta `/libros`.
> Acá vemos el layout principal: el **sidebar con el formulario** a la izquierda
> y la grilla de libros a la derecha."

---

## FORMULARIO — V-MODEL EN ACCIÓN [1:05 – 1:45]

**[Escribir en los campos del formulario]**

> "Demuestro el **binding bidireccional con `v-model`**. Mientras escribo el título
> y el autor, el bloque de preview se actualiza en tiempo real, sin ningún
> evento manual."

*→ Escribir: Título: "Don Quijote de la Mancha" / Autor: "Miguel de Cervantes" /
Categoría: Ficción / una descripción breve.*

> "El botón de 'Agregar' está deshabilitado con `:disabled` hasta que los tres
> campos obligatorios estén completos."

*→ Mostrar que el botón está gris, luego llenar categoría.*

---

## AGREGAR LIBRO [1:45 – 2:10]

**[Click en "Agregar libro" y también Enter en otro libro]**

> "Agrego el libro con el botón. La lista se actualiza instantáneamente gracias
> a la reactividad de Vue, y aparece un **toast de confirmación**."

> "También puedo usar la tecla **Enter** directamente desde el input. Lo demuestro
> con otro libro."

*→ Escribir otro libro y presionar Enter.*

---

## FILTROS REACTIVOS [2:10 – 2:35]

**[Usar el campo de búsqueda y el selector de categoría]**

> "El sistema incluye filtros reactivos. Al escribir en el buscador, los libros
> se filtran en tiempo real usando una **computed property**. También puedo filtrar
> por categoría."

*→ Escribir "Cervantes" en el buscador. Luego filtrar por "Ficción".*

> "Si no hay resultados, la directiva **`v-if`** muestra un estado vacío descriptivo."

*→ Escribir algo sin resultados para mostrar el empty state.*

---

## DETALLE DEL LIBRO — RUTA DINÁMICA [2:35 – 3:05]

**[Click en "Ver detalle" de un libro]**

> "Al hacer click en 'Ver detalle', navegamos a la ruta dinámica `/libros/:id`.
> El componente recibe el ID del libro como parámetro y muestra toda la
> información: título, autor, categoría, descripción y fecha de registro."

*→ Señalar la ruta en la URL, la info del libro, el botón de volver.*

> "Desde acá también puedo eliminar el libro. Si vuelvo al catálogo, la lista
> ya no lo incluye."

---

## ELIMINAR — VISTA FINAL [3:05 – 3:25]

**[Eliminar un libro desde la lista]**

> "La eliminación desde el catálogo también dispara el toast de feedback.
> La lista se actualiza de forma inmediata gracias al estado reactivo."

---

## CIERRE [3:25 – 3:50]

**[Volver a la vista de inicio]**

> "Para cerrar: BookList implementa todos los conceptos del Módulo 6 —
> Composition API, v-model, directivas, manejo de eventos y navegación por rutas."

> "El código está disponible en GitHub. ¡Gracias!"

---

## 📋 CHECKLIST ANTES DE GRABAR

- [ ] Browser en pantalla completa (F11)
- [ ] Zoom del browser al 110% para mejor visibilidad
- [ ] Limpiar historial de búsquedas del browser
- [ ] Cerrar notificaciones del sistema
- [ ] Micrófono probado
- [ ] Grabar con OBS, Loom, o Quicktime (Mac)
- [ ] Resolución mínima: 1280x720

## 🎥 HERRAMIENTAS RECOMENDADAS

| Tool | Uso | Link |
|---|---|---|
| **Loom** | Grabación rápida + link compartible | loom.com |
| **OBS Studio** | Grabación profesional local | obsproject.com |
| **Screencastify** | Extension Chrome | Chrome Web Store |
| **Quicktime** | Mac nativo | Incluido en macOS |
