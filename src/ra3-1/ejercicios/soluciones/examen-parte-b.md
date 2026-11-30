---
layout: doc
sidebar: true
outline: [2, 3]
aside: true
title: Solución parte B · Examen RA3.1 y RA5
pageClass: ejercicios-page
---

# 🔑 Solución parte B · Examen RA3.1 y RA5

<ExportPDF />

::: info-box Solución modelo
Resolución de la **parte B (ejercicio práctico, 6 puntos)** del [examen](../examen), hecha sobre el sitio modelo de la P3 (**TecnoTaller Turia**). Tú trabajaste sobre **tu propio sitio**, así que tu código será distinto: compara la **estructura**, el **uso de las etiquetas y del CSS** y las **justificaciones**, y revisa tu trabajo con la rúbrica del final.
:::

**Archivos del modelo:** [ver la página nueva (`faq.html`)](../../../ejemplos/ra3-1/examen/faq.html){target="_blank"} · [respuestas escritas (`respuestas.md`)](../../../ejemplos/ra3-1/examen/respuestas.md){target="_blank"} · [descargar el sitio completo en ZIP](../../../descargas/ra3-1/examen-parte-b-solucion.zip){download target="_self"} · [fragmento antiguo de la prueba](../../../descargas/ra3-1/examen-fragmento-antiguo.html){download target="_self"}

::: tip-box Qué cambia en el sitio modelo
- `faq.html`: página nueva.
- `css/estilos.css`: bloque **13** al final de la hoja; el resto no se toca.
- El enlace del menú en **todas** las páginas, `noticias.xml` y `sitemap.xml`.
- `respuestas.md`: la parte escrita (justificaciones, tablas y problemas encontrados).
:::

## Solución por tareas

### E1 · Estructura de la página nueva <small>(RA3.1 · CE b · 0,75 p)</small>

::: details Enunciado de la tarea
Crea **`faq.html`** a partir de tu plantilla:

- `head` completo, con `title` y `description` **propios**.
- La misma cabecera, menú, `aside` y pie que el resto del sitio.
- El enlace **Preguntas frecuentes** en el menú de **todas** las páginas, con `aria-current="page"` en la página nueva.
- Dentro del `main`, un **índice interno** (`nav` con `aria-label`) que enlace a **al menos cinco `section`** de la página mediante su `id`.
- El `h1` con un `id` para poder **volver arriba** desde el final de la página.
- Jerarquía de encabezados correcta.
:::

**Modelo:** `faq.html` comparte la plantilla; el menú de las cinco páginas incluye «Preguntas frecuentes» y solo la nueva lo marca con `aria-current="page"`. El `h1` tiene `id="arriba"` y al final hay un enlace `href="#arriba"`.

```html
<main class="faq">
  <nav class="indice" aria-label="Índice de la página">
    <h2>En esta página</h2>
    <ul>
      <li><a href="#reparaciones">Reparaciones</a></li>
      <li><a href="#presupuestos">Presupuestos y pago</a></li>
      <li><a href="#recogida">Recogida a domicilio</a></li>
      <li><a href="#horario">Horario</a></li>
      <li><a href="#opiniones">Opiniones</a></li>
      <li><a href="#pregunta">Envía tu pregunta</a></li>
    </ul>
  </nav>
  …
```

**Justificación esperada (nivel 3):** hay dos bloques de navegación (menú del sitio e índice de la página); cada `nav` lleva un `aria-label` distinto para que el lector de pantalla los anuncie como «Menú principal» e «Índice de la página».

**Errores frecuentes:** `id` repetidos o con espacios o tildes; enlaces del índice que no coinciden con ningún `id`; usar `<a name>` (obsoleto) para el destino.

### E2 · Etiquetas y atributos <small>(RA3.1 · CE c · 1 p)</small>

::: details Enunciado de la tarea
Dentro de `faq.html` incluye:

1. Al menos **cinco preguntas** con respuesta desplegable (`details` + `summary`), repartidas en al menos dos secciones.
2. Un **glosario** con `dl` de al menos tres términos, usando `<abbr title="…">` en las siglas.
3. Una **tabla de horario** con `caption`, `th scope="col"`, `th scope="row"` y al menos una celda que ocupe dos filas (`rowspan`).
4. Al menos **tres opiniones**, cada una con `figure` + `blockquote` + `figcaption` (con `cite`).
5. Un formulario **«Envía tu pregunta»** con: nombre y correo obligatorios, `select` de tema, un grupo de opciones `radio` dentro de `fieldset` + `legend`, un `textarea` con `minlength` y `maxlength`, casilla obligatoria de privacidad y botón de envío. Cada control con su `label`.
:::

