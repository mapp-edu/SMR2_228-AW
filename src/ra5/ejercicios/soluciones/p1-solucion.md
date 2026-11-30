---
layout: doc
sidebar: true
outline: [2, 3]
aside: true
title: Solución P1 · Cómo viaja una página web
pageClass: ejercicios-page
---

# 🔑 Solución P1 · Cómo viaja una página web

<ExportPDF />

::: info-box Solución modelo
Esta es **una** resolución posible de la [P1](../p1-como-viaja-web). Las direcciones IP, los tiempos y los servidores que aparecen son **ejemplos**: en tu red y en el momento en que hagas la práctica obtendrás otros valores. Lo que se evalúa es que **sepas obtener cada dato, interpretarlo y explicarlo**.
:::

## Tarea 1 · Tu conexión

### Configuración de red

::: code-group

```text [Windows · ipconfig /all (fragmento)]
Adaptador de LAN inalámbrica Wi-Fi:
   Descripción . . . . . . . . . . . : Intel(R) Wi-Fi 6 AX201
   Dirección física. . . . . . . . . : 3C-F0-11-A2-5B-7E
   DHCP habilitado . . . . . . . . . : sí
   Dirección IPv4. . . . . . . . . . : 192.168.1.37(Preferido)
   Máscara de subred . . . . . . . . : 255.255.255.0
   Puerta de enlace predeterminada . : 192.168.1.1
   Servidores DNS. . . . . . . . . . : 192.168.1.1
```

```text [Linux · ip a + ip route (fragmento)]
2: wlp0s20f3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500
    link/ether 3c:f0:11:a2:5b:7e brd ff:ff:ff:ff:ff:ff
    inet 192.168.1.37/24 brd 192.168.1.255 scope global dynamic wlp0s20f3

default via 192.168.1.1 dev wlp0s20f3 proto dhcp metric 600
192.168.1.0/24 dev wlp0s20f3 proto kernel scope link src 192.168.1.37
```

:::

| Dato | Valor (ejemplo) | Qué es |
|---|---|---|
| IP privada | `192.168.1.37` | Dirección del equipo **dentro** de la red local; no sale a Internet |
| Máscara | `255.255.255.0` (`/24`) | Indica qué parte de la IP es la red (`192.168.1.`) y cuál el equipo (`.37`) |
| Puerta de enlace | `192.168.1.1` | El router: a él se envía todo lo que no es de la red local |
| DNS | `192.168.1.1` | El router reenvía las consultas al DNS del proveedor. En Linux se ve con `resolvectl status` |
| MAC | `3C-F0-11-A2-5B-7E` | Dirección física de la tarjeta, única del fabricante; solo se usa dentro de la red local |

### IP pública y NAT

En `ifconfig.me` (o `curl ifconfig.me`) aparece, por ejemplo, `81.43.x.x`: **distinta** de `192.168.1.37`.

Las direcciones `192.168.x.x`, `10.x.x.x` y `172.16-31.x.x` son **privadas**: no se pueden usar en Internet. El router hace **NAT** (*Network Address Translation*): cambia la IP privada de cada paquete que sale por su única **IP pública** y apunta la conversación en una tabla para devolver la respuesta al equipo correcto. Así todos los dispositivos de casa salen a Internet con la misma IP pública, lo que además ahorra direcciones IPv4, que están agotadas.

::: tip-box CGNAT
Si la IP que muestra el router en su panel es distinta de la de `ifconfig.me` (por ejemplo, `100.64.x.x`), el proveedor hace un segundo NAT (**CGNAT**): la IP pública se comparte con otros clientes. Mencionarlo es un buen detalle para el nivel 4.
:::

### Esquema de la conexión

```mermaid
flowchart LR
    PC["💻 Portátil<br/>192.168.1.37<br/>MAC 3C:F0:11:…"] -- Wi-Fi --> R["📶 Router<br/>LAN 192.168.1.1<br/>NAT · DHCP · DNS"]
    M["📱 Móvil<br/>192.168.1.40"] -- Wi-Fi --> R
    R -- "Fibra FTTH<br/>IP pública 81.43.x.x" --> ISP["🏢 Proveedor (ISP)<br/>DNS del proveedor"]
    ISP --> I(("🌐 Internet"))
    I --> S["🖥️ Servidor web<br/>gva.es"]
```

## Tarea 2 · Nombres y rutas

### Resolución de nombres

```text
C:\> nslookup www.gva.es
Servidor:  UnKnown
Address:  192.168.1.1

Respuesta no autoritativa:
Nombre:  www.gva.es
Address:  185.x.x.x
```

