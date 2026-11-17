---
layout: doc
sidebar: true
outline: [2, 3]
aside: true
title: Simulacro de examen · RA3.1 y RA5
pageClass: ejercicios-page
---

# 🧪 Simulacro de examen · RA3.1 y RA5

<ExportPDF />

::: info-box Datos de la prueba
**Módulo:** 0228 Aplicaciones Web · 2º SMR
**Resultados de aprendizaje:** RA3.1 (lenguajes de marcas: HTML5 y CSS3) y RA5 (Internet y aplicaciones web de escritorio)
**Duración:** 2 horas · Parte A (test): 30 minutos · Parte B (práctica): 90 minutos
**Nombre y apellidos:** ……………………………………………………………… **Fecha:** ……………………
:::

::: tip-box Para qué sirve el simulacro
Tiene la **misma estructura, duración y criterios** que el examen. Úsalo para medir el tiempo, comprobar que tu sitio de la P3 está listo para modificarlo y repasar lo que falle. No cuenta para la nota.
:::

## Instrucciones

- **Parte A:** cada pregunta tiene **una sola respuesta correcta**. Las respuestas incorrectas o en blanco **no restan**.
- **Parte B:** trabaja sobre una **copia** de la carpeta de tu mini sitio de la **P3 del RA3.1**. Necesitarás el fichero [`fragmento-antiguo.html`](../../descargas/ra3-1/simulacro-fragmento-antiguo.html){download target="_self"} (pulsa el enlace para descargarlo).
- **Material permitido en la parte B:** la web del módulo, la documentación de MDN y los validadores del W3C. No se permite comunicarse con otras personas ni usar asistentes de inteligencia artificial.
- **Entrega de la parte B:** un ZIP con el nombre `apellido-nombre-simulacro.zip` que contenga la carpeta del sitio, el fichero `respuestas.md` (o `.txt`) y una carpeta `capturas/` con las capturas que se piden.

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

### RA3.1 · Lenguajes de marcas: HTML5 y CSS3

**1.** ¿Cuál de los siguientes **no** es un lenguaje de marcas? <small>· RA3.1 · CE a · 0,2 p</small>

- a) SVG
- b) XML
- c) CSS
- d) Markdown

**2.** ¿Qué elemento agrupa los metadatos del documento, como la codificación o el título de la pestaña? <small>· RA3.1 · CE b · 0,2 p</small>

- a) `<head>`
- b) `<header>`
- c) `<body>`
- d) `<meta>`

**3.** ¿Para qué sirve `<meta name="viewport" content="width=device-width, initial-scale=1">`? <small>· RA3.1 · CE b · 0,2 p</small>

- a) Indica la codificación de caracteres
- b) Define la descripción que muestran los buscadores
- c) Ajusta el ancho de la página al de la pantalla del dispositivo
- d) Enlaza la hoja de estilo

**4.** En `<img src="logo.svg" alt="Logotipo del taller">`, ¿qué función tiene el atributo `alt`? <small>· RA3.1 · CE c · 0,2 p</small>

- a) Muestra un globo de ayuda al pasar el ratón
- b) Indica una ruta alternativa si la imagen no carga
- c) Fija el tamaño de la imagen
- d) Ofrece un texto alternativo para quien no puede ver la imagen

**5.** Quieres que el usuario elija **una sola** opción entre «Mañana» y «Tarde». ¿Qué usas? <small>· RA3.1 · CE c · 0,2 p</small>

- a) Dos `input type="checkbox"` con distinto `name`
- b) Dos `input type="radio"` con el mismo `name`
- c) Dos `input type="radio"` con distinto `name`
- d) Un `textarea`

**6.** ¿Cuál es el DOCTYPE de HTML5? <small>· RA3.1 · CE d · 0,2 p</small>

- a) `<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN">`
- b) `<?xml version="1.0"?>`
- c) `<html version="5">`
- d) `<!DOCTYPE html>`

**7.** ¿Qué etiqueta de HTML 4 desapareció en HTML5 porque su función corresponde a CSS? <small>· RA3.1 · CE d · 0,2 p</small>

- a) `<center>`
- b) `<section>`
- c) `<strong>`
- d) `<table>`