**Modelo (fragmentos):**

```html
<details open>
  <summary>¿Cuánto tarda una reparación?</summary>
  <p>Normalmente entre <strong>2 y 5 días laborables</strong>.</p>
</details>
```

```html
<tr>
  <th scope="row" rowspan="2">Lunes a viernes</th>
  <td>Mañana</td>
  <td>9:30 – 14:00</td>
</tr>
<tr>
  <td>Tarde</td>
  <td>17:00 – 20:00</td>
</tr>
```

```html
<figure class="opinion">
  <blockquote>
    <p>El cambio a SSD ha hecho que mi portátil de hace seis años parezca nuevo.</p>
  </blockquote>
  <figcaption>— Andrés, <cite>cliente desde 2025</cite></figcaption>
</figure>
```

```html
<fieldset>
  <legend>¿Ya eres cliente?</legend>
  <input type="radio" id="cliente-si" name="cliente" value="si" required>
  <label for="cliente-si">Sí</label>
  <input type="radio" id="cliente-no" name="cliente" value="no">
  <label for="cliente-no">No</label>
</fieldset>
```

**Justificaciones esperadas (nivel 3):** `details` es un desplegable nativo, accesible por teclado y sin JavaScript; `dl` para término-definición; `scope` y `rowspan` para que cada celda quede asociada a su cabecera; `fieldset` + `legend` agrupan los radios bajo una pregunta común.

**Errores frecuentes:** radios con `name` distinto (se pueden marcar los dos); `required` solo en un radio (es correcto: basta con uno del grupo); filas de la tabla con más celdas de las que caben tras el `rowspan`; `cite` usado para el texto de la cita.

### E3 · Del HTML antiguo a HTML5 <small>(RA3.1 · CE d · 1 p)</small>

::: details Enunciado de la tarea
Abre el fichero **[`fragmento-antiguo.html`](../../../descargas/ra3-1/examen-fragmento-antiguo.html){download target="_self"}**. Reescribe su contenido en **HTML5 semántico** dentro de `faq.html`:

- Ninguna etiqueta ni atributo obsoleto o no estándar (`font`, `u`, `marquee`, `a name`, `align`, `border`…).
- Las preguntas, con `details` + `summary`.
- La novedad que antes se movía, destacada de forma accesible.
- El enlace «Volver arriba» funcionando sin imágenes sin `alt`.

En `respuestas.md`, una tabla con **al menos cuatro cambios**: código antiguo → solución en HTML5/CSS → por qué.
:::

**Modelo:** la pregunta 1 y la 2 del fragmento se integran en las secciones «Reparaciones» y «Presupuestos»; la 3 queda así:

```html
<section id="recogida">
  <h2>Recogida a domicilio</h2>
  <details open>
    <summary>¿Recogéis a domicilio?</summary>
    <p class="novedad"><mark>Novedad:</mark> recogida a domicilio en toda la ciudad.</p>
  </details>
</section>
…
<p class="volver"><a href="#arriba">Volver arriba</a></p>
```

| Código antiguo | Solución | Por qué |
|---|---|---|
| `<A NAME="arriba"></A>` | `id="arriba"` en el `h1` | `name` en anclas está obsoleto; cualquier `id` es un destino |
| `<DIV ALIGN="center"><FONT SIZE="5" COLOR="navy"><B><U>` | `<h1>`/`<h2>` + CSS | Es un título; `u` se confunde con un enlace y el aspecto va en CSS |
| `<B>1. ¿Cuánto tarda…?</B><BR>` + respuesta + `<BR><BR>` | `details` + `summary` | Estructura pregunta-respuesta nativa, desplegable y accesible |
| `<MARQUEE>` | `<p>` con `<mark>` y estilo en CSS | `marquee` nunca fue estándar; el movimiento dificulta la lectura y la accesibilidad (WCAG 2.2.2) |
| `<FONT FACE="Verdana" SIZE="2">` envolviendo todo | Tipografía en `body` (variables) | Una sola regla para todo el sitio |
| `<P ALIGN="right">` | `.volver { text-align: right; }` | `align` es un atributo de presentación eliminado |
| `<IMG SRC="flecha_arriba.gif" BORDER="0">` sin `alt` | Texto del enlace (o `alt=""` si se mantiene una flecha decorativa junto al texto) | Imagen sin texto alternativo |
| Entidades `&iquest;`, `&aacute;` | Caracteres directos en UTF-8 | Más legible |

