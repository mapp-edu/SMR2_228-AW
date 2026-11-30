# Respuestas · Simulacro RA3.1 · TecnoTaller Turia (solución modelo)

## Tarea 1 · Estructura (E1)

- `header`, `nav`, `aside` y `footer` son los de la plantilla: así la página nueva es igual que las demás y el menú está en el mismo sitio.
- En `main` hay cinco `section` (`presentacion`, `ofertas`, `comparativa`, `condiciones`, `avisos`): cada una es un bloque temático con su `h2`. Las ofertas son `article` porque cada tarjeta tiene sentido por sí sola.
- El enlace «Ofertas» se ha añadido al menú de las cinco páginas; solo `ofertas.html` lo marca con `aria-current="page"`, que es lo que usa la hoja para resaltarlo.

## Tarea 2 · Etiquetas y atributos (E2)

| Elemento | Por qué |
|---|---|
| `<del>89 €</del>` | El precio anterior es un contenido que **ya no vale**: `del` lo dice con significado; el tachado es solo su aspecto por defecto. |
| `<strong>69 €</strong>` | El precio nuevo es lo **importante** de la tarjeta. |
| `<time datetime="2026-11-30">` | La fecha de fin se lee en lenguaje natural y las máquinas la entienden en formato ISO. |
| `<abbr title="Random Access Memory">RAM</abbr>` | Expande la sigla al pasar el ratón y para los lectores de pantalla. |
| `<th scope="col">` | Asocia cada cabecera con su columna. |
| `<td colspan="4">` en el `tfoot` | La nota afecta a todas las columnas. |

## Tarea 3 · Del HTML antiguo a HTML5 (E3)

| Código antiguo | Solución | Por qué |
|---|---|---|
| `<TABLE>` de una columna para maquetar | `<section id="condiciones">` | Las tablas son para datos; la sección tiene significado y se adapta al móvil. |
| `<CENTER><FONT SIZE="4" COLOR="#CC0000"><B>` | `<h2>` + `.condiciones h2` en CSS | Es un título. El tamaño, el color y las mayúsculas pasan a la hoja. |
| `<B>Validez:</B> … <BR>` | `<dl>` con `dt` y `dd` | Son pares nombre-valor: la lista de definiciones expresa esa relación. |
| `<BR><BR>` | Márgenes en CSS | Los saltos de línea no son espaciado. |
| `<IMG SRC="boton_llamar.gif" BORDER="0">` sin `alt` | `<a class="boton">Llámanos o pide cita</a>` | El enlace no tenía nombre accesible; ahora es texto que se lee y se amplía. |
| `BGCOLOR`, `CELLPADDING`, `ALIGN` | `background-color`, `padding`, `border-left` | Atributos de presentación eliminados en HTML5. |

## Tarea 5 · Ventajas de CSS (E5)

He cambiado `--color-primario: #0B4F6C;` por `#6B2D5C` en `:root` (capturas `capturas/e5-antes-*.png` y `e5-despues-*.png`). Han cambiado a la vez la cabecera, el menú, los títulos, los enlaces y las tablas de **todas** las páginas, porque todas enlazan la misma hoja y esas reglas usan `var(--color-primario)`. Después he dejado el color original.

1. **Mantenimiento centralizado:** una línea cambia el aspecto de cinco páginas.
2. **Coherencia y reutilización:** la tabla comparativa salió con filas alternas y cabecera oscura sin escribir CSS nuevo, porque las reglas `thead th` y `tbody tr:nth-child(even)` existían desde la P2.
3. **Adaptación sin tocar el HTML:** el mismo `ofertas.html` muestra tres tarjetas por fila a 1280 px, una a 375 px y ninguna imagen al imprimir, solo con media queries.

## Tarea 6 · Lenguajes (E6)

| Fichero | Lenguaje | Tipo | Versión / estándar | Organismo |
|---|---|---|---|---|
| `ofertas.html` (y las páginas con el menú nuevo) | HTML | De marcas descriptivo | HTML5 / *Living Standard* | WHATWG |
| `css/estilos.css` | CSS | Hoja de estilo (no es de marcas) | CSS3 | W3C |
| `noticias.xml` | RSS | De marcas, aplicación de XML | RSS 2.0 | RSS Advisory Board |
| `sitemap.xml` | Sitemap | De marcas, aplicación de XML | Sitemaps 0.9 | sitemaps.org |

Fecha de la noticia: `Mon, 02 Nov 2026 09:00:00 +0100` (en noviembre, la hora peninsular es UTC+1).

## Tarea 7 · Herramientas (E7)

- Validador del W3C: `ofertas.html` y `estilos.css` sin errores ni avisos (`capturas/e7-validador-html.png`, `e7-validador-css.png`).
- Modo adaptable a 375, 768 y 1280 px sin desplazamiento horizontal (`capturas/e7-375.png`, `e7-768.png`, `e7-1280.png`).
- Inspector con el modelo de caja de `.etiqueta` (`capturas/e7-inspector.png`).
- Problema encontrado: la etiqueta de descuento salía en la esquina de la página. Con el Inspector vi que su contenedor no tenía posición; lo resolví con `position: relative` en `.oferta`.