**8.** ¿Qué herramienta comprueba si un documento HTML cumple el estándar? <small>· RA3.1 · CE e · 0,2 p</small>

- a) Emmet
- b) La extensión Live Server
- c) El validador del W3C (validator.w3.org)
- d) caniuse.com

**9.** ¿Qué ventaja aporta enlazar una misma hoja de estilo externa en todas las páginas? <small>· RA3.1 · CE f · 0,2 p</small>

- a) Se cambia el aspecto de todo el sitio modificando un único fichero
- b) Las páginas funcionan sin servidor web
- c) El HTML se valida automáticamente
- d) Los buscadores ignoran el diseño

**10.** Un párrafo tiene `class="aviso"` e `id="principal"`. Con las reglas `p { color: green; }`, `.aviso { color: blue; }` y `#principal { color: red; }`, ¿de qué color se ve? <small>· RA3.1 · CE g · 0,2 p</small>

- a) Verde
- b) Azul
- c) Rojo
- d) Negro, el color por defecto

### RA5 · Internet y aplicaciones web de escritorio

**11.** ¿Qué es una aplicación web de escritorio? <small>· RA5 · CE a · 0,2 p</small>

- a) Un programa que se instala en cada equipo y guarda los datos en local
- b) Una aplicación que ofrece en el navegador las funciones de un programa de escritorio, con los datos y el proceso en un servidor
- c) Una extensión del navegador
- d) Un fondo de escritorio animado

**12.** ¿Cuál es un **inconveniente** de las aplicaciones web frente a las instaladas? <small>· RA5 · CE a · 0,2 p</small>

- a) Hay que instalarlas en cada equipo
- b) Solo funcionan en Windows
- c) Dependen de la conexión con el servidor
- d) No admiten varios usuarios

**13.** ¿Cuál de estas aplicaciones es un webmail que se instala en un servidor web con PHP? <small>· RA5 · CE b · 0,2 p</small>

- a) Thunderbird
- b) Dovecot
- c) Postfix
- d) Roundcube

**14.** Tras instalar Roundcube, al abrir `http://192.168.1.50/roundcube` aparece un error **404**. ¿Qué indica? <small>· RA5 · CE b · 0,2 p</small>

- a) Un error interno de PHP
- b) Que el servidor no encuentra ese recurso; por ejemplo, el alias de Apache no está activado
- c) Que la contraseña es incorrecta
- d) Que el servidor está saturado

**15.** ¿Qué protocolo usa un webmail para leer el buzón **manteniendo los mensajes en el servidor**? <small>· RA5 · CE c · 0,2 p</small>

- a) SMTP
- b) POP3
- c) IMAP
- d) HTTP

**16.** ¿Qué registro DNS indica qué servidor recibe el correo de un dominio? <small>· RA5 · CE c · 0,2 p</small>

- a) MX
- b) A
- c) CNAME
- d) AAAA

**17.** En el laboratorio, ¿cómo consigues que lo que se envía a `info@aw.local` llegue a Ana y a Luis? <small>· RA5 · CE d · 0,2 p</small>

- a) Creando el usuario `info` con `adduser`
- b) Creando una carpeta «Info» en Roundcube
- c) Cambiando `$config['mail_domain']`
- d) Añadiendo `info: ana, luis` a `/etc/aliases` y ejecutando `newaliases`

**18.** ¿Dónde compruebas si Postfix ha entregado un mensaje (`status=sent`)? <small>· RA5 · CE e · 0,2 p</small>

- a) `/var/log/mail.log`
- b) `/var/log/apache2/access.log`
- c) `/etc/roundcube/config.inc.php`
- d) `/var/www/html`

**19.** ¿Qué estándar permite sincronizar el calendario de Nextcloud con el móvil o con Thunderbird? <small>· RA5 · CE f · 0,2 p</small>

- a) SMTP
- b) CalDAV
- c) FTP
- d) RSS

**20.** ¿Qué elemento de un calendario web permite registrar un pendiente con fecha límite, prioridad y porcentaje completado? <small>· RA5 · CE g · 0,2 p</small>

- a) Un evento periódico
- b) Un recordatorio
- c) Una tarea (VTODO)
- d) Un calendario público