| Web | Resultado (ejemplo) | Observaciones |
|---|---|---|
| `www.gva.es` (Generalitat) | Una IPv4 | «Respuesta no autoritativa»: la da un DNS intermedio que la tenía en caché, no el servidor DNS oficial del dominio |
| `www.google.com` (gran empresa) | Varias direcciones IPv4 **e IPv6** (`2a00:1450:…`) | Las grandes empresas tienen muchos servidores y el DNS reparte la carga y responde con el más cercano |
| Web del centro | Una IPv4, a veces con un **alias** (`Aliases:`, registro CNAME) | Si está alojada en un servicio externo, el nombre apunta a otro nombre del proveedor |

### Registros MX

```text
C:\> nslookup -type=mx gva.es
gva.es  MX preference = 10, mail exchanger = mx1.gva.es
gva.es  MX preference = 20, mail exchanger = mx2.gva.es
```

*(Los nombres de los servidores son ilustrativos; anota los que obtengas.)*

Un registro **MX** (*Mail eXchanger*) indica **qué servidores reciben el correo** de un dominio. Cuando alguien escribe a `usuario@gva.es`, su servidor de correo consulta los MX de `gva.es` y entrega el mensaje al de **menor preferencia**; si no responde, prueba con el siguiente. Es la base de lo que configurarás en la P3.

### Ruta hasta el servidor

```text
C:\> tracert www.gva.es
  1     2 ms     1 ms     2 ms  192.168.1.1          ← router de casa
  2     6 ms     5 ms     6 ms  10.x.x.x             ← red del proveedor (dirección privada)
  3     7 ms     7 ms     8 ms  *.isp.net
  4    14 ms    13 ms    14 ms  *.isp.net            ← salto a otra ciudad: sube el tiempo
  5     *        *        *     Tiempo de espera agotado
  …
 11    16 ms    15 ms    16 ms  185.x.x.x
```

- **Saltos:** cada línea es un router. En el ejemplo, unos 11 saltos.
- **Dónde aumenta el tiempo:** en el salto 1 (red local, 1-2 ms) casi no hay retardo; sube al entrar en la red del proveedor y, sobre todo, en los saltos entre ciudades o países (tramos largos de fibra). Si un salto concreto pasa de 15 ms a 150 ms y **se mantiene** en los siguientes, ahí hay un cuello de botella.
- **Asteriscos (`*`):** muchos routers no responden a los mensajes ICMP por seguridad. No significa que la conexión falle si los saltos siguientes sí responden.

## Tarea 3 · HTTP en directo

Datos de ejemplo de una portada de periódico en Firefox (DevTools → **Red**, recarga con `Ctrl + F5` para no usar la caché):

| Pregunta | Dónde se mira | Valor (ejemplo) |
|---|---|---|
| ¿Cuántas peticiones? | Barra inferior de la pestaña Red | 142 peticiones |
| ¿Cuánto pesa? | «transferidos» / «tamaño» | 3,1 MB transferidos (8,4 MB sin comprimir) |
| ¿Cuánto tarda? | `DOMContentLoaded` y `load` | 0,9 s y 3,4 s |

Una web actual hace **decenas o cientos** de peticiones: además del HTML, cada hoja de estilo, script, imagen, fuente y, muchas veces, publicidad y estadísticas de terceros.

### La petición del documento principal

```http
GET / HTTP/2
Host: www.ejemplo.es
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:132.0) Gecko/20100101 Firefox/132.0
Accept: text/html,application/xhtml+xml,…
Accept-Encoding: gzip, deflate, br, zstd

HTTP/2 200 OK
server: nginx
content-type: text/html; charset=UTF-8
content-encoding: br
cache-control: max-age=60, public
```

| Campo | Valor | Significado |
|---|---|---|
| Método | `GET` | Pide un recurso sin enviar datos |
| Código de estado | `200 OK` | La petición ha ido bien |
| Versión | `HTTP/2` | Varias peticiones en paralelo por una sola conexión (también puede salir `HTTP/1.1` o `HTTP/3`) |
| `Server` | `nginx` | Programa servidor (a veces se oculta o aparece `cloudflare`) |
| `Content-Type` | `text/html; charset=UTF-8` | Tipo de contenido y codificación |
| `Cache-Control` | `max-age=60, public` | El navegador y los intermediarios pueden reutilizar la página durante 60 s sin volver a pedirla |

### 404 y redirección

