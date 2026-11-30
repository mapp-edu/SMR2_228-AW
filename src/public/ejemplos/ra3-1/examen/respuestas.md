# Respuestas · Examen RA3.1 · TecnoTaller Turia (solución modelo)

## Tarea 1 · Estructura (E1)

- La página usa la plantilla: mismo `header`, menú, `aside` y `footer`. El menú de las cinco páginas incluye «Preguntas frecuentes»; solo `faq.html` lo marca con `aria-current="page"`.
- Hay **dos `nav`**: el menú del sitio (`aria-label="Menú principal"`) y el índice de la página (`aria-label="Índice de la página"`). Las etiquetas distintas permiten que un lector de pantalla los anuncie por separado.
- El índice enlaza a seis `section` por su `id`; el `h1` tiene `id="arriba"` para el enlace «Volver arriba».

## Tarea 2 · Etiquetas y atributos (E2)

| Elemento | Por qué |
|---|---|
| `details` + `summary` | Desplegable nativo: se abre con el teclado y sin JavaScript. |
| `dl` con `dt`/`dd` y `abbr` | Glosario término-definición; las siglas se expanden. |
| `th scope="row" rowspan="2"` | «Lunes a viernes» es la cabecera de las dos filas de mañana y tarde. |
| `figure` + `blockquote` + `figcaption` + `cite` | La cita y su autoría quedan agrupadas. |
| `fieldset` + `legend` en los radios | Agrupa las opciones bajo la pregunta «¿Ya eres cliente?»; comparten `name` para ser excluyentes. |

## Tarea 3 · Del HTML antiguo a HTML5 (E3)

| Código antiguo | Solución | Por qué |
|---|---|---|
| `<A NAME="arriba">` | `id="arriba"` en el `h1` | `name` en anclas está obsoleto; cualquier `id` es un destino. |
| `<DIV ALIGN="center"><FONT…><B><U>` | `h1` y `h2` + CSS | Son títulos; el subrayado se confunde con un enlace. |
| `<B>pregunta</B><BR>respuesta<BR><BR>` | `details` + `summary` | Estructura pregunta-respuesta nativa y accesible. |
| `<MARQUEE>` | `<p class="novedad"><mark>Novedad:</mark> …` | `marquee` nunca fue estándar y el movimiento dificulta la lectura (WCAG 2.2.2). |
| `<P ALIGN="right">` | `.volver { text-align: right; }` | `align` es un atributo de presentación eliminado. |
| `<IMG SRC="flecha_arriba.gif">` sin `alt` | Solo el texto «Volver arriba» | Imagen sin texto alternativo. |

## Tarea 5 · Ventajas de CSS (E5)

1. **Coherencia y reutilización:** la tabla del horario y el formulario salieron con su diseño sin escribir CSS nuevo:
   ```css
   thead th { background-color: var(--color-primario); color: #FFFFFF; }
   ```
2. **Variables:** los resaltados nuevos usan la paleta existente; si cambia el acento, cambian también:
   ```css
   details[open] { border-left: 6px solid var(--color-acento); }
   ```
3. **Adaptación al medio sin tocar el HTML:** dos columnas en pantalla grande y sin índice en papel:
   ```css
   @media (min-width: 1024px) { .faq { display: grid; grid-template-columns: 13rem minmax(0, 1fr); } }
   @media print { .indice, .volver { display: none; } }
   ```

`<font>` mete en el HTML decisiones de aspecto que habría que repetir y cambiar en cada página, y `<marquee>` añade además comportamiento (movimiento). El HTML debe decir **qué es** cada cosa y el CSS **cómo se ve**.

## Tarea 6 · Lenguajes (E6)

| Lenguaje | Tipo | Versión / estándar | Organismo | ¿Aplicación de XML? |
|---|---|---|---|---|
| HTML | De marcas descriptivo | HTML5 / *Living Standard* | WHATWG | No |
| CSS | Hoja de estilo | CSS3 | W3C | No |
| RSS (`noticias.xml`) | De marcas, sindicación | RSS 2.0 | RSS Advisory Board | Sí |
| Sitemap (`sitemap.xml`) | De marcas, datos para buscadores | Sitemaps 0.9 | sitemaps.org | Sí |
| SVG (`img/logo.svg`) | De marcas, gráficos vectoriales | SVG 1.1 | W3C | Sí |

Los lenguajes basados en XML siguen reglas estrictas (un elemento raíz, todo cerrado, atributos entre comillas) y se comprueban abriéndolos en el navegador; HTML5 tiene su propio analizador, tolerante con los errores.

## Tarea 7 · Herramientas (E7)

- Validador del W3C: `faq.html` y `estilos.css` sin errores ni avisos.
- Auditoría de accesibilidad (Lighthouse / axe): sin incidencias en WCAG 2 A y AA.
- Modo adaptable a 375 y 1280 px sin desplazamiento horizontal.
- Problema encontrado: el índice salía en horizontal y con fondo gris, como el menú principal. Con el Inspector vi que le afectaba la regla `nav ul` (también es un `nav`); lo resolví con `.indice ul { display: block; background: none; }`. Además, el índice no se quedaba fijo: le faltaba `align-items: start` al contenedor Grid.
