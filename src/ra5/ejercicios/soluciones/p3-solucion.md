---
layout: doc
sidebar: true
outline: [2, 3]
aside: true
title: Solución P3 · Webmail y calendario
pageClass: ejercicios-page
---

# 🔑 Solución P3 · Webmail y calendario web

<ExportPDF />

::: info-box Solución modelo
Resolución de la [P3](../p3-webmail-calendario) sobre el servidor de la P2: Ubuntu Server 24.04, IP `192.168.1.50`, nombre `mail.aw.local` y Apache con el sitio `aw.local` ya funcionando por HTTPS. Las líneas de registro, los identificadores y las horas son **ejemplos**: los tuyos serán otros, pero deben tener la misma forma.
:::

**Personal de la organización `aw.local` en el modelo:**

| Persona | Usuario | Correo | Grupo |
|---|---|---|---|
| Ana García (coordinación) | `ana` | `ana@aw.local` | `soporte` |
| Luis Pérez (técnico) | `luis` | `luis@aw.local` | `soporte` |
| Marta Ruiz (administración) | `marta` | `marta@aw.local` | — |
| Pablo Soler (comercial) | `pablo` | `pablo@aw.local` | — |
| Cuenta compartida | `soporte` | `soporte@aw.local` | — |
| Alias | — | `info@aw.local` → Ana y Marta | — |

## Tarea 1 · Aplicaciones web de escritorio (CE a)

| Aplicación | Tipo | Licencia | Tecnologías | Prestaciones principales | ¿Autoalojable? |
|---|---|---|---|---|---|
| **Roundcube** | Webmail | Libre (GPLv3+) | PHP, JavaScript, base de datos (MariaDB, PostgreSQL o SQLite) | Correo por IMAP/SMTP, carpetas, contactos, identidades, plugins (filtros Sieve, calendario, 2FA) | Sí |
| **SnappyMail** | Webmail | Libre (AGPLv3) | PHP, sin base de datos obligatoria | Interfaz ligera y rápida, PGP integrado, varias cuentas | Sí |
| **SOGo** | *Groupware* (correo, calendario, contactos) | Libre (GPL/LGPL) | Objective-C, CalDAV/CardDAV, ActiveSync | Calendarios compartidos, sincronización con Outlook y móviles | Sí |
| **Nextcloud Hub** | Plataforma de colaboración | Libre (AGPLv3) | PHP, JavaScript, CalDAV/CardDAV, WebDAV | Archivos, calendario, tareas, contactos, correo, ofimática, videollamadas | Sí |
| **Gmail + Google Calendar** | Correo y calendario en la nube | Propietaria (SaaS) | Servicio de Google | Búsqueda potente, integración con Workspace (RA4) | No |
| **Outlook en la web (Microsoft 365)** | Correo, calendario y contactos en la nube | Propietaria (SaaS) | Servicio de Microsoft, Exchange Online | Integración con Teams y Office, reserva de salas | No |
| **Puter** | Escritorio web (WebOS) | Libre (AGPLv3) | JavaScript, Node.js | Escritorio con ventanas, gestor de archivos, aplicaciones en el navegador | Sí |

### eyeOS

**eyeOS** fue un escritorio web de código abierto creado en 2005 en Cataluña. Ofrecía en el navegador un escritorio con ventanas, gestor de archivos, procesador de textos, calendario y aplicaciones colaborativas, todo programado en PHP y JavaScript. Ganó varios premios hacia 2007 y llegó a la versión 2. En 2014 la empresa fue adquirida por **Telefónica** y el proyecto libre dejó de desarrollarse: el código antiguo ya no recibe actualizaciones de seguridad y no se debe instalar.

**Alternativa hoy: Nextcloud Hub.** Cubre lo que hacía eyeOS (archivos, calendario, contactos, ofimática) y además es libre, tiene una comunidad y una empresa que lo mantienen, recibe actualizaciones de seguridad frecuentes y usa estándares (CalDAV, CardDAV, WebDAV) que funcionan con los clientes del móvil y del escritorio. Es lo que se usa en las tareas 6 y 7.

::: tip-box La lección de eyeOS (nivel 3-4)
Elegir una aplicación web no es solo comparar funciones: importa **quién la mantiene**, si usa **formatos y protocolos estándar** y si podremos **llevarnos los datos** si desaparece. Es el riesgo de dependencia del proveedor del RA4.
:::

## Tarea 2 · Servidor de correo e instalación del webmail (CE b)

### Postfix y Dovecot

