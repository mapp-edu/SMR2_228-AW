---
layout: doc
sidebar: true
outline: [2, 3]
aside: true
title: Solución P2 · Servidor web propio
pageClass: ejercicios-page
---

# 🔑 Solución P2 · Servidor web propio

<ExportPDF />

::: info-box Solución modelo
Resolución de la [P2](../p2-servidor-web) en una máquina virtual **Ubuntu Server 24.04** con la IP `192.168.1.50` y un equipo anfitrión Windows. Las IP, fechas y números de proceso de las salidas son **ejemplos**: en tu máquina serán otros. El sitio publicado es el modelo de la P3 del RA3.1 (**TecnoTaller Turia**); tú publicarás el tuyo.
:::

## Tarea 1 · Apache en Ubuntu Server

### Instalación y comprobación

```bash
sudo apt update
sudo apt install -y apache2
systemctl status apache2 --no-pager        # «active (running)»
sudo ss -tlnp | grep apache2                # escucha en el puerto 80
ip -4 a show                                # IP del servidor: 192.168.1.50
```

```text
● apache2.service - The Apache HTTP Server
     Loaded: loaded (/usr/lib/systemd/system/apache2.service; enabled; preset: enabled)
     Active: active (running) since Mon 2026-11-30 09:12:04 CET; 8s ago
```

Desde el navegador del anfitrión, `http://192.168.1.50` muestra la página *Apache2 Default Page*. Si no carga, se comprueba que la MV está en **adaptador puente** (o NAT con reenvío de puertos) y, si `ufw` está activo, se abre el puerto: `sudo ufw allow 'Apache Full'`.

### Rutas principales

| Ruta | Función |
|---|---|
| `/var/www/html/` | Raíz de documentos del sitio por defecto: lo que hay aquí se publica |
| `/etc/apache2/apache2.conf` | Configuración global |
| `/etc/apache2/ports.conf` | Puertos en los que escucha (80 y, con `ssl`, 443) |
| `/etc/apache2/sites-available/` | Un fichero `.conf` por sitio (host virtual), activo o no |
| `/etc/apache2/sites-enabled/` | Enlaces a los sitios **activos** (los crea `a2ensite`) |
| `/etc/apache2/mods-available/` y `mods-enabled/` | Módulos disponibles y activos (`a2enmod`) |
| `/var/log/apache2/access.log` | Una línea por cada petición recibida |
| `/var/log/apache2/error.log` | Errores de Apache y de PHP |

### Host virtual `aw.local`

```bash
sudo mkdir -p /var/www/aw.local
sudo nano /etc/apache2/sites-available/aw.local.conf
```

```apache
# /etc/apache2/sites-available/aw.local.conf
# Sitio de la organización aw.local (HTTP)
<VirtualHost *:80>
    ServerName aw.local                      # nombre por el que responde
    ServerAlias www.aw.local
    DocumentRoot /var/www/aw.local           # carpeta propia del sitio

    <Directory /var/www/aw.local>
        Options -Indexes                     # no listar el contenido de las carpetas
        AllowOverride None
        Require all granted
    </Directory>

    # Registros propios, separados de los del sitio por defecto
    ErrorLog  ${APACHE_LOG_DIR}/aw-error.log
    CustomLog ${APACHE_LOG_DIR}/aw-access.log combined
</VirtualHost>
```

```bash
sudo a2ensite aw.local.conf
sudo apache2ctl configtest      # Syntax OK
sudo systemctl reload apache2
```

En el **anfitrión Windows**, el Bloc de notas **como administrador** abre `C:\Windows\System32\drivers\etc\hosts` y se añade:

```text
192.168.1.50   aw.local www.aw.local
```

`http://aw.local` ya responde con el sitio propio. **Por qué funciona:** el fichero `hosts` hace de «DNS local» y el navegador envía la cabecera `Host: aw.local`; Apache compara esa cabecera con los `ServerName` de sus hosts virtuales y sirve la carpeta correspondiente. Por eso varios sitios pueden compartir una misma IP.