- **404:** escribir una ruta inexistente, por ejemplo `https://www.ejemplo.es/no-existe-1234`. En la pestaña Red aparece `404 Not Found`.
- **301/302:** escribir la dirección con `http://`. La primera petición responde `301 Moved Permanently` con la cabecera `location: https://www.ejemplo.es/`, y el navegador hace una **segunda** petición, ya por HTTPS, que responde `200`. Si se activa *Conservar registros* (*Persist logs*) se ven las dos.

::: info-box Por qué a veces no se ve el 301
Si el sitio usa **HSTS**, el navegador recuerda que debe ir siempre por HTTPS y cambia la dirección él mismo: aparece una redirección interna `307` en lugar del `301` del servidor. Explicarlo así es correcto.
:::

### Certificado

Candado → *Conexión segura* → *Más información* → *Ver certificado*:

| Campo | Valor (ejemplo) | Qué comprobar |
|---|---|---|
| Emitido para | `*.ejemplo.es` (nombre alternativo del sujeto) | Coincide con el dominio visitado |
| Emitido por | Let's Encrypt (R11), Sectigo, DigiCert… | Una **autoridad de certificación** en la que confía el navegador |
| Validez | 01/10/2026 – 30/12/2026 | Está dentro de las fechas (los de Let's Encrypt duran 90 días y se renuevan solos) |

## Tarea 4 · Web 1.0 frente a Web 2.0

Ejemplo con la portada de un periódico en `web.archive.org` (captura de 1999) y la actual:

| # | 1999 | Hoy | Relación con los apuntes |
|---|---|---|---|
| 1 | El lector solo **lee** | Comentarios, valoraciones, botones para compartir, cuentas de usuario | Web 1.0 de lectura → Web 2.0 de participación |
| 2 | Página **estática**, actualizada una vez al día | Portada **dinámica** generada desde una base de datos, actualizada al minuto | Páginas estáticas frente a dinámicas (apartado 4.2) |
| 3 | Maquetación con **tablas** y ancho fijo para 800 × 600 | Diseño **adaptable** a móvil, tableta y escritorio | HTML5 y CSS3 (RA3.1) |
| 4 | Texto e imágenes GIF pequeñas | Vídeo, directos, podcasts, gráficos interactivos | Hipermedia y HTML5 sin plugins |
| 5 | Sin conexión con otros servicios | Vídeos de YouTube, publicaciones de redes sociales, mapas insertados | *Mashups* y APIs de la Web 2.0 |
| 6 | Unas pocas peticiones y decenas de KB | Más de 100 peticiones y varios MB (scripts, publicidad, analítica) | Tarea 3: más servicios, más peso y más dependencia de terceros |
| 7 | Contenido igual para todos | Contenido personalizado, suscripciones, boletines y RSS | Sindicación y personalización |

## Respuesta al cliente

> La lentitud puede estar en cuatro sitios, y lo he comprobado por partes. **Tu red local** responde bien (el router contesta en 1-2 ms), así que no es el wifi de casa. **El DNS** resuelve el nombre al momento. **El camino hasta el servidor** tiene unos 11 saltos y el tiempo total es de 16 ms, normal para un servidor en España. Lo que más pesa es **la propia web**: hace 142 peticiones y descarga más de 3 MB, buena parte de publicidad y servicios de terceros, y tarda unos 3 segundos en cargar del todo. Te recomiendo probar en otro navegador o con un bloqueador de publicidad, y comprobar si otras webs cargan rápido: si es así, el problema es de esa página y no de tu conexión.

## Qué distingue cada nivel

| Nivel | Qué se espera |
|---|---|
| **2** | Las cuatro tareas con todos los datos pedidos y sus capturas, y respuesta al cliente |
| **3** | Cada dato está **interpretado**: qué es la puerta de enlace, por qué la IP pública es distinta, qué significan los asteriscos del `tracert`, qué indica `Cache-Control`… |
| **4** | La respuesta al cliente se apoya en las mediciones de las tareas anteriores (red local, DNS, ruta y peso de la página) y está escrita para alguien sin conocimientos técnicos |

::: danger-box Errores frecuentes
- Confundir la **MAC** con la IP o la IP privada con la pública.
- Decir que la conexión «falla» porque hay asteriscos en el `tracert`.
- Capturar la pestaña Red **sin recargar** la página (aparece vacía) o con la caché activa (pocas peticiones y tamaños de 0 B).
- Elegir en web.archive.org una captura posterior a 2005: ya no es Web 1.0.
:::

---

**Volver a:** [Enunciado de la P1](../p1-como-viaja-web) · [Índice de prácticas](../)
