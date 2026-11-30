---
layout: doc
sidebar: true
outline: [2, 3]
aside: true
title: Solución P2 · Hoja de estilo y plantilla
pageClass: ejercicios-page
---

# 🔑 Solución P2 · Hoja de estilo y plantilla

<ExportPDF />

::: info-box Solución modelo
Esta es **una** solución posible de la [P2](../p2-css-plantilla), sobre la misma entidad ficticia de la [solución de la P1](./p1-solucion): **TecnoTaller Turia**. Los valores de la comparativa de la tarea 1 son los medidos en este modelo; los tuyos serán otros. Compara las **decisiones** y las **justificaciones**, no el diseño.
:::

**Archivos del modelo:** [ver la página en el navegador](../../../ejemplos/ra3-1/p2/index.html){target="_blank"} · [descargar el ZIP](../../../descargas/ra3-1/p2-solucion-modelo.zip){download target="_self"}

::: tip-box Cómo estudiarlo
Abre la página modelo, activa el **modo adaptable** de las herramientas de desarrollo (`Ctrl + Mayús + M`) y cambia el ancho para ver cómo se reorganiza. La hoja `css/estilos.css` está comentada por bloques.
:::

```text
p2/
├── index.html              ← página de la P1 enlazada a css/estilos.css
├── sin-css.html            ← tarea 1: estilos en línea
├── con-css-externa.html    ← tarea 1: los mismos estilos en hoja externa
├── plantilla.html          ← tarea 3: estructura común comentada
├── aviso-legal.html
├── css/
│   ├── comparativa.css     ← tarea 1
│   └── estilos.css         ← tarea 2 (443 líneas comentadas)
└── img/ · media/ · docs/
```

Capturas de referencia del modelo en los tres tamaños:

| Móvil (375 px) | Tableta (768 px) | Escritorio (1280 px) |
|:--:|:--:|:--:|
| ![Página modelo en un móvil](/img/soluciones/ra3-1/p2-movil.png) | ![Página modelo en una tableta](/img/soluciones/ra3-1/p2-tableta.png) | ![Página modelo en escritorio](/img/soluciones/ra3-1/p2-escritorio.png) |

## Tarea 1 · Ventajas de CSS (CE f)

### Las dos versiones

::: code-group

```html [sin-css.html (en línea)]
<body style="background-color: #F4F7F6; color: #1F2A30; font-family: Arial, sans-serif;">
<h1 style="color: #0B4F6C; text-align: center; font-size: 2.4rem;">TecnoTaller Turia</h1>
<nav aria-label="Menú principal" style="background-color: #E3ECEF; padding: 0.5rem; text-align: center;">
```

```css [css/comparativa.css (externa)]
body { background-color: #F4F7F6; color: #1F2A30; font-family: Arial, sans-serif; }
h1   { color: #0B4F6C; text-align: center; font-size: 2.4rem; }
nav  { background-color: #E3ECEF; padding: 0.5rem; text-align: center; }
```

:::

::: info-box ¿Y `bgcolor` o `align`?
Si alguien usa atributos de presentación (`<body bgcolor>`, `<h1 align="center">`), el validador los marca como **obsoletos**. Es una buena ocasión para conectar con el CE d: en HTML5 toda la presentación pasa a CSS.
:::

### Comparativa con datos del modelo

| Aspecto | Estilos en línea | Hoja externa |
|---|---|---|
| Código de estilo en cada página | 3 atributos `style` = **218 bytes** por página | 1 línea `<link>` = **53 bytes** por página |
| Sitio de 20 páginas | 218 × 20 = **4 360 bytes** repetidos | 53 × 20 + 372 (el CSS, una vez) = **1 432 bytes** |
| Cambiar el color principal en 20 páginas | **20 ediciones** como mínimo (una por cada `h1`; más si el color se repite en otros elementos) | **1 edición** en `comparativa.css`. En `estilos.css`, una sola línea: `--color-primario`, que se usa en 9 reglas |
| Caché | Se descarga de nuevo con cada página | El navegador la descarga una vez y la reutiliza |
| Mantenimiento | Hay que buscar cada `style` en todos los ficheros | Un único fichero ordenado por bloques |
| Accesibilidad | El usuario no puede sustituir fácilmente los estilos | Se pueden desactivar o sustituir (alto contraste, lector) y el HTML sigue siendo legible |
| Separación de tareas | Contenido y presentación mezclados | Quien escribe contenido no toca el diseño y al revés |

