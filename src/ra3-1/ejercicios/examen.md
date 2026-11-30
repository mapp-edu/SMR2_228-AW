---
layout: doc
sidebar: true
outline: [2, 3]
aside: true
title: Examen · RA3.1 y RA5
pageClass: ejercicios-page
---

# 📝 Examen · RA3.1 y RA5

<ExportPDF />

::: info-box Datos de la prueba
**Módulo:** 0228 Aplicaciones Web · 2º SMR
**Resultados de aprendizaje:** RA3.1 (lenguajes de marcas: HTML5 y CSS3) y RA5 (Internet y aplicaciones web de escritorio)
**Duración:** 2 horas · Parte A (test): 30 minutos · Parte B (práctica): 90 minutos
**Nombre y apellidos:** ……………………………………………………………… **Fecha:** ……………………
:::

## Instrucciones

- **Parte A:** cada pregunta tiene **una sola respuesta correcta**. Las respuestas incorrectas o en blanco **no restan**.
- **Parte B:** trabaja sobre una **copia** de la carpeta de tu mini sitio de la **P3 del RA3.1**. Necesitarás el fichero [`fragmento-antiguo.html`](../../descargas/ra3-1/examen-fragmento-antiguo.html){download target="_self"} (pulsa el enlace para descargarlo).
- **Material permitido en la parte B:** la web del módulo, la documentación de MDN y los validadores del W3C. No se permite comunicarse con otras personas ni usar asistentes de inteligencia artificial.
- **Entrega de la parte B:** un ZIP con el nombre `apellido-nombre-examen.zip` que contenga la carpeta del sitio, el fichero `respuestas.md` (o `.txt`) y una carpeta `capturas/` con las capturas que se piden.

## Puntuación

| Parte | Contenido | Puntos | Peso |
|---|---|:--:|:--:|
| **A · Test** | 10 preguntas del RA3.1 | 2 | 20 % |
| | 10 preguntas del RA5 | 2 | 20 % |
| **B · Práctica** | Modificación del mini sitio de la P3 (RA3.1) | 6 | 60 % |
| | **Total** | **10** | **100 %** |

Cada pregunta del test vale **0,2 puntos**. Cada elemento de la práctica se califica con la escala de **0 a 4** del módulo y se convierte en puntos según su peso:

| Nivel | Descripción | Puntos del elemento |
|:--:|---|:--:|
| **0** | No entregado o sin relación con lo solicitado. | 0 % del peso |
| **1** | Incompleto o incorrecto. Faltan elementos esenciales. | 25 % del peso |
| **2** | Correcto y completo, pero sin justificar las decisiones. | 50 % del peso |
| **3** | Correcto, completo y justificado. | 75 % del peso |
| **4** | Además, coherente con el resto del proyecto y bien comunicado. | 100 % del peso |

::: warning-box Mínimo para superar
La nota de la prueba es la suma de las dos partes (sobre 10). El **nivel 2** de la escala (5 sobre 10) es el mínimo para superarla.
:::

