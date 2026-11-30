---
layout: doc
sidebar: true
outline: [2, 3]
aside: true
title: Solución parte B · Simulacro de examen RA3.1 y RA5
pageClass: ejercicios-page
---

# 🔑 Solución parte B · Simulacro de examen RA3.1 y RA5

<ExportPDF />

::: info-box Solución modelo
Resolución de la **parte B (ejercicio práctico, 6 puntos)** del [simulacro de examen](../simulacro), hecha sobre el sitio modelo de la P3 (**TecnoTaller Turia**). Tú trabajaste sobre **tu propio sitio**, así que tu código será distinto: compara la **estructura**, el **uso de las etiquetas y del CSS** y las **justificaciones**, y revisa tu trabajo con la rúbrica del final.
:::

**Archivos del modelo:** [ver la página nueva (`ofertas.html`)](../../../ejemplos/ra3-1/simulacro/ofertas.html){target="_blank"} · [respuestas escritas (`respuestas.md`)](../../../ejemplos/ra3-1/simulacro/respuestas.md){target="_blank"} · [descargar el sitio completo en ZIP](../../../descargas/ra3-1/simulacro-parte-b-solucion.zip){download target="_self"} · [fragmento antiguo de la prueba](../../../descargas/ra3-1/simulacro-fragmento-antiguo.html){download target="_self"}

::: tip-box Qué cambia en el sitio modelo
- `ofertas.html`: página nueva.
- `css/estilos.css`: bloque **13** al final de la hoja; el resto no se toca.
- El enlace del menú en **todas** las páginas, `noticias.xml` y `sitemap.xml`.
- `respuestas.md`: la parte escrita (justificaciones, tablas y problemas encontrados).
:::

## Solución por tareas

### E1 · Estructura de la página nueva <small>(RA3.1 · CE b · 0,75 p)</small>

::: details Enunciado de la tarea
Crea **`ofertas.html`** a partir de tu plantilla:

- `head` completo, con `title` y `description` **propios** de la página.
- La misma cabecera, menú, `aside` y pie que el resto del sitio.
- El enlace **Ofertas** en el menú de **todas** las páginas, con `aria-current="page"` en la página nueva.
- Un `main` con **al menos tres `section`**, cada una con `id` y su `h2`.
- Jerarquía de encabezados correcta: `h1` → `h2` → `h3`, sin saltos.
:::

**Modelo:** `ofertas.html` comparte el `head` (cambian `title` y `description`), la cabecera, el `aside` y el pie con las demás páginas. El menú de **las cinco páginas** (incluido el aviso legal) tiene el enlace nuevo; solo `ofertas.html` lo marca con `aria-current="page"`. El `main` tiene cinco `section` con `id`: `presentacion`, `ofertas`, `comparativa`, `condiciones` y `avisos`.

**Cómo comprobarlo:** abrir dos páginas antiguas y ver que el menú incluye «Ofertas»; buscar `aria-current` en `ofertas.html`; esquema de encabezados con la extensión *HeadingsMap* o el validador («Outline»).

**Errores frecuentes:** añadir el enlace solo en la página nueva; copiar el `title` de la portada; usar `div` donde va `section`; pasar de `h1` a `h3`.

### E2 · Etiquetas y atributos <small>(RA3.1 · CE c · 1 p)</small>

::: details Enunciado de la tarea
Dentro de `ofertas.html` incluye:

1. Una sección con **tres ofertas**, cada una en un `article` con: `h3`, una **etiqueta de descuento** (`<span class="etiqueta">−20 %</span>`), una imagen en `figure` con `alt` descriptivo y `figcaption`, y el **precio anterior** con `<del>` y el **nuevo** con `<strong>`.
2. La fecha de fin de la campaña con `<time datetime="…">` y al menos una abreviatura con `<abbr title="…">`.
3. Una **tabla comparativa** con `caption`, `thead` (con `th scope="col"`), `tbody` de al menos tres filas y un `tfoot` con una celda que ocupe todas las columnas (`colspan`).
4. Un formulario **«Avísame de nuevas ofertas»** con: correo obligatorio (`type="email"` y `required`), un `select` con al menos tres opciones, una casilla obligatoria de aceptación de la privacidad con enlace al aviso legal y un botón de envío. Cada control con su `label` asociado.
:::

**Modelo (fragmento):**