```bash
sudo hostnamectl set-hostname mail.aw.local
sudo apt update
sudo apt install -y postfix mailutils dovecot-imapd
# Asistente de Postfix: «Sitio de Internet» · nombre del sistema de correo: aw.local
sudo postconf -e 'home_mailbox = Maildir/'
sudo postconf -e 'mydestination = $myhostname, aw.local, localhost.localdomain, localhost'
sudo postconf -n | grep -E 'myhostname|mydestination|home_mailbox|inet_interfaces'
```

```ini
# /etc/dovecot/conf.d/10-mail.conf
mail_location = maildir:~/Maildir
```

```bash
sudo systemctl restart postfix dovecot
sudo ss -tlnp | grep -E ':(25|143|993) '
```

```text
LISTEN 0  100   0.0.0.0:25    0.0.0.0:*  users:(("master",pid=1532,fd=13))
LISTEN 0  100   0.0.0.0:143   0.0.0.0:*  users:(("dovecot",pid=1610,fd=36))
LISTEN 0  100   0.0.0.0:993   0.0.0.0:*  users:(("dovecot",pid=1610,fd=38))
```

### Roundcube

```bash
sudo apt install -y roundcube roundcube-mysql roundcube-plugins
# dbconfig-common: «¿Configurar la base de datos con dbconfig-common?» → Sí, y una contraseña
```

En `/etc/roundcube/apache.conf` se quita el `#` del alias:

```apache
Alias /roundcube /var/lib/roundcube/public_html
```

```bash
sudo systemctl reload apache2
```

Como el alias es global, Roundcube está disponible en los dos hosts virtuales de la P2; se usa por HTTPS: **`https://aw.local/roundcube`**.

### Por qué Roundcube

| Alternativa | Por qué no en este caso |
|---|---|
| **SnappyMail** | Muy ligero, pero no está en los repositorios de Ubuntu: habría que instalarlo y actualizarlo a mano |
| **SOGo** | Más completo (correo + calendario), pero más complejo de instalar y de configurar con nuestros usuarios del sistema |
| **Nextcloud Mail** | Bueno si ya se usa Nextcloud, pero depende de toda la plataforma; para un webmail independiente es demasiado |
| **Roundcube** ✅ | Está en los repositorios (se actualiza con `apt`), lo instala `dbconfig-common` con su base de datos, usa PHP y Apache como el resto del servidor y tiene muchos plugins |

## Tarea 3 · Integración con el servidor de correo (CE c)

### `config.inc.php`

```php
<?php
// /etc/roundcube/config.inc.php (fragmento comentado)

// Lectura del buzón: IMAP de Dovecot en la misma máquina
$config['imap_host'] = 'localhost:143';

// Envío: SMTP de Postfix. Desde localhost Postfix acepta sin autenticación
$config['smtp_host'] = 'localhost:25';
$config['smtp_user'] = '';
$config['smtp_pass'] = '';

// Dominio que se añade a los usuarios: ana → ana@aw.local
$config['mail_domain'] = 'aw.local';
// Ojo: NO se pone username_domain. Dovecot autentica a los usuarios del sistema
// (ana), y con ese ajuste Roundcube enviaría «ana@aw.local» y fallaría el acceso.

// Nombre que aparece en la pantalla de acceso y en la pestaña
$config['product_name'] = 'Webmail aw.local';

// Plugins: archivar, descargar adjuntos en ZIP, filtros y respuesta automática
$config['plugins'] = ['archive', 'zipdownload', 'managesieve', 'markasjunk'];

// Idioma por defecto
$config['language'] = 'es_ES';
```

### Filtros y respuesta automática (necesario para la tarea 7)

Los filtros de Roundcube (plugin `managesieve`) guardan reglas **Sieve** en el servidor. Para que se apliquen, el correo debe entregarlo **Dovecot** (que entiende Sieve) y no Postfix directamente:

```bash
sudo apt install -y dovecot-sieve dovecot-managesieved
# Postfix entrega cada mensaje a través de dovecot-lda
sudo postconf -e 'mailbox_command = /usr/lib/dovecot/dovecot-lda -f "$SENDER" -a "$RECIPIENT"'
```

```ini
# /etc/dovecot/conf.d/15-lda.conf
protocol lda {
  mail_plugins = $mail_plugins sieve
}
```

```php
// /etc/roundcube/plugins/managesieve/config.inc.php
$config['managesieve_host'] = 'localhost';   // ManageSieve escucha en el puerto 4190
$config['managesieve_vacation'] = 1;         // pestaña «Respuestas fuera de la oficina»
```

