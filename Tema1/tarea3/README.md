# Actividad #1: Directivas de Apache (valor por defecto y ubicación)

**Autor:** _tu nombre_
**Sistema:** Ubuntu, Apache 2.4 (paquete `apache2`)

En Ubuntu la configuración está repartida en varios ficheros dentro de `/etc/apache2/`:

| Fichero | Contenido |
|---|---|
| `apache2.conf` | Configuración principal (conexión, logs globales, `LogFormat`...) |
| `ports.conf` | Puertos de escucha (`Listen`) |
| `envvars` | Variables de entorno (`APACHE_LOG_DIR`...) |
| `sites-available/000-default.conf` | Virtual Host por defecto (`sites-enabled/` contiene enlaces simbólicos a estos ficheros) |
| `conf-available/security.conf` | Seguridad (`ServerTokens`, `ServerSignature`) |

Para localizar una directiva en los ficheros se puede usar `grep`:

```bash
grep -rn "ServerTokens" /etc/apache2/
```

## Directivas de identificación

### ServerName
Nombre del servidor (y puerto) con el que se identifica a sí mismo.
- **Fichero:** `sites-available/000-default.conf` (enlazado desde `sites-enabled/`)
- **Valor por defecto:** viene comentada: `#ServerName www.example.com`. Si no se define, Apache usa el nombre de la máquina.

### ServerAdmin
Correo electrónico del administrador, que se muestra en las páginas de error.
- **Fichero:** `sites-available/000-default.conf`
- **Valor por defecto:** `webmaster@localhost`

### ServerTokens
Cantidad de información sobre el servidor que se incluye en la cabecera de respuesta `Server`.
- **Fichero:** `conf-available/security.conf` (activo mediante `conf-enabled/security.conf`)
- **Valor por defecto:** `OS` en Ubuntu (muestra `Apache/2.4.xx (Ubuntu)`). El valor compilado de Apache, si no se configura, es `Full`.

## Directivas de localización de ficheros

### DocumentRoot
Directorio desde el que se sirven los documentos.
- **Fichero:** `sites-available/000-default.conf`
- **Valor por defecto:** `/var/www/html`

### ErrorLog
Archivo de bitácora donde se almacenan los errores.
- **Fichero:** `sites-available/000-default.conf` (y también de forma global en `apache2.conf`)
- **Valor por defecto:** `${APACHE_LOG_DIR}/error.log`
- `APACHE_LOG_DIR` está definida en `/etc/apache2/envvars`: `export APACHE_LOG_DIR=/var/log/apache2$SUFFIX`, es decir, `/var/log/apache2`.

### CustomLog
Archivo de bitácora de accesos y formato que se usa.
- **Fichero:** `sites-available/000-default.conf`
- **Valor por defecto:** `${APACHE_LOG_DIR}/access.log combined`

### ServerRoot
Directorio donde está instalado el servidor y del que cuelgan las rutas relativas.
- **Fichero:** `apache2.conf` (aparece comentada: `#ServerRoot "/etc/apache2"`)
- **Valor por defecto:** `/etc/apache2`

## Directivas de control de la conexión

### Timeout
Tiempo que el servidor espera a que ocurran determinados eventos (recibir una petición, enviar una respuesta...) antes de cerrar la conexión.
- **Fichero:** `apache2.conf`
- **Valor por defecto:** `Timeout 300` (segundos). El valor por defecto de Apache sin configurar es 60.

### KeepAlive
Permite enviar múltiples peticiones sobre la misma conexión TCP (conexiones persistentes).
- **Fichero:** `apache2.conf`
- **Valor por defecto:** `KeepAlive On`

### MaxKeepAliveRequests
Número máximo de peticiones permitidas por cada conexión persistente.
- **Fichero:** `apache2.conf`
- **Valor por defecto:** `MaxKeepAliveRequests 100`

### KeepAliveTimeout
Segundos que el servidor espera una nueva petición en una conexión persistente antes de cerrarla.
- **Fichero:** `apache2.conf`
- **Valor por defecto:** `KeepAliveTimeout 5`

## Otras

### LogLevel
Nivel de detalle (verbosidad) de los mensajes del registro de errores.
- **Fichero:** `apache2.conf`
- **Valor por defecto:** `LogLevel warn`

### LogFormat
Define formatos con nombre para los ficheros de bitácora, que luego se usan en `CustomLog`.
- **Fichero:** `apache2.conf`
- **Valor por defecto:**

```apache
LogFormat "%v:%p %h %l %u %t \"%r\" %>s %O \"%{Referer}i\" \"%{User-Agent}i\"" vhost_combined
LogFormat "%h %l %u %t \"%r\" %>s %O \"%{Referer}i\" \"%{User-Agent}i\"" combined
LogFormat "%h %l %u %t \"%r\" %>s %O" common
LogFormat "%{Referer}i -> %U" referer
LogFormat "%{User-agent}i" agent
```

El virtual host por defecto usa el formato `combined` (`000-default.conf`):

```apache
CustomLog ${APACHE_LOG_DIR}/access.log combined
```

## Resumen

| Directiva | Valor por defecto | Fichero |
|---|---|---|
| ServerName | _(comentada)_ `www.example.com` | `sites-available/000-default.conf` |
| ServerAdmin | `webmaster@localhost` | `sites-available/000-default.conf` |
| ServerTokens | `OS` | `conf-available/security.conf` |
| DocumentRoot | `/var/www/html` | `sites-available/000-default.conf` |
| ErrorLog | `${APACHE_LOG_DIR}/error.log` | `000-default.conf` y `apache2.conf` |
| CustomLog | `${APACHE_LOG_DIR}/access.log combined` | `sites-available/000-default.conf` |
| ServerRoot | `/etc/apache2` | `apache2.conf` |
| Timeout | `300` | `apache2.conf` |
| KeepAlive | `On` | `apache2.conf` |
| MaxKeepAliveRequests | `100` | `apache2.conf` |
| KeepAliveTimeout | `5` | `apache2.conf` |
| LogLevel | `warn` | `apache2.conf` |
| LogFormat | `vhost_combined`, `combined`, `common`, `referer`, `agent` | `apache2.conf` |