```html
<article class="oferta">
  <span class="etiqueta">−22 %</span>
  <h3>Cambio a disco SSD de 500 GB</h3>
  <figure>
    <img src="img/galeria/ssd.svg" alt="Unidad SSD lista para instalar" width="320" height="200" loading="lazy">
    <figcaption>Tu equipo arrancará en segundos.</figcaption>
  </figure>
  <p class="precio">Antes <del>89 €</del> · ahora <strong>69 €</strong></p>
</article>
```

```html
<tfoot>
  <tr>
    <td colspan="4">Todos los precios incluyen la clonación del disco antiguo.</td>
  </tr>
</tfoot>
```

**Justificaciones esperadas (nivel 3):** `del` indica un contenido **eliminado** (el precio que ya no vale), no solo tachado; `strong` marca **importancia**; `time datetime` da la fecha en formato que entiende una máquina; `abbr title` expande la sigla; `scope="col"` asocia cada cabecera con su columna para los lectores de pantalla; `colspan="4"` porque la nota afecta a todas las columnas.

**Errores frecuentes:** `<s>` o CSS para el precio antiguo (vale si lo justifica, pero `del` es lo pedido); `alt` vacío o repetido («imagen»); `label` sin `for` o con un `for` que no coincide con el `id`; casilla de privacidad sin `required`.

### E3 · Del HTML antiguo a HTML5 <small>(RA3.1 · CE d · 1 p)</small>

::: details Enunciado de la tarea
Abre el fichero **[`fragmento-antiguo.html`](../../../descargas/ra3-1/simulacro-fragmento-antiguo.html){download target="_self"}**. Reescribe su contenido en **HTML5 semántico** como una nueva `section` de `ofertas.html`:

- Ninguna etiqueta ni atributo obsoleto (`font`, `center`, `b` decorativo, `bgcolor`, `align`, `border`, tablas para maquetar…).
- La presentación, en tu hoja de estilo.
- Resuelve el problema de accesibilidad de la imagen-botón.

En `respuestas.md`, haz una tabla con **al menos cuatro cambios**: código antiguo → solución en HTML5/CSS → por qué.
:::

**Modelo:**

```html
<section id="condiciones" class="condiciones">
  <h2>Condiciones de las ofertas</h2>
  <dl>
    <dt>Validez</dt>   <dd>Hasta fin de existencias.</dd>
    <dt>Garantía</dt>  <dd>2 años en todos los productos.</dd>
    <dt>Pago</dt>      <dd>Efectivo o tarjeta.</dd>
  </dl>
  <p><small>Precios con <abbr title="Impuesto sobre el Valor Añadido">IVA</abbr> incluido.</small></p>
  <p><a class="boton" href="contacto.html">Llámanos o pide cita</a></p>
</section>
```

| Código antiguo | Solución | Por qué |
|---|---|---|
| `<TABLE>` de una columna para maquetar | `<section>` | Las tablas son para datos; la sección tiene significado y se adapta al móvil |
| `<CENTER><FONT SIZE="4" COLOR="#CC0000"><B>` | `<h2>` + reglas en `.condiciones h2` | Es un título: se marca como tal y el aspecto pasa al CSS |
| `<B>Validez:</B> … <BR>` | `<dl>` con `dt`/`dd` | Son pares nombre-valor: la lista de definiciones expresa esa relación |
| `<BR><BR>` para separar | Márgenes en CSS | Los saltos de línea no son espaciado |
| `<I>Precios con IVA…</I>` | `<small>` + `<abbr>` | Es una nota secundaria; la sigla se expande |
| `<IMG SRC="boton_llamar.gif" BORDER="0">` sin `alt` dentro del enlace | Enlace de texto con `class="boton"` | El enlace no tenía nombre accesible; el texto se lee, se traduce y se amplía |
| `BGCOLOR`, `WIDTH`, `CELLPADDING`, `ALIGN` | `background-color`, `padding`, `border-left`… en CSS | Atributos de presentación eliminados en HTML5 |
| Entidades `&iacute;`, `&ntilde;` | Caracteres directos con `UTF-8` | Más legible; la codificación ya está declarada |

**Nivel 4:** usa `dl` (o una lista con `strong` bien justificada) y el bloque encaja visualmente con el resto del sitio.

**Errores frecuentes:** dejar `<b>` y `<br>` «porque siguen siendo válidos» sin plantearse la semántica; mantener la imagen-botón con `alt=""` (el enlace sigue sin nombre).