```bash
sudo systemctl restart postfix dovecot
```

### Esquema de componentes

```mermaid
flowchart LR
    NAV["🌐 Navegador<br/>192.168.1.37"] -- "HTTPS :443" --> AP["Apache + PHP<br/>aw.local"]
    TB["📧 Thunderbird / móvil"] -- "IMAP :143 STARTTLS o :993" --> DOV
    subgraph SRV ["Servidor mail.aw.local · 192.168.1.50"]
      AP --> RC["Roundcube<br/>/var/lib/roundcube"]
      RC -- "SQL :3306 (local)" --> DB[("MariaDB<br/>BD roundcube")]
      RC -- "IMAP :143 (localhost)" --> DOV["Dovecot<br/>IMAP · ManageSieve :4190"]
      RC -- "SMTP :25 (localhost)" --> PF["Postfix<br/>MTA"]
      PF -- "dovecot-lda + Sieve" --> MB[("Buzones<br/>/home/*/Maildir")]
      DOV --> MB
    end
    PF -- "SMTP :25 · registros MX" --> INT(("🌐 Otros servidores<br/>de correo"))
```

| Conexión | Protocolo y puerto | Cifrado en el laboratorio |
|---|---|---|
| Navegador → Apache | HTTPS, 443 | Sí (certificado autofirmado de la P2) |
| Roundcube → Dovecot | IMAP, 143 | No hace falta: no sale de la máquina |
| Roundcube → Postfix | SMTP, 25 | No hace falta: no sale de la máquina |
| Roundcube → MariaDB | MySQL, socket local | Local |
| Thunderbird → Dovecot | IMAP, 143 con STARTTLS o 993 (IMAPS) | Sí (certificado autofirmado que genera el paquete de Dovecot) |
| Postfix → Internet | SMTP, 25 | No se usa en el laboratorio |

### Si Roundcube estuviera en otro servidor

Supongamos Roundcube en `web.aw.local` y el correo en `mail.aw.local`:

| Aspecto | Cambio |
|---|---|
| **IMAP** | `$config['imap_host'] = 'ssl://mail.aw.local:993';` La contraseña viajaría por la red: hay que **cifrar**. Dovecot rechaza contraseñas sin cifrar desde fuera de `localhost`. |
| **SMTP** | `$config['smtp_host'] = 'tls://mail.aw.local:587';` con `smtp_user = '%u'` y `smtp_pass = '%p'`: Roundcube se autentica con el usuario y la contraseña de quien ha iniciado sesión. |
| **Postfix** | Activar el servicio *submission* (587) en `master.cf` con autenticación **SASL** a través de Dovecot (`smtpd_sasl_type = dovecot`, `smtpd_sasl_path = private/auth`). Sin autenticación, Postfix no dejaría enviar a otros dominios (no es un *open relay*). |
| **Certificados** | Un certificado para `mail.aw.local` que Roundcube acepte (de una CA o añadiendo la CA propia a `web.aw.local`). |
| **Cortafuegos** | Abrir en `mail.aw.local` solo 993 y 587 hacia `web.aw.local`. |
| **Base de datos** | Puede seguir junto a Roundcube, en `web.aw.local`. |

## Tarea 4 · Gestión de cuentas (CE d)

```bash
# Altas: cada usuario del sistema es un buzón usuario@aw.local
for u in ana luis marta pablo soporte; do sudo adduser --gecos "" "$u"; done
sudo chfn -f "Ana García" ana          # nombre completo (aparece en el remitente)

# Alias info@aw.local → Ana y Marta
echo "info: ana, marta" | sudo tee -a /etc/aliases
sudo newaliases

# Cambio de contraseña, bloqueo y desbloqueo
sudo passwd pablo
sudo usermod -L pablo     # bloqueada: en /etc/shadow la contraseña empieza por «!»
sudo passwd -S pablo      # → pablo L 11/30/2026 …   (L = locked)
sudo usermod -U pablo     # desbloqueada
sudo passwd -S pablo      # → pablo P …              (P = contraseña válida)
```

::: tip-box La cuenta `soporte`
Varias personas usan la misma cuenta compartida, lo que impide saber quién envió cada mensaje. Una alternativa mejor es que `soporte@aw.local` sea un **alias** de Ana y Luis, y que respondan desde su cuenta con una **identidad** `soporte@aw.local` en Roundcube (tarea 7). Proponerlo es un buen argumento para el nivel 3.
:::

