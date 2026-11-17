---
layout: doc
sidebar: true
outline: [2, 3]
aside: true
title: Solución P1 · Documento HTML5 semántico
pageClass: ejercicios-page
---

# 🔑 Solución P1 · Documento HTML5 semántico

<ExportPDF />

::: info-box Solución modelo
Esta es **una** solución posible de la [P1](../p1-documento-html5), hecha sobre una entidad ficticia: **TecnoTaller Turia**, un taller de reparación de ordenadores. Tu entidad y tu contenido serán distintos: compara la **estructura**, el **uso de las etiquetas** y la **calidad de las justificaciones**, no el texto.
:::

**Archivos del modelo:** [ver la página en el navegador](../../../ejemplos/ra3-1/p1/index.html){target="_blank"} · [descargar el ZIP](../../../descargas/ra3-1/p1-solucion-modelo.zip){download target="_self"}

::: tip-box Cómo estudiarlo
Abre la página modelo, pulsa `Ctrl + U` para ver su código fuente (está comentado por zonas) y compáralo con el tuyo apartado por apartado.
:::

```text
p1/
├── index.html          ← página de inicio sin estilos
├── aviso-legal.html    ← destino del enlace relativo
├── img/  logo.svg · favicon.svg · taller.svg · poster.svg
├── media/ presentacion.mp4 · presentacion.vtt (subtítulos)
└── docs/ tarifas.pdf   ← destino del enlace de descarga
```

## Tarea 1 · Análisis de una página real (CE b)

Respuesta modelo con una página que todo el grupo conoce: **los apuntes de este módulo** (página *4. Hojas de estilo CSS* del RA3.1). Se analizó el HTML generado por VitePress 1.6.3, que es lo que recibe el navegador.

### DOCTYPE y `head`

| Elemento del `head` | Valor | Función |
|---|---|---|
| `<!DOCTYPE html>` | — | Activa el modo estándar de HTML5 |
| `<html lang="es-ES" dir="ltr">` | — | Idioma (lectores de pantalla, traductores, buscadores) y sentido de escritura |
| `<meta charset>` | `utf-8` | Codificación: tildes y eñes correctas |
| `<meta name="viewport">` | `width=device-width,initial-scale=1` | La página se adapta al ancho del móvil |
| `<title>` | `Hojas de estilo CSS y CSS3 \| Aplicaciones WEB` | Título de la pestaña y del resultado en buscadores |
| `<meta name="description">` | `228-Aplicaciones Web` | Resumen para buscadores. **Es el mismo en todas las páginas**: mejorable |
| `<meta name="generator">` | `VitePress v1.6.3` | Indica la herramienta que generó la página |
| `<link rel="preload stylesheet">` | `assets/style.….css` | Hoja de estilo, con carga anticipada |
| `<link rel="modulepreload">` / `<script type="module">` | `assets/…js` | JavaScript de la aplicación (VitePress es una SPA) |
| `<link rel="icon">` | `img/logo.png` | Favicon |
| `<style>` | variables `--vp-c-brand…` | Colores corporativos inyectados por la plantilla EduPress |

### Zonas del `body` y esquema

```text
body
└── div#app
    └── div.Layout
        ├── header.VPNav ───────────── cabecera
        │   └── nav (menú superior)
        ├── aside.VPSidebar ────────── barra lateral
        │   └── nav#VPSidebarNav
        │       └── section × 3 (grupos de enlaces)
        ├── nav.VPDocAsideOutline ──── índice «En esta página»
        ├── main.main ──────────────── contenido
        │   └── h1 + h2 × 10 + h3 × 9 + table × 4
        ├── footer.VPDocFooter ─────── anterior / siguiente
        │   └── nav.prev-next
        └── footer.VPFooter ────────── pie del sitio
```

**¿Semántica o `div`?** Las dos cosas. Usa `header`, `nav` (4, cada uno con `aria-labelledby` para distinguirlos), `aside`, `main`, `section` y `footer` para las grandes zonas, pero el documento tiene **167 `div`** para la maquetación interna y los componentes. Es lo normal en una página generada por un *framework*: las zonas son semánticas, el relleno no.

::: tip-box Qué se pide realmente
Cualquier web vale. Lo que se evalúa es: DOCTYPE identificado, **4 metadatos o más con su función**, zonas del `body` reconocidas, respuesta razonada a «¿semántica o `div`?» y un árbol legible (a mano, en texto o con Mermaid).
:::

## Tarea 2 · Página de inicio (CE b, c)

El código completo y comentado está en [`index.html` del modelo](../../../ejemplos/ra3-1/p1/index.html){target="_blank"}. Comprobación de los requisitos:

