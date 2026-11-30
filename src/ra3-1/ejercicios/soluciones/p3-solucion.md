---
layout: doc
sidebar: true
outline: [2, 3]
aside: true
title: Solución P3 · Mini sitio y comparativa
pageClass: ejercicios-page
---

# 🔑 Solución P3 · Mini sitio web y comparativa de lenguajes

<ExportPDF />

::: info-box Solución modelo
Esta es **una** solución posible de la [P3](../p3-sitio-comparativa), sobre la entidad ficticia **TecnoTaller Turia** de las soluciones de la [P1](./p1-solucion) y la [P2](./p2-solucion). La página antigua de la tarea 3 es una **reconstrucción didáctica** con los rasgos típicos de 2005; tú debes analizar una página **real** de web.archive.org.
:::

**Archivos del modelo:** [ver el sitio en el navegador](../../../ejemplos/ra3-1/p3/index.html){target="_blank"} · [descargar el ZIP](../../../descargas/ra3-1/p3-solucion-modelo.zip){download target="_self"}

Comparativa de la tarea 3: [página antigua](../../../ejemplos/ra3-1/p3/comparativa-html/antigua.html){target="_blank"} · [página reescrita en HTML5](../../../ejemplos/ra3-1/p3/comparativa-html/reescrita.html){target="_blank"}

```text
p3/
├── index.html · servicios.html · galeria.html · contacto.html
├── aviso-legal.html
├── sitemap.xml                ← mapa del sitio
├── noticias.xml               ← canal RSS 2.0 con 3 noticias
├── css/estilos.css            ← la hoja de la P2 + bloque 12 (galería, botón)
├── img/
│   ├── logo.svg · favicon.svg ← logotipo vectorial
│   └── galeria/ (6 SVG)
├── media/ · docs/
└── comparativa-html/
    ├── antigua.html           ← portada estilo 2005 (HTML 4.01 Transitional)
    ├── reescrita.html         ← la misma portada en HTML5
    └── reescrita.css
```

## Tarea 1 · Sitio completo (CE g, e)

### Cuatro páginas con la plantilla

Las cuatro páginas (más el aviso legal) salen de `plantilla.html` de la P2: mismo `head`, cabecera, menú y pie; cambian el `title`, la `description`, el `h1` y el `main`. El menú marca la página actual con `aria-current="page"`, y la hoja la resalta con la misma regla que el `:hover`.

| Página | Contenido | Elementos destacados |
|---|---|---|
| `index.html` | Presentación y 3 novedades | Bloque `.destacado` con botón de llamada a la acción; tarjetas `article` |
| `servicios.html` | Servicios, glosario, tarifas | Tabla con `rowspan`/`colspan`, lista ordenada, enlace de descarga |
| `galeria.html` | 6 imágenes y vídeo | `ul.galeria` con Grid `auto-fill`, `figure` + `figcaption`, `loading="lazy"` |
| `contacto.html` | Formulario y dirección | Formulario de la P1, enlaces `tel:` y `mailto:` |

![Página de la galería del sitio modelo](/img/soluciones/ra3-1/p3-galeria.png)

**Organización del CSS para todo el sitio (nivel 3 del CE g).** Una sola hoja, `css/estilos.css`, para todas las páginas. Lo nuevo de la P3 se añade en un bloque 12 al final, sin tocar lo ya probado, y se usan **clases** (`.galeria`, `.destacado`, `.boton`) solo para componentes que no tienen una etiqueta propia. Las variables de `:root` garantizan que la galería y el botón usan la misma paleta.

### `sitemap.xml` y canal RSS

::: code-group

```xml [sitemap.xml (fragmento)]
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://usuario.github.io/tecnotaller-turia/</loc>
    <lastmod>2026-10-20</lastmod>
    <changefreq>weekly</changefreq>
    <priority>1.0</priority>
  </url>
  <!-- … una <url> por página … -->
</urlset>
```

```xml [noticias.xml (fragmento)]
<rss version="2.0" xmlns:atom="http://www.w3.org/2005/Atom">
  <channel>
    <title>Noticias de TecnoTaller Turia</title>
    <link>https://usuario.github.io/tecnotaller-turia/</link>
    <description>Novedades, horarios y campañas del taller.</description>
    <atom:link href="…/noticias.xml" rel="self" type="application/rss+xml"/>
    <item>
      <title>Campaña de limpieza interior</title>
      <link>https://usuario.github.io/tecnotaller-turia/#novedades</link>
      <guid isPermaLink="false">tecnotaller-2026-10-20-limpieza</guid>
      <pubDate>Tue, 20 Oct 2026 09:00:00 +0200</pubDate>
      <description>…</description>
    </item>
    <!-- … 2 item más … -->
  </channel>
</rss>
```