### Publicación del mini sitio

```bash
# Desde el anfitrión, con la carpeta del sitio de la P3 (TecnoTaller Turia):
scp -r tecnotaller/* usuario@192.168.1.50:/tmp/sitio/
# En el servidor:
sudo cp -r /tmp/sitio/* /var/www/aw.local/
sudo chown -R www-data:www-data /var/www/aw.local
sudo find /var/www/aw.local -type d -exec chmod 755 {} \;
sudo find /var/www/aw.local -type f -exec chmod 644 {} \;
tree -L 2 /var/www/aw.local
```

```text
/var/www/aw.local
├── index.html  servicios.html  galeria.html  contacto.html  aviso-legal.html
├── sitemap.xml  noticias.xml
├── css/
├── img/
├── media/
└── docs/
```

::: tip-box Mayúsculas y minúsculas
Linux distingue `Logo.svg` de `logo.svg`. Si en Windows la web se veía bien y en el servidor falta una imagen, casi siempre es por eso. Buen ejemplo para el nivel 3.
:::

### HTTPS con certificado autofirmado

```bash
sudo mkdir -p /etc/ssl/aw
sudo openssl req -x509 -nodes -newkey rsa:2048 -days 365 \
  -keyout /etc/ssl/aw/aw.local.key -out /etc/ssl/aw/aw.local.crt \
  -subj "/CN=aw.local" -addext "subjectAltName=DNS:aw.local,DNS:www.aw.local"
sudo chmod 600 /etc/ssl/aw/aw.local.key
sudo a2enmod ssl
```

```apache
# /etc/apache2/sites-available/aw.local-ssl.conf
<VirtualHost *:443>
    ServerName aw.local
    ServerAlias www.aw.local
    DocumentRoot /var/www/aw.local
    <Directory /var/www/aw.local>
        Options -Indexes
        Require all granted
    </Directory>
    SSLEngine on
    SSLCertificateFile    /etc/ssl/aw/aw.local.crt
    SSLCertificateKeyFile /etc/ssl/aw/aw.local.key
    ErrorLog  ${APACHE_LOG_DIR}/aw-error.log
    CustomLog ${APACHE_LOG_DIR}/aw-access.log combined
</VirtualHost>
```

```bash
sudo a2ensite aw.local-ssl.conf
sudo apache2ctl configtest && sudo systemctl reload apache2
```

**El aviso del navegador** («La conexión no es privada», `NET::ERR_CERT_AUTHORITY_INVALID` o `SEC_ERROR_UNKNOWN_ISSUER`): la conexión **sí está cifrada**, pero el certificado lo ha firmado el propio servidor y no una **autoridad de certificación** en la que confíe el navegador, así que no puede garantizar que el servidor sea quien dice ser. En el laboratorio se acepta la excepción; en Internet se usaría un certificado de **Let's Encrypt** con `certbot`, que el navegador sí reconoce.

::: info-box Ampliación (nivel 4)
Redirigir siempre a HTTPS añadiendo en el host virtual del puerto 80: `Redirect permanent / https://aw.local/`. Al visitar `http://aw.local` aparece en la pestaña Red un `301`, como en la P1.
:::

## Tarea 2 · Página dinámica con base de datos

### Instalación

```bash
sudo apt install -y mariadb-server php libapache2-mod-php php-mysql
sudo mariadb-secure-installation        # contraseña de root, quitar anónimos y la BD de pruebas
php -v                                  # PHP 8.3
```

### Base de datos y usuario propio

```sql
-- sudo mariadb
CREATE DATABASE tienda CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'tiendauser'@'localhost' IDENTIFIED BY 'Clave_2026';
GRANT SELECT, INSERT, UPDATE, DELETE ON tienda.* TO 'tiendauser'@'localhost';
FLUSH PRIVILEGES;

USE tienda;
CREATE TABLE productos (
  id     INT AUTO_INCREMENT PRIMARY KEY,
  nombre VARCHAR(50)  NOT NULL,
  precio DECIMAL(6,2) NOT NULL
);
INSERT INTO productos (nombre, precio) VALUES ('Ratón', 15.90), ('Teclado', 34.50);
```