### Política de cuentas

| Aspecto | Norma | Por qué |
|---|---|---|
| Nombres | Nombre en minúsculas, sin tildes ni espacios (`ana`); si se repite, nombre + inicial del apellido (`anag`) | Direcciones fáciles de recordar y válidas en todos los sistemas |
| Contraseñas | Mínimo 12 caracteres; la inicial la da el administrador y se cambia en el primer acceso (`sudo chage -d 0 ana`); nunca por correo | Evita contraseñas débiles y que el administrador conozca la definitiva |
| Alta | La pide la dirección por escrito; se crea el buzón **y** la cuenta de calendario con el mismo nombre | Coherencia entre servicios |
| Baja temporal (vacaciones largas, baja médica) | Bloqueo con `usermod -L` + respuesta automática | No se pierde el buzón |
| Baja definitiva | Bloqueo inmediato; después de 30 días, copia del buzón y `deluser --remove-home`; el correo se redirige con un alias al responsable | Cumple el RGPD sin perder correo importante |
| Cuentas compartidas | Solo si es imprescindible; preferible alias + identidades | Trazabilidad: saber quién hizo qué |

## Tarea 5 · Verificación del acceso al correo (CE e)

| # | Prueba | Resultado esperado | Resultado obtenido | Línea de `/var/log/mail.log` (ejemplo) |
|---|---|---|---|---|
| 1 | Ana inicia sesión en Roundcube | Bandeja de entrada | ✅ | `dovecot: imap-login: Login: user=<ana>, method=PLAIN, rip=127.0.0.1, lip=127.0.0.1, mpid=2290, secured, session=<…>` |
| 2 | Ana con contraseña incorrecta | «Error de inicio de sesión» | ✅ | `dovecot: auth: pam_unix(dovecot:auth): authentication failure; … user=ana` y `imap-login: Disconnected: Connection closed (auth failed, 1 attempts in 2 secs): user=<ana>` |
| 3 | Ana envía un correo a Luis | Luis lo recibe | ✅ | `postfix/local[2311]: 3A1B2C0456: to=<luis@aw.local>, relay=local, delay=0.08, dsn=2.0.0, status=sent (delivered to command: /usr/lib/dovecot/dovecot-lda …)` |
| 4 | Luis responde con un PDF adjunto | Ana recibe la respuesta con el adjunto y lo abre | ✅ | `postfix/local[2340]: 7C9D1E0789: to=<ana@aw.local>, … status=sent` · `dovecot: lda(ana): … saved mail to INBOX` |
| 5 | Pablo escribe a `info@aw.local` | Lo reciben Ana y Marta | ✅ | Dos líneas: `to=<ana@aw.local>, orig_to=<info@aw.local> … status=sent` y `to=<marta@aw.local>, orig_to=<info@aw.local> … status=sent` |
| 6 | Pablo bloqueado (`usermod -L`) intenta entrar | No puede | ✅ | `imap-login: Disconnected … (auth failed …): user=<pablo>` |
| 7 | Luis configura Thunderbird (IMAP 143 + STARTTLS, acepta el certificado) | Ve las mismas carpetas y mensajes que en Roundcube | ✅ | `imap-login: Login: user=<luis>, method=PLAIN, rip=192.168.1.37, lip=192.168.1.50, mpid=2402, TLS, session=<…>` |
| 8 | Envío a un usuario que no existe (`juan@aw.local`) | El remitente recibe un aviso de error | ✅ | `postfix/local[…]: … to=<juan@aw.local>, … status=bounced (unknown user: "juan")` |

### Cómo se diagnostican los fallos (nivel 3)

| Síntoma | Dónde mirar | Causa habitual |
|---|---|---|
| Roundcube: «Error de conexión con el servidor IMAP» | `/var/log/roundcube/errors.log`, `nc localhost 143` | Dovecot parado o `imap_host` mal escrito |
| Roundcube: «Error de inicio de sesión» con la contraseña buena | `mail.log` (Dovecot) | Usuario bloqueado, o se ha puesto `username_domain` y Roundcube envía `ana@aw.local` cuando Dovecot espera `ana` |
| El correo se envía pero no llega | `mail.log` (Postfix) buscando el destinatario | `status=bounced` (usuario inexistente) o `status=deferred`; falta `aw.local` en `mydestination` |
| Llega a `Maildir` pero no se ve | `ls ~luis/Maildir/new` | `mail_location` de Dovecot distinto de `home_mailbox` de Postfix |
| Thunderbird no conecta desde otro equipo | `mail.log`, cortafuegos | Puerto 143/993 cerrado (`ufw allow 143,993/tcp`) o conexión sin cifrar rechazada |