```html [enlace en el head de cada página]
<link rel="alternate" type="application/rss+xml"
      title="Noticias de TecnoTaller Turia" href="noticias.xml">
```

:::

Antes de entregar, comprueba:

- Los dos XML están **bien formados** (se comprueba abriéndolos en el navegador o con `xmllint --noout`).
- `pubDate` en formato RFC 822 (`Tue, 20 Oct 2026 09:00:00 +0200`) y con el **día de la semana correcto**. Es el error más frecuente.
- Las URL de `loc` y `link` son **absolutas** y coinciden con la dirección de publicación.
- El `link rel="alternate"` está en todas las páginas, no solo en la portada.

### Logotipo SVG

```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64" role="img" aria-labelledby="t">
  <title id="t">TecnoTaller Turia</title>
  <circle cx="32" cy="32" r="30" fill="#0B4F6C" stroke="#F4F7F6" stroke-width="2"/>
  <rect x="14" y="16" width="36" height="24" rx="3" fill="#F4F7F6"/>   <!-- pantalla -->
  …
</svg>
```

Es XML: etiquetas que describen formas (`circle`, `rect`, `path`) con sus coordenadas. Por eso se ve nítido a cualquier tamaño y sirve también como favicon. Se añadió un borde claro al círculo porque, sobre la cabecera azul, el logotipo desaparecía (detectado en la captura de escritorio).

### Publicación y validación (CE e)

Proceso modelo con **GitHub Pages**:

1. Crear el repositorio `tecnotaller-turia` y subir el contenido de `p3/` a la rama `main` (con `git push` o con «Add file → Upload files»).
2. *Settings → Pages → Build and deployment*: origen *Deploy from a branch*, rama `main`, carpeta `/ (root)`.
3. Esperar al despliegue (pestaña *Actions*) y abrir `https://usuario.github.io/tecnotaller-turia/`.
4. Sustituir `usuario.github.io/tecnotaller-turia` en `sitemap.xml` y `noticias.xml` por la URL real y volver a subir.
5. Validar las 4 páginas por URL en el validador del W3C y el CSS en el validador CSS.

**Resultado del modelo:** 0 errores y 0 avisos en las 5 páginas, `reescrita.html`, las dos hojas de estilo y los 10 SVG (Nu HTML Checker); los dos XML bien formados (`xmllint`). Sin desplazamiento horizontal a 375, 768 y 1280 px en ninguna página.

::: tip-box Alternativa sin GitHub
Si se publica en el servidor Apache de la P2 del RA5, basta copiar la carpeta a `/var/www/html/tecnotaller/` y comprobar los permisos. Vale igual para el CE e si se documenta.
:::

## Tarea 2 · Lenguajes de marcas del sitio (CE a)

| Lenguaje | Tipo | Organismo que lo define | Versión | Uso en el sitio |
|---|---|---|---|---|
| **HTML** | Marcas descriptivo (semántico) | WHATWG (el W3C lo adopta) | HTML Living Standard | Estructura y contenido de las 5 páginas |
| **CSS** | Hoja de estilo (no es de marcas) | W3C | CSS3, por módulos independientes | Presentación de todo el sitio |
| **XML** | Metalenguaje de marcas (para crear otros lenguajes) | W3C | XML 1.0, 5.ª edición | Base de `sitemap.xml`, `noticias.xml` y los SVG |
| **SVG** | Marcas para gráficos vectoriales (basado en XML) | W3C | SVG 1.1 (2.ª ed.); SVG 2 en desarrollo | Logotipo, favicon e imágenes de la galería |
| **RSS** | Marcas para sindicación (basado en XML) | RSS Advisory Board | RSS 2.0 | Canal `noticias.xml` |
| **Sitemaps** | Marcas para datos (basado en XML) | sitemaps.org (Google, Microsoft, Yahoo) | 0.9 | `sitemap.xml` para buscadores |
| **WebVTT** | Formato de texto para subtítulos (no es de marcas) | W3C | Recomendación candidata | `media/presentacion.vtt` |
| **Markdown** | Marcas ligero | Sin organismo; la especificación de referencia es CommonMark | CommonMark 0.31 | No se usa en el sitio; sí en los apuntes del módulo (EduPress) |
| **JavaScript** | Lenguaje de programación | Ecma International (TC39), como ECMAScript | Edición anual | No se usa todavía (llega en el RA3.2) |

### Justificación de la clasificación (nivel 3)