## Parte B · Ejercicio práctico (6 puntos)

### Contexto

La entidad de tu mini sitio (la de la **P3 del RA3.1**) lanza una **campaña de ofertas de temporada** y quiere una página nueva en la web. Además, ha encontrado en un disco antiguo un fragmento de su web de 2006 con las condiciones de las ofertas y quiere reutilizar el texto, pero no el código.

::: tip-box Si tu entidad no vende nada
Adapta el tema sin cambiar las tareas: un club o una asociación puede publicar «Actividades de temporada» con **cuota habitual / cuota rebajada** o **plazas libres** en lugar de precios.
:::

### Tarea 1 · Estructura de la página nueva <small>(E1 · RA3.1 · CE b · 0,75 p)</small>

Crea **`ofertas.html`** a partir de tu plantilla:

- `head` completo, con `title` y `description` **propios** de la página.
- La misma cabecera, menú, `aside` y pie que el resto del sitio.
- El enlace **Ofertas** en el menú de **todas** las páginas, con `aria-current="page"` en la página nueva.
- Un `main` con **al menos tres `section`**, cada una con `id` y su `h2`.
- Jerarquía de encabezados correcta: `h1` → `h2` → `h3`, sin saltos.

### Tarea 2 · Etiquetas y atributos <small>(E2 · RA3.1 · CE c · 1 p)</small>

Dentro de `ofertas.html` incluye:

1. Una sección con **tres ofertas**, cada una en un `article` con: `h3`, una **etiqueta de descuento** (`<span class="etiqueta">−20 %</span>`), una imagen en `figure` con `alt` descriptivo y `figcaption`, y el **precio anterior** con `<del>` y el **nuevo** con `<strong>`.
2. La fecha de fin de la campaña con `<time datetime="…">` y al menos una abreviatura con `<abbr title="…">`.
3. Una **tabla comparativa** con `caption`, `thead` (con `th scope="col"`), `tbody` de al menos tres filas y un `tfoot` con una celda que ocupe todas las columnas (`colspan`).
4. Un formulario **«Avísame de nuevas ofertas»** con: correo obligatorio (`type="email"` y `required`), un `select` con al menos tres opciones, una casilla obligatoria de aceptación de la privacidad con enlace al aviso legal y un botón de envío. Cada control con su `label` asociado.

### Tarea 3 · Del HTML antiguo a HTML5 <small>(E3 · RA3.1 · CE d · 1 p)</small>

Descarga y abre el fichero **[`fragmento-antiguo.html`](../../descargas/ra3-1/simulacro-fragmento-antiguo.html){download target="_self"}**. Reescribe su contenido en **HTML5 semántico** como una nueva `section` de `ofertas.html`:

- Ninguna etiqueta ni atributo obsoleto (`font`, `center`, `b` decorativo, `bgcolor`, `align`, `border`, tablas para maquetar…).
- La presentación, en tu hoja de estilo.
- Resuelve el problema de accesibilidad de la imagen-botón.

En `respuestas.md`, haz una tabla con **al menos cuatro cambios**: código antiguo → solución en HTML5/CSS → por qué.

### Tarea 4 · Hoja de estilo <small>(E4 · RA3.1 · CE g · 1,5 p)</small>

Añade al **final** de tu hoja de estilo un bloque comentado **«Ofertas»** que consiga:

1. Las tarjetas de oferta en una **rejilla Grid que se adapte sola** (`repeat(auto-fit, minmax(…))` o `auto-fill`) y **tres columnas fijas a partir de 1024 px**.
2. La **etiqueta de descuento** colocada sobre la esquina de su tarjeta con `position: absolute`.
3. El precio anterior y el nuevo diferenciados usando las **variables** de tu paleta.
4. Un estilo propio para la sección de condiciones (la del fragmento antiguo).
5. Al **imprimir**, las imágenes de las ofertas no salen.

Condiciones: ningún atributo `style` ni estilo en línea, y la página se ve **sin desplazamiento horizontal a 375 px**.

### Tarea 5 · Ventajas de las hojas de estilo <small>(E5 · RA3.1 · CE f · 0,5 p)</small>