### E4 · Hoja de estilo <small>(RA3.1 · CE g · 1,5 p)</small>

::: details Enunciado de la tarea
Añade al **final** de tu hoja de estilo un bloque comentado **«Ofertas»** que consiga:

1. Las tarjetas de oferta en una **rejilla Grid que se adapte sola** (`repeat(auto-fit, minmax(…))` o `auto-fill`) y **tres columnas fijas a partir de 1024 px**.
2. La **etiqueta de descuento** colocada sobre la esquina de su tarjeta con `position: absolute`.
3. El precio anterior y el nuevo diferenciados usando las **variables** de tu paleta.
4. Un estilo propio para la sección de condiciones (la del fragmento antiguo).
5. Al **imprimir**, las imágenes de las ofertas no salen.

Condiciones: ningún atributo `style` ni estilo en línea, y la página se ve **sin desplazamiento horizontal a 375 px**.
:::

**Modelo:** bloque 13 al final de `css/estilos.css` ([ver la hoja completa](../../../ejemplos/ra3-1/simulacro/css/estilos.css){target="_blank"}).

```css
.ofertas {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(14rem, 1fr));
  gap: 1.5rem var(--espacio);
}
.ofertas > h2 { grid-column: 1 / -1; }
.oferta { position: relative; }          /* referencia para la etiqueta */
.etiqueta {
  position: absolute;
  top: -0.8rem;
  right: 1rem;
  border-radius: 999px;
  background-color: var(--color-acento);
  color: var(--color-texto);
}
.precio del    { color: var(--color-secundario); }
.precio strong { font-size: 1.4rem; color: var(--color-primario); }

@media (min-width: 1024px) {
  .ofertas { grid-template-columns: repeat(3, minmax(0, 1fr)); }
}
@media print {
  .oferta figure, .etiqueta { display: none; }
}
```

**Cómo comprobarlo:** DevTools a 375 px (una columna, sin desplazamiento), 800 px (dos columnas) y 1280 px (tres); la etiqueta no se escapa de su tarjeta (si falta `position: relative` en la tarjeta, se coloca respecto a la página); vista previa de impresión.

**Errores frecuentes:** olvidar `position: relative` en el contenedor; colores escritos a mano (`#F2A541`) en lugar de variables; usar `<p class="etiqueta">` como primer hijo del `article` y no entender por qué la regla `article > p:first-of-type` le cambia el color (especificidad).

### E5 · Ventajas de las hojas de estilo <small>(RA3.1 · CE f · 0,5 p)</small>

::: details Enunciado de la tarea
Cambia el **color principal** de todo el sitio modificando **una sola línea** de la hoja de estilo. Haz una captura **antes** y otra **después** de dos páginas distintas y deja la línea como estaba.

En `respuestas.md`, explica qué ha ocurrido y por qué, e indica **tres ventajas** de CSS que hayas comprobado durante la prueba.
:::

**Modelo:** cambiar en `:root` la línea `--color-primario: #0B4F6C;` por otro color (por ejemplo, `#6B2D5C`). Cambian a la vez la cabecera, el menú, los títulos, los enlaces y la cabecera de las tablas de **todas** las páginas, porque todas enlazan la misma hoja y todas esas reglas usan `var(--color-primario)`.

**Tres ventajas que deberían aparecer:** mantenimiento centralizado (una línea, todo el sitio); coherencia visual (la página nueva ha heredado cabecera, menú, tablas y formulario sin escribir CSS); adaptación a dispositivos e impresión con media queries sin tocar el HTML. También valen: ficheros más ligeros y en caché, accesibilidad, separación de responsabilidades.

**Nivel 4:** cada ventaja con una prueba concreta de su sitio («la tabla comparativa ya salía con filas alternas porque la regla `tbody tr:nth-child(even)` existía desde la P2»).

### E6 · Lenguajes de marcas del sitio <small>(RA3.1 · CE a · 0,5 p)</small>

::: details Enunciado de la tarea
1. Añade a **`noticias.xml`** una noticia sobre la campaña: `item` con `title`, `link`, `guid`, `pubDate` (formato RFC 822, por ejemplo `Mon, 02 Nov 2026 09:00:00 +0100`) y `description`. Actualiza `lastBuildDate`.
2. Añade la página nueva a **`sitemap.xml`** con `loc`, `lastmod`, `changefreq` y `priority`.
3. Comprueba que los dos ficheros siguen **bien formados** (por ejemplo, abriéndolos en el navegador).
4. En `respuestas.md`, una tabla con **cada fichero que has modificado**: lenguaje, tipo (de marcas, hoja de estilo…), versión o estándar y organismo que lo define.
:::