- **HTML, SVG, RSS y Sitemaps** son lenguajes de marcas **descriptivos**: sus etiquetas dicen *qué es* cada cosa (un título, un círculo, una noticia, una URL), no cómo se ve.
- **XML** no describe ningún contenido concreto: es la sintaxis común (etiquetas bien anidadas, un elemento raíz, comillas en los atributos) con la que se definen SVG, RSS o Sitemaps. Por eso se llama **metalenguaje**.
- **CSS** no tiene marcas: tiene reglas `selector { propiedad: valor }`. Es un lenguaje de **hojas de estilo**, igual que se explica en el apartado 1.3 de los apuntes.
- **WebVTT** y **JavaScript** tampoco son de marcas: el primero es un formato de texto con tiempos; el segundo, un lenguaje de programación.

### Esquema de relaciones (nivel 4)

```mermaid
flowchart LR
  XML([XML · metalenguaje]) --> SVG[SVG · logotipo e imágenes]
  XML --> RSS[RSS · noticias.xml]
  XML --> SM[Sitemaps · sitemap.xml]
  HTML[HTML · páginas] -->|img src| SVG
  HTML -->|link rel=alternate| RSS
  HTML -->|link rel=stylesheet| CSS[CSS · estilos.css]
  HTML -->|track| VTT[WebVTT · subtítulos]
  SM -.->|lo leen| BUS((Buscadores))
  RSS -.->|lo leen| LEC((Lectores RSS))
```

## Tarea 3 · HTML frente a HTML5 (CE d)

### Cómo localizar la página antigua

En `https://web.archive.org/web/2005*/dominio.es` se elige una captura anterior a 2008. Para ver el **código original** sin la barra del archivo, se añade `id_` detrás de la fecha de la URL: `https://web.archive.org/web/20050301000000id_/http://www.dominio.es/`. Después, *Ver código fuente* (Ctrl+U).

### Análisis del código antiguo (modelo)

Rasgos de `comparativa-html/antigua.html`:

- **DOCTYPE** HTML 4.01 *Transitional* con referencia a la DTD, y codificación ISO-8859-1 declarada con `http-equiv`.
- **Presentación en el HTML:** `FONT` (×7), `CENTER`, `MARQUEE`, atributos `BGCOLOR`, `TEXT`, `LINK`, `ALIGN`, `VALIGN`, `WIDTH`, `BORDER`, `CELLPADDING`.
- **Maquetación con tablas:** una tabla de 780 px fijos con celdas para cabecera, menú, contenido y pie; imagen `spacer.gif` para crear huecos.
- **Plugin:** vídeo en Flash con `OBJECT` + `EMBED`.
- **Sin semántica ni accesibilidad:** ningún encabezado real (el título es `FONT SIZE="4"`), imágenes sin `ALT`, sin `lang`, sin `viewport`; pie «Optimizado para Internet Explorer 6 a 800x600».
- **`META keywords`**, que los buscadores ignoran desde hace años.

Pasada por el validador HTML5: **16 errores y 34 avisos** (elementos obsoletos, `img` sin `alt`, `param` obsoleto, `embed` cerrado de más, DOCTYPE antiguo, codificación no UTF-8).

### Código antiguo y reescrito, enfrentados

::: code-group

```html [antigua.html (2005)]
<TD WIDTH="160" VALIGN="top" BGCOLOR="#CCCCCC">
  <IMG SRC="img/spacer.gif" WIDTH="160" HEIGHT="10"><BR>
  <FONT FACE="Verdana, Arial" SIZE="2">
  &nbsp;<A HREF="index.html"><B>Inicio</B></A><BR>
  &nbsp;<A HREF="servicios.html"><B>Servicios</B></A><BR>
  </FONT>
</TD>
<TD WIDTH="620" VALIGN="top">
  <MARQUEE BGCOLOR="#FFFF00"><FONT COLOR="#FF0000">
    <B>¡¡OFERTA!! Limpieza interior por solo 25 euros</B>
  </FONT></MARQUEE>
  <FONT FACE="Verdana, Arial" SIZE="4" COLOR="#003366">
    <B>Bienvenidos a TecnoTaller Turia</B></FONT>
  <OBJECT CLASSID="clsid:D27CDB6E-…" WIDTH="320" HEIGHT="240">
    <EMBED SRC="video/taller.swf" TYPE="application/x-shockwave-flash">
  </OBJECT>
```

```html [reescrita.html (HTML5)]
<nav aria-label="Menú principal">
  <ul>
    <li><a href="../index.html" aria-current="page">Inicio</a></li>
    <li><a href="../servicios.html">Servicios</a></li>
  </ul>
</nav>

<main>
  <p class="oferta">
    <strong>Oferta:</strong> limpieza interior por solo 25 €.
  </p>
  <h1>Bienvenidos a TecnoTaller Turia</h1>

  <video controls width="320" height="180" poster="../img/poster.svg">
    <source src="../media/presentacion.mp4" type="video/mp4">
    <track kind="captions" src="../media/presentacion.vtt" srclang="es">
  </video>
</main>
```