| Requisito | Dónde está en el modelo |
|---|---|
| `head` completo | `charset`, `viewport`, `title`, `description`, `author` y favicon SVG |
| `header` con logotipo y `h1` | logotipo enlazado a `index.html` + `h1` + lema |
| `nav` con 4 enlaces | lista `ul` con anclas a `#servicios`, `#tarifas`, `#novedades`, `#contacto` |
| `main` con 2+ `section` y 2 `article` | 4 `section`; los 2 `article` están en *Novedades* |
| `aside` y `footer` | horario y enlace externo / dirección, `mailto:`, aviso legal |
| Jerarquía `h1` → `h2` → `h3` | un solo `h1`; cada `section` y el `aside` con `h2`; artículos y subapartados con `h3` |
| `strong`, `em`, `abbr`, `time` | párrafo de servicios, lista (SSD, Wi-Fi), fechas de los artículos |
| `blockquote` + `cite` | segundo artículo |
| Listas `ol`, `ul`, `dl` | pasos de trabajo, servicios, glosario |
| `figure` / `figcaption` con `alt` | imagen del taller |
| Vídeo nativo | `video` con `controls`, `poster`, `source` y `track` de subtítulos |
| Tabla | `caption`, `thead`, `tbody`, `rowspan="2"` y `colspan="2"`, `scope` en las cabeceras |
| 5 tipos de enlace | relativo (`aviso-legal.html`), absoluto con `target="_blank" rel="noopener"`, ancla (`#inicio`), `mailto:`, descarga (`download`) |
| Formulario | 9 controles: `text`, `email`, `tel` con `pattern`, `select`, `date`, `radio`, `textarea`, `checkbox`, botones; todos con `label for`; `required` en los obligatorios |

### Justificación de las etiquetas estructurales y metadatos (nivel 3)

| Elección | Por qué |
|---|---|
| `header` y no `div id="cabecera"` | Identifica la cabecera ante lectores de pantalla y buscadores sin depender de nombres inventados |
| `nav` con `aria-label` | Es un bloque de navegación principal; la etiqueta permite saltar a él directamente |
| Un único `main` | Marca el contenido propio de la página; los lectores de pantalla ofrecen «ir al contenido» |
| `section` para servicios, tarifas, novedades y contacto | Son bloques temáticos de la misma página, cada uno con su encabezado |
| `article` para las noticias | Cada noticia tiene sentido por sí sola: podría ir a un canal RSS (se hará en la P3) |
| `aside` para horario y consejos | Información relacionada pero no imprescindible para el contenido principal |
| `footer` con `address` | `address` indica los datos de contacto del responsable de la página |
| `meta viewport` | Sin él, el móvil muestra la página a 980 px y la reduce |
| `meta description` | Es el texto que muestran los buscadores bajo el título |
| Favicon SVG | Un solo fichero vectorial se ve nítido en cualquier tamaño |

### Tabla de 15 etiquetas y 10 atributos (entregable)

| # | Etiqueta | Función |
|---|---|---|
| 1 | `header` | Cabecera de la página o de una sección |
| 2 | `nav` | Bloque de enlaces de navegación principal |
| 3 | `main` | Contenido principal y único de la página |
| 4 | `section` | Bloque temático con su propio encabezado |
| 5 | `article` | Contenido independiente y reutilizable (noticia, entrada) |
| 6 | `aside` | Contenido complementario |
| 7 | `footer` | Pie de la página o de una sección |
| 8 | `figure` / `figcaption` | Imagen (o código, gráfico…) con su pie |
| 9 | `video` | Vídeo nativo sin plugins |
| 10 | `track` | Subtítulos o descripciones de un vídeo |
| 11 | `table` + `caption` | Tabla de datos y su título |
| 12 | `th` | Celda de cabecera de una fila o columna |
| 13 | `dl` / `dt` / `dd` | Lista de términos y definiciones |
| 14 | `abbr` | Abreviatura con su forma completa en `title` |
| 15 | `time` | Fecha u hora legible por máquinas (`datetime`) |
| 16 | `blockquote` / `cite` | Cita en bloque / título de la obra citada |
| 17 | `label` | Texto asociado a un control del formulario |
| 18 | `fieldset` / `legend` | Agrupa controles relacionados con un título |