**Justificación:** el usuario `tiendauser` solo tiene permisos sobre `tienda` y solo de datos (no puede borrar tablas ni crear usuarios). Si la página se viera comprometida, el daño quedaría limitado. Es el **principio de mínimo privilegio** del RA1.

### `productos.php`

```php
<?php
// /var/www/aw.local/productos.php · lista de productos desde MariaDB
$bd = new mysqli('localhost', 'tiendauser', 'Clave_2026', 'tienda');
$bd->set_charset('utf8mb4');                      // tildes y € correctos
$res = $bd->query('SELECT nombre, precio FROM productos ORDER BY nombre');
?>
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Productos · aw.local</title>
  <link rel="stylesheet" href="css/estilos.css">
</head>
<body>
  <main>
    <h1>Productos</h1>
    <ul>
      <?php while ($fila = $res->fetch_assoc()): ?>
        <li><?= htmlspecialchars($fila['nombre']) ?> – <?= number_format($fila['precio'], 2, ',', '.') ?> €</li>
      <?php endwhile; ?>
    </ul>
  </main>
</body>
</html>
```

`https://aw.local/productos.php` muestra «Ratón – 15,90 €» y «Teclado – 34,50 €». Después:

```sql
INSERT INTO tienda.productos (nombre, precio) VALUES ('Monitor 27"', 189.00);
```

Al **recargar**, aparece el monitor **sin haber tocado el PHP**: la página se genera en cada petición con lo que hay en la base de datos. Es la diferencia entre una página **estática** (el `index.html`) y una **dinámica**.

::: warning-box Contraseñas en el código
En el modelo la contraseña está en el propio PHP para simplificar. En un sitio real se guarda en un fichero de configuración **fuera** de la carpeta publicada (por ejemplo, `/etc/aw/bd.ini`) que el PHP lee con `parse_ini_file`. Comentarlo sube al nivel 3.
:::

### phpMyAdmin

```bash
sudo apt install -y phpmyadmin
# Asistente: servidor web «apache2», configurar la BD con dbconfig-common: Sí
```

En `https://aw.local/phpmyadmin` se inicia sesión con `tiendauser`, se abre `tienda → productos → Insertar` y se añade «Auriculares – 24,90». Aparece en `productos.php` al recargar.

::: tip-box Adminer como alternativa
`sudo apt install adminer` y `sudo a2enconf adminer`: un único fichero PHP, más ligero. Cualquiera de los dos vale.
:::

## Tarea 3 · Servidor web en Windows

Con **XAMPP** (*Apache Friends*): instalar en `C:\xampp`, abrir el *XAMPP Control Panel* y pulsar **Start** en Apache. Copiar una página a `C:\xampp\htdocs\prueba\index.html`. Al arrancar, Windows pregunta si se permite Apache en el **Firewall de Windows**: hay que marcar **redes privadas**. Desde otro equipo, `http://IP-del-Windows/prueba/`.