### Conclusión: ventajas de CSS (mínimo 5)

1. **Un cambio, todo el sitio:** con la hoja externa, cambiar el color principal pasa de 20 ediciones a 1.
2. **Ficheros más ligeros:** en 20 páginas, 1 432 bytes frente a 4 360, y la hoja se guarda en caché.
3. **Coherencia:** todas las páginas comparten las mismas reglas; no hay un `h1` con un azul ligeramente distinto.
4. **HTML limpio y semántico:** el documento solo describe el contenido; es más fácil de leer y de validar.
5. **Adaptación al dispositivo:** las *media queries* permiten un diseño para móvil, otro para escritorio y otro para impresión con el mismo HTML. Con `style` en línea es imposible.
6. **Accesibilidad:** el usuario puede aplicar su propia hoja o desactivar los estilos.
7. **Reutilización:** la misma hoja sirve de base para plantillas y temas.

::: tip-box Para el nivel 4 del CE f
Relacionarlo con los gestores de contenidos del RA1: un **tema de WordPress** es, en esencia, plantillas + hojas de estilo. Cambiar de tema cambia el aspecto de todo el sitio sin tocar ni una entrada, justo la ventaja 1 llevada al extremo.
:::

## Tarea 2 · Hoja de estilo (CE g)

### Comprobación de requisitos

| Requisito | Dónde está en `css/estilos.css` |
|---|---|
| Variables en `:root` (4+ colores, tipografía) | Bloque 1: 7 colores, fuente, tamaño, interlineado, radio, espacio y sombra |
| Fuente web | Noto Sans desde Google Fonts (enlace en el `head`) con alternativas del sistema |
| `box-sizing: border-box` global | Bloque 2 (`*, *::before, *::after`) |
| 6+ tipos de selector | Ver tabla siguiente |
| Enlaces con `:hover` y `:focus` | `a:hover` y `:focus-visible` con contorno ámbar de 3 px |
| Tabla con filas alternas | `tbody tr:nth-child(even)` |
| Formulario | `fieldset`, `legend`, campos a ancho completo, `:user-invalid`, botones |
| Modelo de caja en tarjetas | `article`: `padding`, `border`, `border-radius`, `box-shadow` |
| Menú horizontal con Flexbox | `nav ul { display: flex; flex-wrap: wrap; gap }` |
| Maquetación con Grid y áreas | `body { grid-template-areas: … }` |
| Una columna en móvil, dos desde 768 px | Bloque 3 (móvil primero) + `@media (min-width: 768px)` |
| Estilos de impresión | `@media print`: oculta menú, vídeo, formulario y lateral; imprime la URL de los enlaces externos |
| Transición | Menú, tarjetas (`transform`) y botones; desactivada con `prefers-reduced-motion` |

### Tipos de selector usados

| Tipo | Ejemplo del modelo |
|---|---|
| Etiqueta | `body`, `table`, `article` |
| Clase | `.lema` |
| Id | `#novedades` |
| Descendiente | `body > header h1`, `nav a` |
| Hijo directo | `body > header` |
| Atributo | `a[target="_blank"]`, `a[download]`, `input[type="email"]`, `nav a[aria-current="page"]` |
| Pseudoclase | `:hover`, `:focus-visible`, `:nth-child(even)`, `:first-of-type`, `:user-invalid` |
| Pseudoelemento | `a[target="_blank"]::after` (flecha ↗), `a[download]::before` (⬇), `*::before` |

### Decisiones de diseño (nivel 3)

**Paleta 60-30-10 con contraste medido** (fórmula de luminancia de las WCAG):

| Combinación | Contraste | Uso |
|---|---|---|
| Texto `#1F2A30` sobre fondo `#F4F7F6` | **13,6 : 1** | Texto general (AA pide 4,5) |
| Blanco sobre primario `#0B4F6C` | **8,9 : 1** | Cabecera, pie, cabecera de tabla |
| Primario `#0B4F6C` sobre fondo | **8,3 : 1** | Títulos y enlaces |
| Secundario `#4A6470` sobre fondo | **5,8 : 1** | Pies de foto y fechas |
| Texto `#1F2A30` sobre acento `#F2A541` | **7,2 : 1** | Botón «Enviar» |
| Acento `#F2A541` sobre primario `#0B4F6C` | **4,4 : 1** ⚠️ | **No** sirve para texto normal; solo para bordes, foco y texto grande |