## Tarea 6 · Calendario web: Nextcloud (CE f)

### Instalación con Docker (convive con el Apache de la P2)

Apache ya ocupa los puertos 80 y 443, así que Nextcloud se publica en el **8080**:

```yaml
# /opt/nextcloud/docker-compose.yml
services:
  db:
    image: mariadb:11
    restart: unless-stopped
    environment:
      MARIADB_DATABASE: nextcloud
      MARIADB_USER: nextcloud
      MARIADB_PASSWORD: Clave_NC_2026
      MARIADB_ROOT_PASSWORD: Clave_Root_2026
    volumes: [db:/var/lib/mysql]
  app:
    image: nextcloud:stable
    restart: unless-stopped
    ports: ["8080:80"]
    environment:
      MYSQL_HOST: db
      MYSQL_DATABASE: nextcloud
      MYSQL_USER: nextcloud
      MYSQL_PASSWORD: Clave_NC_2026
      NEXTCLOUD_ADMIN_USER: admin
      NEXTCLOUD_ADMIN_PASSWORD: Admin_NC_2026
      NEXTCLOUD_TRUSTED_DOMAINS: "aw.local 192.168.1.50"
    volumes: [nextcloud:/var/www/html]
    depends_on: [db]
volumes:
  db:
  nextcloud:
```

```bash
cd /opt/nextcloud && sudo docker compose up -d
# «occ» es la herramienta de administración de Nextcloud; se ejecuta dentro del contenedor
occ() { sudo docker compose -f /opt/nextcloud/docker-compose.yml exec -u www-data app php occ "$@"; }

# Aplicaciones
occ app:install calendar
occ app:install tasks
occ app:install contacts

# Grupo y usuarios (los mismos nombres que en el correo)
occ group:add soporte
for u in ana luis marta pablo; do
  sudo docker compose -f /opt/nextcloud/docker-compose.yml exec -u www-data \
       -e OC_PASS='Temporal_2026!' app php occ user:add --password-from-env "$u"
  occ user:setting "$u" settings email "$u@aw.local"     # para recibir invitaciones
done
occ group:adduser soporte ana
occ group:adduser soporte luis
```

::: info-box También con el instalador web
Los mismos pasos pueden hacerse desde la interfaz: *Aplicaciones → Oficina y texto* para instalar Calendario, Tareas y Contactos, y *Usuarios* para crear cuentas y grupos. Cualquiera de las dos formas es válida si se documenta.
:::

### Envío de invitaciones por correo

*Ajustes de administración → Ajustes básicos → Servidor de correo electrónico*, o por terminal:

```bash
occ config:system:set mail_smtpmode     --value=smtp
occ config:system:set mail_smtphost     --value=192.168.1.50
occ config:system:set mail_smtpport     --value=25 --type=integer
occ config:system:set mail_from_address --value=calendario
occ config:system:set mail_domain       --value=aw.local
```

El contenedor envía a Postfix por la red; Postfix acepta el mensaje sin autenticación porque el destinatario (`@aw.local`) es un dominio **local** suyo. El botón *Enviar correo electrónico* de esa pantalla manda una prueba al administrador.

### Sincronización CalDAV con Thunderbird

1. Thunderbird → *Calendario* → *Nuevo calendario* → *En la red*.
2. Usuario `ana` y dirección `http://aw.local:8080/remote.php/dav`.
3. Thunderbird detecta los calendarios de Ana; se suscribe a «Personal» y a «Soporte».
4. Un evento creado en Thunderbird aparece en la web de Nextcloud al recargar, y al revés.

**Por qué esta configuración (nivel 3):** Docker evita el choque de puertos con Apache y aísla Nextcloud del resto del servidor; los mismos nombres de usuario que en el correo hacen que cada persona tenga **una identidad en toda la organización**, y el correo configurado en Nextcloud conecta el calendario con los buzones de la tarea 2.

## Tarea 7 · Prestaciones de las aplicaciones (CE g)