**Errores frecuentes:** sustituir `marquee` por una animación CSS que sigue moviéndose sin control (aceptable solo si respeta `prefers-reduced-motion` y lo justifica); duplicar las preguntas 1 y 2 en dos secciones.

### E4 · Hoja de estilo <small>(RA3.1 · CE g · 1,5 p)</small>

::: details Enunciado de la tarea
Añade al **final** de tu hoja de estilo un bloque comentado **«Preguntas frecuentes»** que consiga:

1. Preguntas desplegables con estilo propio, y la **pregunta abierta resaltada** mediante el selector de atributo `details[open]`.
2. Opiniones en **Flexbox** que bajan de línea si no caben, con **fondo alterno** (`:nth-child`) y unas **comillas decorativas** generadas con `::before`.
3. La sección a la que lleva el índice, **resaltada** con la pseudoclase `:target`.
4. **A partir de 1024 px**, dos columnas con **Grid**: índice a la izquierda y contenido a la derecha, con el índice **fijo** al desplazarse (`position: sticky`).
5. Al **imprimir**, el índice no sale.

Condiciones: ningún atributo `style` ni estilo en línea, y la página se ve **sin desplazamiento horizontal a 375 px**.
:::

**Modelo:** bloque 13 al final de `css/estilos.css` ([ver la hoja completa](../../../ejemplos/ra3-1/examen/css/estilos.css){target="_blank"}).

```css
details[open] { border-left: 6px solid var(--color-acento); }
details[open] > summary { color: var(--color-primario); }

.faq section:target {
  outline: 3px solid var(--color-acento);
  outline-offset: 6px;
}

.opiniones { display: flex; flex-wrap: wrap; gap: var(--espacio); }
.opinion { flex: 1 1 14rem; }
.opinion:nth-child(even) { background-color: var(--color-suave); }
.opinion blockquote::before {
  content: "“";
  display: block;
  font-size: 3rem;
  color: var(--color-acento);
}

.indice ul { display: block; }   /* anula el flex de «nav ul» del menú principal */

@media (min-width: 1024px) {
  .faq {
    display: grid;
    grid-template-columns: 13rem minmax(0, 1fr);
    gap: 1.5rem;
    align-items: start;
  }
  .indice { position: sticky; top: var(--espacio); }
}

@media print { .indice, .volver { display: none; } }
```

**Cómo comprobarlo:** pulsar un enlace del índice y ver el contorno de `:target`; abrir y cerrar preguntas; a 1280 px el índice se queda fijo al desplazarse (si no, suele faltar `align-items: start`: el índice se estira a toda la altura y `sticky` no tiene recorrido); a 375 px, una sola columna sin desbordamiento.

**Nivel 4:** detecta que la regla `nav ul` del menú principal también afecta al índice (es otro `nav`) y la corrige con un selector más específico, no duplicando estilos ni con `!important`.

**Errores frecuentes:** `grid-template-columns: 13rem 1fr` (sin `minmax(0, …)` la tabla puede desbordar); `:nth-child` aplicado al contenedor en vez de a las tarjetas; comillas puestas en el HTML en lugar de con `::before`.

### E5 · Ventajas de las hojas de estilo <small>(RA3.1 · CE f · 0,5 p)</small>

::: details Enunciado de la tarea
En `respuestas.md`:

1. Indica **tres ventajas** de CSS que hayas **aprovechado en esta prueba**, cada una con un fragmento de tu propio código como ejemplo.
2. Explica por qué `<font>` y `<marquee>` contradicen la separación entre contenido y presentación.
:::

**Ventajas que deberían aparecer, con ejemplos del propio código:**