**Modelo:**

```xml
<item>
  <title>Ofertas de otoño: SSD, memoria y limpieza</title>
  <link>https://usuario.github.io/tecnotaller-turia/ofertas.html</link>
  <guid isPermaLink="false">tecnotaller-2026-11-02-ofertas</guid>
  <pubDate>Mon, 02 Nov 2026 09:00:00 +0100</pubDate>
  <description>Descuentos de hasta el 29 % en cambio a SSD, ampliación de memoria y limpieza interior hasta el 30 de noviembre.</description>
</item>
```

```xml
<url>
  <loc>https://usuario.github.io/tecnotaller-turia/ofertas.html</loc>
  <lastmod>2026-11-02</lastmod>
  <changefreq>weekly</changefreq>
  <priority>0.7</priority>
</url>
```

| Fichero | Lenguaje | Tipo | Versión / estándar | Organismo |
|---|---|---|---|---|
| `ofertas.html` y demás páginas | HTML | De marcas (descriptivo) | HTML5 / *HTML Living Standard* | WHATWG (y W3C) |
| `css/estilos.css` | CSS | **Hoja de estilo**, no de marcas | CSS3 (módulos) | W3C |
| `noticias.xml` | RSS | De marcas, aplicación de XML | RSS 2.0 | RSS Advisory Board |
| `sitemap.xml` | Sitemap | De marcas, aplicación de XML | Sitemaps 0.9 | sitemaps.org (Google, Microsoft, Yahoo) |
| `img/logo.svg` (si se toca) | SVG | De marcas, aplicación de XML | SVG 1.1 / 2 | W3C |

**Atención a la fecha:** en noviembre la hora peninsular es UTC+1, así que el desfase es `+0100`; el día de la semana debe ser correcto (el 2 de noviembre de 2026 es lunes).

**Errores frecuentes:** `pubDate` en formato `2026-11-02`; `&` sin escapar en el texto (rompe el XML); clasificar CSS como lenguaje de marcas.

### E7 · Herramientas de creación y comprobación <small>(RA3.1 · CE e · 0,75 p)</small>

::: details Enunciado de la tarea
1. Valida `ofertas.html` y tu hoja de estilo con los **validadores del W3C** hasta que no haya errores. Captura los resultados.
2. Con las **herramientas de desarrollo** en modo adaptable, captura la página a **375, 768 y 1280 px**.
3. Captura el **Inspector** mostrando el modelo de caja de una etiqueta de descuento.
4. En `respuestas.md`, anota los errores que encontraste y cómo los corregiste (o «ninguno»).
:::

**Cómo comprobarlo:** captura del validador con «Document checking completed. No errors or warnings to show.» para `ofertas.html` y «¡Enhorabuena! No error encontrado» (o equivalente) para la hoja; capturas a 375, 768 y 1280 px sin barra de desplazamiento horizontal; captura del panel *Computed* / *Box model* de `.etiqueta`.

**La solución modelo** valida sin errores ni avisos con el Nu HTML Checker (HTML, CSS y SVG) y no tiene desplazamiento horizontal en ninguno de los tres tamaños.

**Errores frecuentes del validador:** `label` cuyo `for` no coincide con ningún `id`; `id` duplicados al copiar tarjetas; `&` sin escapar en las URL; `alt` ausente.

## Calificación

### Rúbrica

En todos los elementos, **nivel 0** = No entregado o sin relación con lo solicitado.

