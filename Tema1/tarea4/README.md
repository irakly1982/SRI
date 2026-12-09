# Actividad #4: Directivas de contexto, módulos y .htaccess

## `<IfModule>`

**Para qué sirve:** sección que agrupa directivas que solo se procesan si un módulo está cargado (o no, si se usa `!`). Evita errores cuando un módulo no está presente.
**Documentación:** https://httpd.apache.org/docs/2.4/mod/core.html#ifmodule

**Ejemplo** (`/etc/apache2/ports.conf`):

```apache
<IfModule ssl_module>
    Listen 443
</IfModule>
```

## `LoadModule`

**Para qué sirve:** carga un módulo de Apache, indicando su nombre y la ruta de la librería. En Ubuntu se gestiona con `a2enmod` / `a2dismod`, que crean o quitan enlaces en `mods-enabled/`.
**Documentación:** https://httpd.apache.org/docs/2.4/mod/mod_so.html#loadmodule

**Ejemplo** (`/etc/apache2/mods-enabled/alias.load`):

```apache
LoadModule alias_module /usr/lib/apache2/modules/mod_alias.so
```

## `Include`

**Para qué sirve:** incluye otros ficheros de configuración dentro del actual. Admite comodines (`Include conf-enabled/*.conf`) y `IncludeOptional` para ignorar los que no existan.
**Documentación:** https://httpd.apache.org/docs/2.4/mod/core.html#include

**Ejemplo** (`/etc/apache2/apache2.conf`):

```apache
Include ports.conf
IncludeOptional mods-enabled/*.load
IncludeOptional sites-enabled/*.conf
```

## `<Directory>`

**Para qué sirve:** agrupa directivas que afectan a un directorio del sistema de ficheros y a sus subdirectorios.
**Documentación:** https://httpd.apache.org/docs/2.4/mod/core.html#directory

**Ejemplo** (`/etc/apache2/apache2.conf`):

```apache
<Directory />
    Options FollowSymLinks
    AllowOverride None
    Require all denied
</Directory>

<Directory /var/www/>
    Options Indexes FollowSymLinks
    AllowOverride None
    Require all granted
</Directory>
```

## `<Files>`

**Para qué sirve:** agrupa directivas que afectan a ficheros por su nombre, sin importar en qué directorio estén. `<FilesMatch>` es la variante con expresiones regulares.
**Documentación:** https://httpd.apache.org/docs/2.4/mod/core.html#files

**Ejemplo con `<Files>`** (impedir el acceso a un fichero concreto):

```apache
<Files "secreto.txt">
    Require all denied
</Files>
```

**Ejemplo con `<FilesMatch>`** (`/etc/apache2/apache2.conf`, protege los `.htaccess` y `.htpasswd`):

```apache
<FilesMatch "^\.ht">
    Require all denied
</FilesMatch>
```

## `<Location>`

**Para qué sirve:** agrupa directivas que afectan a una URL (la ruta de la petición), no a una ruta del sistema de ficheros.
**Documentación:** https://httpd.apache.org/docs/2.4/mod/core.html#location

**Ejemplo** (`/etc/apache2/mods-enabled/status.conf`):

```apache
<Location /server-status>
    SetHandler server-status
    Require local
    #Require ip 192.0.2.0/24
</Location>
```

## `<VirtualHost>`

**Para qué sirve:** agrupa directivas que se aplican a un servidor virtual, lo que permite servir varios sitios web con un único Apache (por IP, puerto o nombre).
**Documentación:** https://httpd.apache.org/docs/2.4/mod/core.html#virtualhost

**Ejemplo** (`/etc/apache2/sites-available/000-default.conf`, enlazado desde `sites-enabled/`):

```apache
<VirtualHost *:80>
    ServerAdmin webmaster@localhost
    DocumentRoot /var/www/html
    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

## ¿Qué son los ficheros `.htaccess`?

Son ficheros de configuración distribuida: permiten cambiar la configuración de Apache **por directorio** sin tocar los ficheros principales ni reiniciar el servidor. Sus directivas afectan al directorio donde están y a sus subdirectorios.

- Solo funcionan si el `<Directory>` correspondiente tiene `AllowOverride` distinto de `None` (en Ubuntu por defecto es `None`, así que están desactivados).
- Se usan, por ejemplo, para redirecciones, protección con contraseña o reglas de reescritura en hostings compartidos donde no se tiene acceso a la configuración principal.
- Penalizan el rendimiento, porque Apache los busca en cada petición en todos los directorios de la ruta. Si se tiene acceso a la configuración principal, es mejor usar `<Directory>`.

**Documentación:** https://httpd.apache.org/docs/2.4/howto/htaccess.html

**Ejemplo** (`/var/www/html/privado/.htaccess`):

```apache
Options -Indexes
Redirect /viejo.html /nuevo.html
```

Para que funcione hay que permitirlo en el `<Directory>`:

```apache
<Directory /var/www/html>
    AllowOverride All
</Directory>
```