```css [reescrita.css (fragmento)]
body {
  display: grid;
  grid-template-areas: "cabecera" "menu" "principal" "pie";
  max-width: 60rem;      /* antes: TABLE WIDTH="780" */
  margin: 0 auto;        /* antes: CENTER */
  font-family: Verdana, Arial, sans-serif;  /* antes: FONT FACE */
}
.oferta {                /* antes: MARQUEE amarillo y rojo */
  border-left: 6px solid var(--acento);
  background-color: #FFF4E0;
}
@media (min-width: 48rem) {
  body { grid-template-columns: 12rem minmax(0, 1fr); }
}
```

:::

La versión reescrita pasa el validador sin errores ni avisos:

![Portada reescrita en HTML5](/img/soluciones/ra3-1/p3-reescrita.png)

### Semejanzas y diferencias

| # | Aspecto | Página antigua (HTML 4.01) | Versión HTML5 | Ventaja del cambio |
|---|---|---|---|---|
| 1 | Semejanza: sintaxis base | Etiquetas, atributos y anidamiento | Igual | El conocimiento previo sigue sirviendo |
| 2 | Semejanza: enlaces, tablas, imágenes | `A`, `TABLE`, `IMG` | `a`, `table`, `img` (mismos elementos) | Compatibilidad: los navegadores aún muestran la página antigua |
| 3 | DOCTYPE | Largo, con DTD | `<!DOCTYPE html>` | Fácil de recordar; activa el modo estándar |
| 4 | Codificación | ISO-8859-1 con `http-equiv` | `<meta charset="UTF-8">` | Cualquier idioma y símbolo (€) sin entidades |
| 5 | Estructura | Celdas de tabla | `header`, `nav`, `main`, `footer` | Lectores de pantalla y buscadores entienden la página |
| 6 | Título principal | `FONT SIZE="4"` + `B` | `h1` | Jerarquía real de encabezados |
| 7 | Presentación | `FONT`, `CENTER`, `BGCOLOR`, `ALIGN` en el HTML | Todo en `reescrita.css` | Un cambio de diseño no toca el HTML |
| 8 | Ancho | 780 px fijos, «optimizado para 800x600» | `max-width` + Grid + *media query* | Funciona en móvil y en pantallas grandes |
| 9 | Multimedia | Flash con `OBJECT`/`EMBED` | `video` + `source` + `track` | Sin plugins (Flash dejó de funcionar en 2021) y con subtítulos |
| 10 | Avisos animados | `MARQUEE` | Párrafo destacado con CSS | Legible y sin movimiento que distraiga |
| 11 | Accesibilidad | Sin `alt`, sin `lang` | `alt`, `lang="es"`, `aria-label`, `caption`, `scope` | Cumple pautas básicas de accesibilidad |
| 12 | Móvil | Sin `viewport` | `meta viewport` | Se ve a tamaño real en el teléfono |
| 13 | Tabla de precios | `BGCOLOR` por fila, `ALIGN` por celda | `caption`, `thead`, `th scope` + `:nth-child` | Tabla accesible y estilo en una sola regla |

## Qué distingue cada nivel de la rúbrica

| CE | Nivel 2 (mínimo) | Qué lleva al nivel 3 | Qué lleva al nivel 4 |
|---|---|---|---|
| **a** | Tabla con tipo, organismo, versión y uso; sitemap, RSS y SVG funcionando | Explica por qué cada lenguaje está en su categoría (XML como metalenguaje, CSS no es de marcas) | Esquema que relaciona los lenguajes dentro de su sitio |
| **d** | Página antigua analizada, fragmento reescrito y 8+ filas | Cada diferencia con la ventaja que aporta | Código antiguo y nuevo enfrentados, captura del validador de ambos |
| **g** | 4 páginas con la misma hoja, adaptables y validadas | Explica cómo ha organizado el CSS para todo el sitio | Sitio coherente, accesible y publicado |
| **e** | Validación de las 4 páginas y publicación | Documenta el proceso de publicación paso a paso | Flujo completo edición → validación → publicación bien explicado |

::: danger-box Señales de nivel 1
Páginas con estilos distintos (una hoja por página o `style` en línea), XML mal formado o con `pubDate` inventadas, tabla de lenguajes que pone CSS o JavaScript como lenguajes de marcas, «página antigua» que en realidad es de después de 2010 o reescritura que sigue usando tablas para maquetar.
:::

---

**Volver a:** [Enunciado de la P3](../p3-sitio-comparativa) · [Índice de prácticas](../)