| # | Aplicación | Prestación | Cómo se hizo | Utilidad para la organización |
|---|---|---|---|---|
| 1 | Roundcube | **Carpetas** | *Ajustes → Carpetas → Crear* «Clientes» y «Proveedores» | Ordenar el correo por tema y no saturar la bandeja |
| 2 | Roundcube | **Filtros** | *Ajustes → Filtros*: si el asunto contiene «[Incidencia]», mover a «Incidencias» | Que las incidencias no se pierdan entre el resto del correo |
| 3 | Roundcube | **Respuesta automática** | *Ajustes → Respuestas fuera de la oficina*: activa del 21/12 al 7/1 | Avisar automáticamente en vacaciones de con quién contactar |
| 4 | Roundcube | **Contactos y grupos** | *Contactos → Crear* y grupo «Proveedores» | Escribir a un grupo sin teclear cada dirección |
| 5 | Roundcube | **Identidades** | *Ajustes → Identidades*: «Soporte aw.local» `<soporte@aw.local>` con firma | Responder en nombre del departamento desde la cuenta personal |
| 6 | Calendario | **Cita periódica con recordatorio** | «Revisión de copias», cada lunes a las 9:00, aviso 15 min antes | Que las tareas rutinarias no se olviden |
| 7 | Calendario | **Invitación** | Ana invita a Luis y Marta a «Reunión de soporte»; Luis acepta desde el correo | Convocar reuniones y saber quién asistirá |
| 8 | Calendario | **Calendario compartido con el grupo** | Calendario «Soporte» compartido con el grupo `soporte`, con permiso de edición | Guardias y turnos visibles para todo el equipo |
| 9 | Calendario | **Calendario publicado** | Calendario «Horario de atención» → *Compartir enlace* (solo lectura) | Publicar el horario en la web sin dar acceso a nada más |
| 10 | Tareas | **Tareas con prioridad y subtareas** | Lista «Mantenimiento»: «Renovar certificado HTTPS», prioridad alta, vence el 15/12, 30 %; subtareas «Generar CSR» e «Instalar certificado» | Seguimiento del trabajo técnico pendiente |
| 11 | Calendario | **Reserva de citas** | *Citas → Crear*: «Tutoría informática», 15 min, martes de 10:00 a 12:00 | Que otras personas reserven un hueco sin intercambiar correos |

::: tip-box Para el nivel 4 del CE g
Presentar esta tabla como una **guía breve para el personal**: una ficha por prestación con la captura, los pasos en tres o cuatro líneas y para qué sirve, en lenguaje no técnico.
:::

## Qué distingue cada nivel

| CE | Nivel 2 (mínimo) | Qué lleva al nivel 3 | Qué lleva al nivel 4 |
|---|---|---|---|
| **a** | Tabla de 6+ aplicaciones con todos los campos e historia de eyeOS | Justifica la alternativa actual a eyeOS | Comparativa actualizada y rigurosa, con la lección sobre dependencia del proveedor |
| **b** | Postfix, Dovecot y Roundcube funcionando por HTTPS | Justifica la elección de Roundcube y cada paso | Reutiliza el servidor y el certificado de la P2 de forma coherente |
| **c** | `config.inc.php` con IMAP, SMTP, dominio y 2+ plugins; esquema con puertos | Explica los cambios para servidores separados (cifrado, SASL, 587/993) | Esquema y explicación útiles para otro administrador |
| **d** | 4 cuentas + compartida, alias, contraseña, bloqueo y política | Justifica cada norma de la política | Mismas cuentas en correo y calendario; propone alias + identidades frente a cuentas compartidas |
| **e** | 7+ pruebas con esperado/obtenido, líneas de registro y cliente IMAP | Explica cómo diagnostica los fallos | Tabla de pruebas reutilizable (incluye casos negativos como el usuario inexistente) |
| **f** | Nextcloud con Calendar, Tasks y Contacts, usuarios, invitaciones por correo y CalDAV | Justifica la instalación elegida (puertos, Docker o snap) | Integrado con el correo de forma coherente (mismos usuarios, invitaciones que llegan a Roundcube) |
| **g** | 8+ prestaciones con evidencias | Explica la utilidad de cada una | Presentadas como guía para el personal |

::: danger-box Errores frecuentes
- `mail_location` de Dovecot distinto de `home_mailbox` de Postfix: los correos llegan pero Roundcube no los ve.
- Instalar Nextcloud con `snap` sin cambiar sus puertos: choca con Apache en el 80 y el 443.
- Filtros de Roundcube que «no hacen nada»: el correo lo entrega Postfix directamente y no pasa por Sieve.
- Capturas de mail.log sin relación con la prueba (otra hora, otro usuario).
- Cuentas del calendario con nombres distintos de los del correo.
:::

---

**Volver a:** [Enunciado de la P3](../p3-webmail-calendario) · [Índice de prácticas](../)