- **Coherencia y reutilización:** la página nueva ha salido con cabecera, menú, tabla y formulario ya diseñados sin escribir una línea de CSS para ellos (las reglas `thead th`, `tbody tr:nth-child(even)`, `form`… existían).
- **Mantenimiento centralizado con variables:** el resaltado de `details[open]` y de `:target` usa `var(--color-acento)`; si cambia la paleta, cambia también lo nuevo.
- **Adaptación al medio sin tocar el HTML:** el mismo `faq.html` se ve en dos columnas a 1280 px, en una en el móvil y sin índice en papel gracias a las media queries.

**Separación contenido/presentación:** `<font>` mete en el HTML decisiones de aspecto (tipo, tamaño, color) que habría que repetir y cambiar página a página; `<marquee>` mezcla además **comportamiento** (movimiento) con el contenido. El HTML debe decir **qué es** cada cosa y el CSS **cómo se ve**.

### E6 · Lenguajes de marcas del sitio <small>(RA3.1 · CE a · 0,5 p)</small>

::: details Enunciado de la tarea
1. Añade la página nueva a **`sitemap.xml`** y una noticia que la anuncie a **`noticias.xml`** (`item` completo con `pubDate` en formato RFC 822 y `lastBuildDate` actualizado). Comprueba que siguen **bien formados**.
2. En `respuestas.md`, una tabla con **todos los lenguajes** que intervienen en tu sitio (HTML, CSS, RSS, sitemap, SVG y, si lo usas, Markdown): tipo, versión o estándar, organismo que lo define y si es o no una **aplicación de XML**.
:::

**Modelo:**

```xml
<url>
  <loc>https://usuario.github.io/tecnotaller-turia/faq.html</loc>
  <lastmod>2026-11-16</lastmod>
  <changefreq>monthly</changefreq>
  <priority>0.5</priority>
</url>
```

```xml
<item>
  <title>Nueva página de preguntas frecuentes</title>
  <link>https://usuario.github.io/tecnotaller-turia/faq.html</link>
  <guid isPermaLink="false">tecnotaller-2026-11-16-faq</guid>
  <pubDate>Mon, 16 Nov 2026 09:00:00 +0100</pubDate>
  <description>Resolvemos las dudas más habituales sobre plazos, presupuestos y recogida a domicilio.</description>
</item>
```

| Lenguaje | Tipo | Versión / estándar | Organismo | ¿Aplicación de XML? |
|---|---|---|---|---|
| HTML | De marcas (descriptivo) | HTML5 / *Living Standard* | WHATWG (y W3C) | No (HTML5 tiene su propia sintaxis; XHTML sí lo era) |
| CSS | Hoja de estilo | CSS3 (módulos) | W3C | No |
| RSS | De marcas (sindicación) | RSS 2.0 | RSS Advisory Board | Sí |
| Sitemap | De marcas (datos para buscadores) | Sitemaps 0.9 | sitemaps.org | Sí |
| SVG | De marcas (gráficos vectoriales) | SVG 1.1 / 2 | W3C | Sí |
| Markdown (si se usa) | De marcas ligero | CommonMark | Comunidad CommonMark | No |

**Nivel 3:** las aplicaciones de XML comparten reglas estrictas (un único elemento raíz, todas las etiquetas cerradas, atributos entre comillas, distinción de mayúsculas) y por eso se pueden comprobar con `xmllint` o abriéndolas en el navegador; HTML5 define su propio analizador, tolerante con los errores.

### E7 · Herramientas de creación y comprobación <small>(RA3.1 · CE e · 0,75 p)</small>

::: details Enunciado de la tarea
1. Valida `faq.html` y tu hoja de estilo con los **validadores del W3C** hasta que no haya errores. Captura los resultados.
2. Pasa la auditoría de **accesibilidad** de Lighthouse (Chrome) o el panel de Accesibilidad de Firefox a `faq.html` y captura el resultado. Si Lighthouse da menos de 90, corrige lo que indique.
3. Con las **herramientas de desarrollo** en modo adaptable, captura la página a **375 y 1280 px**.
4. En `respuestas.md`, anota los problemas encontrados y cómo los corregiste (o «ninguno»).
:::

**Cómo comprobarlo:** validación sin errores de `faq.html` y de la hoja; captura de Lighthouse (categoría *Accesibilidad*) con 90 o más, o explicación de lo corregido; capturas a 375 y 1280 px.