| # | Atributo | Función |
|---|---|---|
| 1 | `lang` | Idioma del documento |
| 2 | `alt` | Texto alternativo de una imagen |
| 3 | `href` | Destino de un enlace o recurso |
| 4 | `target="_blank"` | Abre el enlace en una pestaña nueva |
| 5 | `rel="noopener"` | Impide que la página abierta controle la nuestra con `window.opener` |
| 6 | `download` | Descarga el fichero en lugar de abrirlo, con el nombre sugerido |
| 7 | `rowspan` / `colspan` | Combina celdas en vertical / horizontal |
| 8 | `scope` | Indica si un `th` es cabecera de fila o de columna |
| 9 | `for` (en `label`) | Asocia la etiqueta con el `id` del control |
| 10 | `required` | Campo obligatorio: el navegador no envía el formulario vacío |
| 11 | `pattern` | Expresión regular que debe cumplir el valor |
| 12 | `datetime` | Fecha en formato ISO (`2026-10-01`) |
| 13 | `controls` / `poster` | Controles del vídeo / imagen previa |

::: info-box Para el nivel 4 del CE c
El contenido es coherente con la entidad (no hay *lorem ipsum*), el código está indentado y comentado por zonas, y las alternativas de imagen describen la imagen y su función, no «imagen1».
:::

## Tarea 3 · Validación (CE e)

**Resultado del modelo:** 0 errores en el validador del W3C (Nu HTML Checker) para `index.html`, `aviso-legal.html` y los SVG.

Incidencias reales que aparecieron al hacer el modelo y cómo se resolvieron (es el tipo de documentación que se espera para el nivel 3):

| Aviso del validador o de WAVE | Causa | Corrección |
|---|---|---|
| *The document is not mappable to XML 1.0 due to two consecutive hyphens in a comment* (×4) | Comentarios separadores del tipo `<!-- ---------- SECCIÓN ---------- -->` | Cambiar los guiones por otro carácter: `<!-- ·········· SECCIÓN ·········· -->` |
| *Long alternative text* (alerta de WAVE con más de 100 caracteres) | `alt` de la imagen del taller demasiado largo | Resumirlo: «Portátil abierto en la mesa del taller, junto a un destornillador y una unidad SSD» |

Errores frecuentes en esta práctica y su causa más habitual:

| Mensaje | Causa típica |
|---|---|
| *An `img` element must have an `alt` attribute* | Imagen sin `alt` (si es decorativa, `alt=""`) |
| *Duplicate ID* | Mismo `id` en dos elementos, a menudo al copiar campos del formulario |
| *The `for` attribute of the `label` element must refer to a non-hidden form control* | `for` que no coincide con ningún `id` |
| *Bad value "" for attribute `action`* | `action=""` vacío; usar `action="#"` o quitar el atributo |
| *Stray end tag* | Etiqueta cerrada dos veces o mal anidada (`<p><ul>…</ul></p>`) |
| *Section lacks heading* (aviso) | `section` sin `h2`; si no tiene título, quizá debería ser un `div` |
| *The `border` attribute on the `table` element is obsolete* | Presentación en HTML: va al CSS en la P2 |
| WAVE: *Missing form label* | Control sin `label` o con `placeholder` como única etiqueta |
| WAVE: *Skipped heading level* | Salto de `h2` a `h4` |

### Flujo de trabajo esperado (nivel 4)

1. VS Code: `!` + Tab (Emmet) para el esqueleto; abreviaturas como `nav>ul>li*4>a` para el menú.
2. Live Server o «Abrir en el navegador» para ver los cambios.
3. Validador W3C (por fichero o pegando el código) → corregir → volver a validar hasta 0 errores.
4. WAVE o panel *Accesibilidad* de las DevTools → corregir alertas.
5. Captura de cada paso para el PDF.

## Qué distingue cada nivel de la rúbrica

| CE | Nivel 2 (mínimo) | Qué lleva al nivel 3 | Qué lleva al nivel 4 |
|---|---|---|---|
| **b** | Análisis con 4+ metadatos y esquema; página con `head` completo y todas las zonas semánticas | Tabla de justificación de etiquetas estructurales y metadatos, como la de arriba | Compara su estructura con la de la web real (p. ej., «la web usa 167 `div`; mi página no necesita ninguno») |
| **c** | Todos los elementos de la lista, sin usos incorrectos, y la tabla de 15 + 10 | Explica por qué cada etiqueta es la adecuada (semántica, accesibilidad) | Contenido propio de su entidad, código limpio, indentado y comentado |
| **e** | VS Code + Emmet, 0 errores en el validador, revisión con WAVE | Tabla de errores encontrados y corrección | Describe su flujo de trabajo con capturas ordenadas |

::: danger-box Señales de nivel 1
Tablas para maquetar, imágenes sin `alt`, `br` para separar bloques, varios `h1`, `label` sin `for`, formularios sin `required` o capturas del validador con errores sin explicar.
:::

---

**Volver a:** [Enunciado de la P1](../p1-documento-html5) · [Índice de prácticas](../)