Cambia el **color principal** de todo el sitio modificando **una sola línea** de la hoja de estilo. Haz una captura **antes** y otra **después** de dos páginas distintas y deja la línea como estaba.

En `respuestas.md`, explica qué ha ocurrido y por qué, e indica **tres ventajas** de CSS que hayas comprobado durante la prueba.

### Tarea 6 · Lenguajes de marcas del sitio <small>(E6 · RA3.1 · CE a · 0,5 p)</small>

1. Añade a **`noticias.xml`** una noticia sobre la campaña: `item` con `title`, `link`, `guid`, `pubDate` (formato RFC 822, por ejemplo `Mon, 02 Nov 2026 09:00:00 +0100`) y `description`. Actualiza `lastBuildDate`.
2. Añade la página nueva a **`sitemap.xml`** con `loc`, `lastmod`, `changefreq` y `priority`.
3. Comprueba que los dos ficheros siguen **bien formados** (por ejemplo, abriéndolos en el navegador).
4. En `respuestas.md`, una tabla con **cada fichero que has modificado**: lenguaje, tipo (de marcas, hoja de estilo…), versión o estándar y organismo que lo define.

### Tarea 7 · Herramientas de creación y comprobación <small>(E7 · RA3.1 · CE e · 0,75 p)</small>

1. Valida `ofertas.html` y tu hoja de estilo con los **validadores del W3C** hasta que no haya errores. Captura los resultados.
2. Con las **herramientas de desarrollo** en modo adaptable, captura la página a **375, 768 y 1280 px**.
3. Captura el **Inspector** mostrando el modelo de caja de una etiqueta de descuento.
4. En `respuestas.md`, anota los errores que encontraste y cómo los corregiste (o «ninguno»).


### Rúbrica de la parte B

En todos los elementos, **nivel 0** = No entregado o sin relación con lo solicitado.

| Elemento | Nivel 1 | Nivel 2 | Nivel 3 | Nivel 4 |
|---|---|---|---|---|
| **E1** · Estructura de la página nueva<br>RA3.1 · CE b · 0,75 p | Falta el `head` propio, la página no comparte la plantilla, el menú no se ha actualizado en todas las páginas o la jerarquía de encabezados es incorrecta. | Página completa con la plantilla del sitio, `head` propio, menú actualizado en todas las páginas con `aria-current` y tres `section` con `id` y `h2`. | Además explica en `respuestas.md` por qué cada zona usa esa etiqueta estructural. | Además la página es indistinguible del resto del sitio y el código está ordenado, sangrado y comentado. |
| **E2** · Etiquetas y atributos<br>RA3.1 · CE c · 1 p | Faltan elementos de la lista o se usan de forma incorrecta (imágenes sin `alt`, tabla sin `caption`, controles sin `label`, `<b>` en lugar de `<strong>`…). | Están todos los elementos pedidos y se usan correctamente. | Además justifica en `respuestas.md` la elección de `del`, `strong`, `time`, `abbr`, `scope` y `colspan`. | Además el contenido es realista y coherente con la entidad, y los textos alternativos y etiquetas son claros y útiles. |
| **E3** · Del HTML antiguo a HTML5<br>RA3.1 · CE d · 1 p | Quedan etiquetas o atributos obsoletos, se mantiene la tabla de maquetación o hay menos de cuatro cambios explicados. | Fragmento reescrito sin elementos obsoletos, con la presentación en CSS, el problema del botón resuelto y cuatro cambios en la tabla. | Además cada cambio explica la ventaja de la solución HTML5 (semántica, accesibilidad, mantenimiento). | Además usa la estructura más adecuada para el contenido (por ejemplo, una lista de definiciones para los pares «nombre: valor») y el resultado se integra en el diseño del sitio. |
| **E4** · Hoja de estilo<br>RA3.1 · CE g · 1,5 p | Faltan dos o más de los cinco requisitos, hay estilos en línea o la página se desborda en móvil. | Se cumplen los cinco requisitos, sin estilos en línea y sin desplazamiento horizontal a 375 px. | Además los comentarios del bloque explican las decisiones (por qué `auto-fit` y `minmax`, por qué `position: relative` en la tarjeta, por qué el punto de ruptura). | Además reutiliza las variables y componentes ya existentes (sin duplicar reglas) y el resultado es coherente y accesible (contraste suficiente, foco visible). |
| **E5** · Ventajas de las hojas de estilo<br>RA3.1 · CE f · 0,5 p | No demuestra el cambio de una sola línea o enumera ventajas genéricas sin relación con su trabajo. | Demuestra el cambio con las capturas y enumera tres ventajas correctas. | Además explica el mecanismo (variable en `:root`, hoja externa enlazada en todas las páginas, cascada). | Además relaciona cada ventaja con un ejemplo concreto de su propio código o de la prueba, con una redacción clara. |
| **E6** · Lenguajes de marcas del sitio<br>RA3.1 · CE a · 0,5 p | Falta la noticia o la URL, algún fichero XML no está bien formado o la tabla clasifica mal los lenguajes. | Noticia y URL añadidas, XML bien formados y tabla correcta. | Además justifica la clasificación (por qué CSS no es un lenguaje de marcas, por qué RSS y el sitemap son aplicaciones de XML). | Además las fechas son coherentes entre la página, el RSS y el sitemap, y la tabla es clara y completa. |
| **E7** · Herramientas de creación y comprobación<br>RA3.1 · CE e · 0,75 p | No valida, quedan errores sin explicar o faltan las capturas en distintos tamaños. | Validación sin errores de la página y del CSS, tres capturas adaptables y captura del Inspector. | Además documenta los errores o avisos encontrados y cómo los resolvió con las herramientas. | Además describe un flujo de trabajo ordenado (editar → ver con Live Server → validar → probar tamaños) y las capturas están bien rotuladas. |