| Aspecto | Ubuntu Server + Apache | Windows + XAMPP |
|---|---|---|
| Instalación | `apt install apache2` (paquetes del sistema, se actualizan con el resto) | Instalador `.exe` con Apache, MariaDB, PHP y phpMyAdmin juntos; se actualiza reinstalando |
| Carpeta publicada | `/var/www/html` o la del host virtual | `C:\xampp\htdocs` |
| Configuración | `/etc/apache2/` repartida en ficheros (`sites-available`, `mods-enabled`) | `C:\xampp\apache\conf\httpd.conf` y `extra\httpd-vhosts.conf` |
| Gestión del servicio | `systemctl start/stop/reload/status apache2` | Botones *Start/Stop* del panel (o instalarlo como servicio de Windows) |
| Cortafuegos | `ufw allow 'Apache Full'` | Aviso del Firewall de Windows al primer arranque; regla para `httpd.exe` |
| Registros | `/var/log/apache2/` | `C:\xampp\apache\logs\` |
| Uso recomendado | Producción | Desarrollo y pruebas (viene con configuración poco segura por defecto) |

::: info-box Con IIS
*Activar o desactivar las características de Windows → Internet Information Services*, carpeta `C:\inetpub\wwwroot`, gestión desde el *Administrador de IIS* (`inetmgr`). Vale igual si se documenta la comparación.
:::

## Tarea 4 · Análisis de los registros

```bash
sudo tail -n 5 /var/log/apache2/aw-access.log
```

```text
192.168.1.37 - - [30/Nov/2026:10:21:07 +0100] "GET /productos.php HTTP/1.1" 200 812 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) … Chrome/131.0.0.0 Safari/537.36"
```

| Campo | Valor | Significado |
|---|---|---|
| IP | `192.168.1.37` | El equipo anfitrión (mi visita) |
| Fecha | `[30/Nov/2026:10:21:07 +0100]` | Fecha y hora con la zona horaria |
| Método y ruta | `GET /productos.php` | Qué se pidió |
| Protocolo | `HTTP/1.1` | Versión |
| Estado | `200` | Correcto |
| Bytes | `812` | Tamaño de la respuesta |
| Referer | `-` | Página desde la que se llegó (ninguna: se escribió la dirección) |
| Navegador | `Mozilla/5.0 … Chrome/131` | *User-Agent* del cliente |

### 404 y 500

- **404:** `https://aw.local/no-existe.html` → en `aw-access.log` aparece `"GET /no-existe.html HTTP/1.1" 404`.
- **500:** se borra a propósito el `;` del final de la línea `$bd->set_charset('utf8mb4');` en `productos.php`. Con la configuración de producción de PHP la página sale **en blanco** y el registro de acceso muestra el `500`; la causa está en el de errores:

```text
# aw-access.log
192.168.1.37 - - [30/Nov/2026:10:25:44 +0100] "GET /productos.php HTTP/1.1" 500 185 "-" "Mozilla/5.0 …"
# aw-error.log
[Mon Nov 30 10:25:44.120391 2026] [php:error] [pid 2154] [client 192.168.1.37:52310] PHP Parse error:  syntax error, unexpected variable "$res" in /var/www/aw.local/productos.php on line 5
```

**Conclusión (nivel 3):** el registro de acceso dice **qué** pasó (código de estado) y el de errores, **por qué**. Por seguridad, PHP no muestra el error en el navegador (`display_errors = Off`): solo el administrador lo ve en el registro.

## Qué distingue cada nivel

| Nivel | Qué se espera |
|---|---|
| **2** | Apache funcionando con el host virtual `aw.local` y HTTPS, página dinámica con base de datos y phpMyAdmin, Windows documentado y análisis de registros con 404 y 500 |
| **3** | Explica **por qué**: función de cada directiva del host virtual, por qué funciona el fichero `hosts`, el aviso del certificado, el usuario de BD con permisos mínimos, la diferencia entre `access.log` y `error.log` |
| **4** | Publica su propio sitio del RA3.1, deja el servidor preparado para la P3 (HTTPS, estructura ordenada) y los ficheros de configuración están comentados y bien presentados |

::: danger-box Errores frecuentes
- Editar el fichero `hosts` sin permisos de administrador (no se guarda) o en el **servidor** en lugar del cliente.
- Olvidar `a2ensite` o `systemctl reload`: el sitio nuevo no responde.
- Usar el usuario `root` de MariaDB en el PHP.
- Página PHP que se **descarga** en lugar de ejecutarse: falta `libapache2-mod-php`.
- Caracteres extraños en los nombres: falta `set_charset('utf8mb4')` o la base de datos no se creó en `utf8mb4`.
:::

---

**Volver a:** [Enunciado de la P2](../p2-servidor-web) · [Índice de prácticas](../)