**La solución modelo** valida sin errores ni avisos con el Nu HTML Checker (HTML y CSS), no tiene desplazamiento horizontal a 375, 768 y 1280 px y pasa la auditoría automática de accesibilidad axe-core (WCAG 2 A y AA) sin incidencias.

**Problemas típicos que detecta Lighthouse:** contraste insuficiente del texto sobre `--color-suave`; enlaces sin texto (la flecha del fragmento antiguo); controles de formulario sin `label`; saltos en la jerarquía de encabezados.

## Calificación

### Rúbrica

En todos los elementos, **nivel 0** = No entregado o sin relación con lo solicitado.

| Elemento | Nivel 1 | Nivel 2 | Nivel 3 | Nivel 4 |
|---|---|---|---|---|
| **E1** · Estructura de la página nueva<br>CE b · 0,75 p | Falta el `head` propio, la página no comparte la plantilla, el menú no se ha actualizado en todas las páginas, el índice no funciona o la jerarquía es incorrecta. | Página completa con la plantilla, menú actualizado, índice interno funcional con `aria-label` hacia cinco secciones y enlace para volver arriba. | Además explica por qué hay dos `nav` en la página y cómo los distingue un lector de pantalla. | Además la página es coherente con el resto del sitio y el código está ordenado, sangrado y comentado. |
| **E2** · Etiquetas y atributos<br>CE c · 1 p | Faltan elementos de la lista o se usan de forma incorrecta (preguntas con `<b>` y `<br>`, radios sin `name` común, controles sin `label`…). | Están todos los elementos pedidos y se usan correctamente. | Además justifica en `respuestas.md` la elección de `details`, `dl`, `scope`, `rowspan` y `fieldset`. | Además el contenido es realista y coherente con la entidad, y las preguntas y opiniones están bien redactadas. |
| **E3** · Del HTML antiguo a HTML5<br>CE d · 1 p | Quedan elementos obsoletos (por ejemplo, `marquee` o `a name`) o hay menos de cuatro cambios explicados. | Fragmento reescrito sin elementos obsoletos, con preguntas desplegables, novedad destacada sin movimiento, volver arriba funcionando y cuatro cambios en la tabla. | Además cada cambio explica la ventaja de la solución (semántica, accesibilidad, estándar). | Además el contenido migrado se integra con las demás preguntas de la página sin duplicados y con el mismo diseño. |
| **E4** · Hoja de estilo<br>CE g · 1,5 p | Faltan dos o más de los cinco requisitos, hay estilos en línea o la página se desborda en móvil. | Se cumplen los cinco requisitos, sin estilos en línea y sin desplazamiento horizontal a 375 px. | Además los comentarios del bloque explican las decisiones (selectores elegidos, por qué Flexbox en un caso y Grid en otro, punto de ruptura). | Además reutiliza las variables y componentes existentes, resuelve los conflictos con las reglas previas (por ejemplo, el menú principal frente al índice) y el resultado es coherente y accesible. |
| **E5** · Ventajas de las hojas de estilo<br>CE f · 0,5 p | Ventajas genéricas sin ejemplos o explicación incorrecta de la separación contenido/presentación. | Tres ventajas correctas, cada una con un fragmento de su código, y explicación correcta. | Además explica el mecanismo de cada ventaja (hoja externa, cascada, herencia, variables, media queries). | Además la redacción es clara y los ejemplos muestran el ahorro real de trabajo en su sitio. |
| **E6** · Lenguajes de marcas del sitio<br>CE a · 0,5 p | Falta la URL o la noticia, algún XML no está bien formado o la tabla clasifica mal los lenguajes. | URL y noticia añadidas, XML bien formados y tabla correcta. | Además justifica qué tienen en común los lenguajes basados en XML y por qué HTML5 no lo es. | Además las fechas son coherentes entre la página, el RSS y el sitemap, y la tabla es clara y completa. |
| **E7** · Herramientas de creación y comprobación<br>CE e · 0,75 p | No valida, quedan errores sin explicar o falta la auditoría de accesibilidad. | Validación sin errores, auditoría de accesibilidad (90 o más, o problemas corregidos) y capturas a 375 y 1280 px. | Además documenta los problemas encontrados y cómo los resolvió con las herramientas. | Además describe un flujo de trabajo ordenado y las capturas están bien rotuladas. |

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

**Volver a:** [Enunciado del examen](../examen) · [Índice de prácticas](../)