| Elemento | Nivel 1 | Nivel 2 | Nivel 3 | Nivel 4 |
|---|---|---|---|---|
| **E1** · Estructura de la página nueva<br>CE b · 0,75 p | Falta el `head` propio, la página no comparte la plantilla, el menú no se ha actualizado en todas las páginas o la jerarquía de encabezados es incorrecta. | Página completa con la plantilla del sitio, `head` propio, menú actualizado en todas las páginas con `aria-current` y tres `section` con `id` y `h2`. | Además explica en `respuestas.md` por qué cada zona usa esa etiqueta estructural. | Además la página es indistinguible del resto del sitio y el código está ordenado, sangrado y comentado. |
| **E2** · Etiquetas y atributos<br>CE c · 1 p | Faltan elementos de la lista o se usan de forma incorrecta (imágenes sin `alt`, tabla sin `caption`, controles sin `label`, `<b>` en lugar de `<strong>`…). | Están todos los elementos pedidos y se usan correctamente. | Además justifica en `respuestas.md` la elección de `del`, `strong`, `time`, `abbr`, `scope` y `colspan`. | Además el contenido es realista y coherente con la entidad, y los textos alternativos y etiquetas son claros y útiles. |
| **E3** · Del HTML antiguo a HTML5<br>CE d · 1 p | Quedan etiquetas o atributos obsoletos, se mantiene la tabla de maquetación o hay menos de cuatro cambios explicados. | Fragmento reescrito sin elementos obsoletos, con la presentación en CSS, el problema del botón resuelto y cuatro cambios en la tabla. | Además cada cambio explica la ventaja de la solución HTML5 (semántica, accesibilidad, mantenimiento). | Además usa la estructura más adecuada para el contenido (por ejemplo, una lista de definiciones para los pares «nombre: valor») y el resultado se integra en el diseño del sitio. |
| **E4** · Hoja de estilo<br>CE g · 1,5 p | Faltan dos o más de los cinco requisitos, hay estilos en línea o la página se desborda en móvil. | Se cumplen los cinco requisitos, sin estilos en línea y sin desplazamiento horizontal a 375 px. | Además los comentarios del bloque explican las decisiones (por qué `auto-fit` y `minmax`, por qué `position: relative` en la tarjeta, por qué el punto de ruptura). | Además reutiliza las variables y componentes ya existentes (sin duplicar reglas) y el resultado es coherente y accesible (contraste suficiente, foco visible). |
| **E5** · Ventajas de las hojas de estilo<br>CE f · 0,5 p | No demuestra el cambio de una sola línea o enumera ventajas genéricas sin relación con su trabajo. | Demuestra el cambio con las capturas y enumera tres ventajas correctas. | Además explica el mecanismo (variable en `:root`, hoja externa enlazada en todas las páginas, cascada). | Además relaciona cada ventaja con un ejemplo concreto de su propio código o de la prueba, con una redacción clara. |
| **E6** · Lenguajes de marcas del sitio<br>CE a · 0,5 p | Falta la noticia o la URL, algún fichero XML no está bien formado o la tabla clasifica mal los lenguajes. | Noticia y URL añadidas, XML bien formados y tabla correcta. | Además justifica la clasificación (por qué CSS no es un lenguaje de marcas, por qué RSS y el sitemap son aplicaciones de XML). | Además las fechas son coherentes entre la página, el RSS y el sitemap, y la tabla es clara y completa. |
| **E7** · Herramientas de creación y comprobación<br>CE e · 0,75 p | No valida, quedan errores sin explicar o faltan las capturas en distintos tamaños. | Validación sin errores de la página y del CSS, tres capturas adaptables y captura del Inspector. | Además documenta los errores o avisos encontrados y cómo los resolvió con las herramientas. | Además describe un flujo de trabajo ordenado (editar → ver con Live Server → validar → probar tamaños) y las capturas están bien rotuladas. |

### Puntos de cada elemento según el nivel

| Elemento | Peso | Nivel 0 | Nivel 1 | Nivel 2 | Nivel 3 | Nivel 4 |
|---|:--:|:--:|:--:|:--:|:--:|:--:|
| E1 (CE b) | 0,75 | 0 | 0,188 | 0,375 | 0,563 | 0,75 |
| E2 (CE c) | 1 | 0 | 0,25 | 0,5 | 0,75 | 1 |
| E3 (CE d) | 1 | 0 | 0,25 | 0,5 | 0,75 | 1 |
| E4 (CE g) | 1,5 | 0 | 0,375 | 0,75 | 1,125 | 1,5 |
| E5 (CE f) | 0,5 | 0 | 0,125 | 0,25 | 0,375 | 0,5 |
| E6 (CE a) | 0,5 | 0 | 0,125 | 0,25 | 0,375 | 0,5 |
| E7 (CE e) | 0,75 | 0 | 0,188 | 0,375 | 0,563 | 0,75 |

La nota de la prueba es la suma de la parte A (test, 4 puntos) y la parte B (6 puntos). El **nivel 2** de la escala (5 sobre 10) es el mínimo para superarla.

---

**Volver a:** [Enunciado del simulacro](../simulacro) · [Índice de prácticas](../)