## Correspondencia con los criterios de evaluación

| Parte | Elemento | RA | CE | Peso (puntos) |
|---|---|:--:|:--:|:--:|
| A · Test | Pregunta 1 | RA3.1 | a | 0,2 |
| A · Test | Pregunta 2 | RA3.1 | b | 0,2 |
| A · Test | Pregunta 3 | RA3.1 | b | 0,2 |
| A · Test | Pregunta 4 | RA3.1 | c | 0,2 |
| A · Test | Pregunta 5 | RA3.1 | c | 0,2 |
| A · Test | Pregunta 6 | RA3.1 | d | 0,2 |
| A · Test | Pregunta 7 | RA3.1 | d | 0,2 |
| A · Test | Pregunta 8 | RA3.1 | e | 0,2 |
| A · Test | Pregunta 9 | RA3.1 | f | 0,2 |
| A · Test | Pregunta 10 | RA3.1 | g | 0,2 |
| A · Test | Pregunta 11 | RA5 | a | 0,2 |
| A · Test | Pregunta 12 | RA5 | a | 0,2 |
| A · Test | Pregunta 13 | RA5 | b | 0,2 |
| A · Test | Pregunta 14 | RA5 | b | 0,2 |
| A · Test | Pregunta 15 | RA5 | c | 0,2 |
| A · Test | Pregunta 16 | RA5 | c | 0,2 |
| A · Test | Pregunta 17 | RA5 | d | 0,2 |
| A · Test | Pregunta 18 | RA5 | e | 0,2 |
| A · Test | Pregunta 19 | RA5 | f | 0,2 |
| A · Test | Pregunta 20 | RA5 | g | 0,2 |
| B · Práctica | E1 · Estructura de la página nueva | RA3.1 | b | 0,75 |
| B · Práctica | E2 · Etiquetas y atributos | RA3.1 | c | 1 |
| B · Práctica | E3 · Del HTML antiguo a HTML5 | RA3.1 | d | 1 |
| B · Práctica | E4 · Hoja de estilo | RA3.1 | g | 1,5 |
| B · Práctica | E5 · Ventajas de las hojas de estilo | RA3.1 | f | 0,5 |
| B · Práctica | E6 · Lenguajes de marcas del sitio | RA3.1 | a | 0,5 |
| B · Práctica | E7 · Herramientas de creación y comprobación | RA3.1 | e | 0,75 |
| | **Total** | | | **10** |

---

**Volver a:** [Índice de prácticas del RA3.1](./) · [Prácticas del RA5](/ra5/ejercicios/)