- **Tipografía:** sin remates (Noto Sans) para lectura en pantalla; `clamp()` en el `h1` para que el título escale con la pantalla sin *media queries*.
- **Punto de ruptura en 768 px:** el ancho de una tableta en vertical; por debajo, una columna de 18 rem para el lateral dejaría el contenido demasiado estrecho.
- **Móvil primero:** las reglas generales son para una columna y la *media query* añade la segunda. Así el móvil no descarga reglas que luego anula.

**La cascada en el modelo.** `nav a` (especificidad 0-0-2) da el color azul a los enlaces del menú; `nav a:hover` y `nav a[aria-current="page"]` (0-1-2) ganan por especificidad y lo cambian a blanco sobre azul. Las reglas de impresión están al final del fichero para que, a igual especificidad, ganen por orden.

### Problemas encontrados con las DevTools y cómo se resolvieron

Estos tres problemas aparecieron de verdad al hacer el modelo; son ejemplos de la documentación que se pide para el nivel 3 del CE e:

| Síntoma (modo adaptable, 375 px) | Diagnóstico con el inspector | Solución |
|---|---|---|
| Barra de desplazamiento horizontal: la página medía 433 px | Una columna `1fr` de Grid no encoge por debajo de su contenido más ancho, y un `fieldset` tiene por defecto `min-width: min-content` | `grid-template-columns: minmax(0, 1fr)` y `fieldset { min-width: 0 }` |
| Seguía midiendo 417 px | La tabla de 4 columnas con su relleno no cabía | *Media query* `max-width: 30rem` con menos relleno y letra de 0,875 rem en la tabla |
| En escritorio, las 2 tarjetas no ocupaban todo el ancho | Con `repeat(auto-fit, …)` y el `h2` en `grid-column: 1 / -1`, la tercera pista no quedaba vacía y no se colapsaba | Cambiar `#novedades` a Flexbox: `flex-wrap: wrap` y `flex: 1 1 16rem` en cada tarjeta |

## Tarea 3 · Plantilla y pruebas (CE e)

- **`plantilla.html`:** estructura común (`head`, cabecera, menú con las 4 páginas del sitio, pie) y comentarios `✏️ CONTENIDO VARIABLE` en título, descripción, `h1`, `main` y `aside`. Incluye instrucciones de uso al principio y el uso de `aria-current="page"` para marcar la página actual.
- **Tres tamaños:** 375 × 812 (móvil), 768 × 1024 (tableta) y 1280 × 900 (escritorio). En los tres el ancho del documento coincide con el de la ventana: no hay desplazamiento horizontal. En móvil el menú pasa a dos líneas y el lateral baja debajo del contenido.
- **Validación:** HTML y CSS sin errores en el Nu HTML Checker del W3C (con la comprobación de CSS activada). En el validador CSS del W3C (Jigsaw), selectores recientes como `:user-invalid` o funciones como `clamp()` pueden aparecer como avisos según la versión del perfil elegido; no son errores si se explican.
- **Contraste:** tabla de la tarea 2, comprobable con el selector de color de las DevTools o con el *Contrast Checker* de WebAIM.

## Qué distingue cada nivel de la rúbrica

| CE | Nivel 2 (mínimo) | Qué lleva al nivel 3 | Qué lleva al nivel 4 |
|---|---|---|---|
| **f** | Las dos versiones hechas y 5+ ventajas | Cada ventaja apoyada en un dato de su comparativa (líneas, bytes, ediciones) | Relación con temas de un CMS y mantenimiento real |
| **g** | Todos los elementos funcionando en los tres tamaños | Explica paleta, tipografía, punto de ruptura y al menos un caso de cascada | Contraste comprobado, CSS ordenado por bloques y comentado |
| **e** | Plantilla, pruebas en tres tamaños, validación y contraste | Documenta problemas reales detectados con las DevTools | La plantilla tiene instrucciones y se reutiliza de verdad en la P3 |

::: danger-box Señales de nivel 1
`style` en línea en la versión final, maquetación con `float` o tablas en lugar de Grid/Flexbox, sin *media query*, desplazamiento horizontal en móvil o texto blanco sobre colores claros sin comprobar el contraste.
:::

---

**Volver a:** [Enunciado de la P2](../p2-css-plantilla) · [Índice de prácticas](../)