La tabla completa de cada pregunta y elemento con su RA, su criterio de evaluación y su peso está al final, en [Correspondencia con los criterios de evaluación](#correspondencia-con-los-criterios-de-evaluacion).

## Parte A · Preguntas tipo test (4 puntos)

::: info-box El test se hace en Aules
La parte A es un cuestionario de **20 preguntas** en Aules: 10 del **RA3.1** y 10 del **RA5**, de los criterios de evaluación a–g de cada uno. Cada pregunta vale **0,2 puntos**, tiene una sola respuesta correcta y los errores no restan.

Para practicar, haz el test del [simulacro de examen](./simulacro): tiene el mismo formato y los mismos criterios.
:::

## Parte B · Ejercicio práctico (6 puntos)

### Contexto

La entidad de tu mini sitio (la de la **P3 del RA3.1**) recibe siempre las mismas consultas y quiere una página de **preguntas frecuentes** con opiniones de clientes o socios. También conserva un fragmento de su web de 2004 con algunas preguntas y quiere aprovechar el texto, pero no el código.

### Tarea 1 · Estructura de la página nueva <small>(E1 · RA3.1 · CE b · 0,75 p)</small>

Crea **`faq.html`** a partir de tu plantilla:

- `head` completo, con `title` y `description` **propios**.
- La misma cabecera, menú, `aside` y pie que el resto del sitio.
- El enlace **Preguntas frecuentes** en el menú de **todas** las páginas, con `aria-current="page"` en la página nueva.
- Dentro del `main`, un **índice interno** (`nav` con `aria-label`) que enlace a **al menos cinco `section`** de la página mediante su `id`.
- El `h1` con un `id` para poder **volver arriba** desde el final de la página.
- Jerarquía de encabezados correcta.

### Tarea 2 · Etiquetas y atributos <small>(E2 · RA3.1 · CE c · 1 p)</small>

Dentro de `faq.html` incluye:

1. Al menos **cinco preguntas** con respuesta desplegable (`details` + `summary`), repartidas en al menos dos secciones.
2. Un **glosario** con `dl` de al menos tres términos, usando `<abbr title="…">` en las siglas.
3. Una **tabla de horario** con `caption`, `th scope="col"`, `th scope="row"` y al menos una celda que ocupe dos filas (`rowspan`).
4. Al menos **tres opiniones**, cada una con `figure` + `blockquote` + `figcaption` (con `cite`).
5. Un formulario **«Envía tu pregunta»** con: nombre y correo obligatorios, `select` de tema, un grupo de opciones `radio` dentro de `fieldset` + `legend`, un `textarea` con `minlength` y `maxlength`, casilla obligatoria de privacidad y botón de envío. Cada control con su `label`.

### Tarea 3 · Del HTML antiguo a HTML5 <small>(E3 · RA3.1 · CE d · 1 p)</small>

Descarga y abre el fichero **[`fragmento-antiguo.html`](../../descargas/ra3-1/examen-fragmento-antiguo.html){download target="_self"}**. Reescribe su contenido en **HTML5 semántico** dentro de `faq.html`:

- Ninguna etiqueta ni atributo obsoleto o no estándar (`font`, `u`, `marquee`, `a name`, `align`, `border`…).
- Las preguntas, con `details` + `summary`.
- La novedad que antes se movía, destacada de forma accesible.
- El enlace «Volver arriba» funcionando sin imágenes sin `alt`.

En `respuestas.md`, una tabla con **al menos cuatro cambios**: código antiguo → solución en HTML5/CSS → por qué.

### Tarea 4 · Hoja de estilo <small>(E4 · RA3.1 · CE g · 1,5 p)</small>

Añade al **final** de tu hoja de estilo un bloque comentado **«Preguntas frecuentes»** que consiga:

1. Preguntas desplegables con estilo propio, y la **pregunta abierta resaltada** mediante el selector de atributo `details[open]`.
2. Opiniones en **Flexbox** que bajan de línea si no caben, con **fondo alterno** (`:nth-child`) y unas **comillas decorativas** generadas con `::before`.
3. La sección a la que lleva el índice, **resaltada** con la pseudoclase `:target`.
4. **A partir de 1024 px**, dos columnas con **Grid**: índice a la izquierda y contenido a la derecha, con el índice **fijo** al desplazarse (`position: sticky`).
5. Al **imprimir**, el índice no sale.

Condiciones: ningún atributo `style` ni estilo en línea, y la página se ve **sin desplazamiento horizontal a 375 px**.

### Tarea 5 · Ventajas de las hojas de estilo <small>(E5 · RA3.1 · CE f · 0,5 p)</small>

En `respuestas.md`:

1. Indica **tres ventajas** de CSS que hayas **aprovechado en esta prueba**, cada una con un fragmento de tu propio código como ejemplo.
2. Explica por qué `<font>` y `<marquee>` contradicen la separación entre contenido y presentación.

### Tarea 6 · Lenguajes de marcas del sitio <small>(E6 · RA3.1 · CE a · 0,5 p)</small>

1. Añade la página nueva a **`sitemap.xml`** y una noticia que la anuncie a **`noticias.xml`** (`item` completo con `pubDate` en formato RFC 822 y `lastBuildDate` actualizado). Comprueba que siguen **bien formados**.
2. En `respuestas.md`, una tabla con **todos los lenguajes** que intervienen en tu sitio (HTML, CSS, RSS, sitemap, SVG y, si lo usas, Markdown): tipo, versión o estándar, organismo que lo define y si es o no una **aplicación de XML**.

### Tarea 7 · Herramientas de creación y comprobación <small>(E7 · RA3.1 · CE e · 0,75 p)</small>

1. Valida `faq.html` y tu hoja de estilo con los **validadores del W3C** hasta que no haya errores. Captura los resultados.
2. Pasa la auditoría de **accesibilidad** de Lighthouse (Chrome) o el panel de Accesibilidad de Firefox a `faq.html` y captura el resultado. Si Lighthouse da menos de 90, corrige lo que indique.
3. Con las **herramientas de desarrollo** en modo adaptable, captura la página a **375 y 1280 px**.
4. En `respuestas.md`, anota los problemas encontrados y cómo los corregiste (o «ninguno»).


### Rúbrica de la parte B

En todos los elementos, **nivel 0** = No entregado o sin relación con lo solicitado.

| Elemento | Nivel 1 | Nivel 2 | Nivel 3 | Nivel 4 |
|---|---|---|---|---|
| **E1** · Estructura de la página nueva<br>RA3.1 · CE b · 0,75 p | Falta el `head` propio, la página no comparte la plantilla, el menú no se ha actualizado en todas las páginas, el índice no funciona o la jerarquía es incorrecta. | Página completa con la plantilla, menú actualizado, índice interno funcional con `aria-label` hacia cinco secciones y enlace para volver arriba. | Además explica por qué hay dos `nav` en la página y cómo los distingue un lector de pantalla. | Además la página es coherente con el resto del sitio y el código está ordenado, sangrado y comentado. |
| **E2** · Etiquetas y atributos<br>RA3.1 · CE c · 1 p | Faltan elementos de la lista o se usan de forma incorrecta (preguntas con `<b>` y `<br>`, radios sin `name` común, controles sin `label`…). | Están todos los elementos pedidos y se usan correctamente. | Además justifica en `respuestas.md` la elección de `details`, `dl`, `scope`, `rowspan` y `fieldset`. | Además el contenido es realista y coherente con la entidad, y las preguntas y opiniones están bien redactadas. |
| **E3** · Del HTML antiguo a HTML5<br>RA3.1 · CE d · 1 p | Quedan elementos obsoletos (por ejemplo, `marquee` o `a name`) o hay menos de cuatro cambios explicados. | Fragmento reescrito sin elementos obsoletos, con preguntas desplegables, novedad destacada sin movimiento, volver arriba funcionando y cuatro cambios en la tabla. | Además cada cambio explica la ventaja de la solución (semántica, accesibilidad, estándar). | Además el contenido migrado se integra con las demás preguntas de la página sin duplicados y con el mismo diseño. |
| **E4** · Hoja de estilo<br>RA3.1 · CE g · 1,5 p | Faltan dos o más de los cinco requisitos, hay estilos en línea o la página se desborda en móvil. | Se cumplen los cinco requisitos, sin estilos en línea y sin desplazamiento horizontal a 375 px. | Además los comentarios del bloque explican las decisiones (selectores elegidos, por qué Flexbox en un caso y Grid en otro, punto de ruptura). | Además reutiliza las variables y componentes existentes, resuelve los conflictos con las reglas previas (por ejemplo, el menú principal frente al índice) y el resultado es coherente y accesible. |
| **E5** · Ventajas de las hojas de estilo<br>RA3.1 · CE f · 0,5 p | Ventajas genéricas sin ejemplos o explicación incorrecta de la separación contenido/presentación. | Tres ventajas correctas, cada una con un fragmento de su código, y explicación correcta. | Además explica el mecanismo de cada ventaja (hoja externa, cascada, herencia, variables, media queries). | Además la redacción es clara y los ejemplos muestran el ahorro real de trabajo en su sitio. |
| **E6** · Lenguajes de marcas del sitio<br>RA3.1 · CE a · 0,5 p | Falta la URL o la noticia, algún XML no está bien formado o la tabla clasifica mal los lenguajes. | URL y noticia añadidas, XML bien formados y tabla correcta. | Además justifica qué tienen en común los lenguajes basados en XML y por qué HTML5 no lo es. | Además las fechas son coherentes entre la página, el RSS y el sitemap, y la tabla es clara y completa. |
| **E7** · Herramientas de creación y comprobación<br>RA3.1 · CE e · 0,75 p | No valida, quedan errores sin explicar o falta la auditoría de accesibilidad. | Validación sin errores, auditoría de accesibilidad (90 o más, o problemas corregidos) y capturas a 375 y 1280 px. | Además documenta los problemas encontrados y cómo los resolvió con las herramientas. | Además describe un flujo de trabajo ordenado y las capturas están bien rotuladas. |

## Correspondencia con los criterios de evaluación

| Parte | Elemento | RA | CE | Peso (puntos) |
|---|---|:--:|:--:|:--:|
| A · Test | Preguntas 1 a 10 | RA3.1 | a–g | 2 |
| A · Test | Preguntas 11 a 20 | RA5 | a–g | 2 |
| B · Práctica | E1 · Estructura de la página nueva | RA3.1 | b | 0,75 |
| B · Práctica | E2 · Etiquetas y atributos | RA3.1 | c | 1 |
| B · Práctica | E3 · Del HTML antiguo a HTML5 | RA3.1 | d | 1 |
| B · Práctica | E4 · Hoja de estilo | RA3.1 | g | 1,5 |
| B · Práctica | E5 · Ventajas de las hojas de estilo | RA3.1 | f | 0,5 |
| B · Práctica | E6 · Lenguajes de marcas del sitio | RA3.1 | a | 0,5 |
| B · Práctica | E7 · Herramientas de creación y comprobación | RA3.1 | e | 0,75 |
| | **Total** | | | **10** |

::: tip-box Solución
Cuando se haya corregido el examen podrás consultar la [solución de la parte B](./soluciones/examen-parte-b).
:::

---

**Volver a:** [Índice de prácticas del RA3.1](./) · [Prácticas del RA5](/ra5/ejercicios/)
