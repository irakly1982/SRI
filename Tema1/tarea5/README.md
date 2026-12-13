# Actividad #5: Reescritura de URL con mod_rewrite
## Preparación

Activamos el módulo:

```bash
sudo a2enmod rewrite
sudo systemctl restart apache2
```

Sin usar `.htaccess`, las directivas van dentro de un bloque `<Directory>` (en `000-default.conf` o en `apache2.conf`). Todos los ejemplos siguientes se escriben así:

```apache
<Directory /var/www/html>
    Options FollowSymLinks
    RewriteEngine On
    RewriteBase /

    # (reglas de cada ejemplo)
</Directory>
```

Tras cada cambio:

```bash
sudo apache2ctl configtest
sudo systemctl reload apache2
```

> **En contexto de directorio** (`<Directory>` o `.htaccess`), el patrón de `RewriteRule` se compara con la ruta **sin la barra inicial** y relativa al directorio. Por eso se escribe `^operacion\.html$` y no `^/operacion\.html$`.

Fichero de prueba `/var/www/html/operacion.php` (el del enunciado):

```php
<?php
if (isset($_GET['op']) && isset($_GET['op1']) && isset($_GET['op2'])) {
   $op = $_GET["op"];
   $op1 = $_GET["op1"];
   $op2 = $_GET["op2"];
   $r = 0;

   if ($op == "suma")
   $r = $op1 + $op2;
   else if ($op == "resta")
   $r = $op1 - $op2;
   else if ($op == "multiplica")
   $r = $op1 * $op2;
   else if ($op == "divide")
   $r = $op1 / $op2;

   echo "op = " . $op . "<br>";
   echo "op1 = " . $op1 . " ";
   echo "op2 = " . $op2 . " ";
   echo "Resultado  = " . $r;
}
?>
```

Se necesita PHP instalado (`sudo apt install php libapache2-mod-php`).

## Ejemplo 1: Reescribir una URL (.html → .php)

Acceder a `operacion.php` mediante `operacion.html`:

```apache
RewriteRule ^operacion\.html$ operacion.php
```

Prueba: `curl "http://localhost/operacion.html?op=suma&op1=6&op2=8"` (el navegador mantiene la URL con `.html`; la reescritura es interna).

## Ejemplo 2: Cambiar la extensión de los ficheros (.do → .html)

```apache
RewriteRule ^(.+)\.do$ $1.html [NC]
```

La URL `pagina.do` sirve `pagina.html`. El flag `NC` ignora mayúsculas. Como la misma página queda accesible por dos URL (contenido duplicado para los buscadores), se puede **redirigir** en lugar de reescribir internamente:

```apache
RewriteRule ^(.+)\.do$ $1.html [R,NC]
```

Con `R` el navegador recibe un 302 y la barra de direcciones cambia a `.html`. Prueba con `curl -I http://localhost/pagina.do`.

## Ejemplo 3: URL amigables

Convertir `operacion.php?op=suma&op1=6&op2=8` en `/suma/6/8`:

```apache
RewriteRule ^([a-z]+)/([0-9]+)/([0-9]+)$ operacion.php?op=$1&op1=$2&op2=$3
```

Pruebas:

```bash
curl http://localhost/suma/6/8
curl http://localhost/divide/10/2
```

Cada grupo entre paréntesis se pasa a `$1`, `$2` y `$3`, que se convierten en `op`, `op1` y `op2`. Nota: el artículo usa `/suma/8/6` como ejemplo, pero con esta regla el orden de los números es el de la URL (`op1=8`, `op2=6`).

## Ejemplo 4: Acortar una URL

Con el script en `busqueda/buscar.php?id=...`:

```bash
sudo mkdir /var/www/html/busqueda
echo '<?php echo "Buscando: " . htmlspecialchars($_GET["id"]);' | sudo tee /var/www/html/busqueda/buscar.php
```

```apache
RewriteRule ^buscar busqueda/buscar.php
```

`http://localhost/buscar?id=hola` equivale a `busqueda/buscar.php?id=hola`; la cadena de consulta se conserva.

**Ejercicio:** hacer que funcione `http://localhost/buscar/hola.html`:

```apache
RewriteRule ^buscar/(.+)\.html$ busqueda/buscar.php?id=$1
```

Prueba: `curl http://localhost/buscar/hola.html` devuelve `Buscando: hola`.

## Ejemplo 5: Condiciones con RewriteCond

`RewriteCond` establece una condición que debe cumplirse para que se aplique el `RewriteRule` siguiente. Si hay varias, deben cumplirse todas.

### Página según el navegador (`HTTP_USER_AGENT`)

```apache
RewriteCond %{HTTP_USER_AGENT} ^Mozilla
RewriteRule ^$ index.max.html [L]
RewriteCond %{HTTP_USER_AGENT} ^Lynx
RewriteRule ^$ index.min.html [L]
RewriteRule ^$ index.html [L]
```

El artículo escribe `^/$`, que funciona en el contexto de servidor; dentro de `<Directory>` el patrón de la raíz es `^$`. Prueba:

```bash
curl -A "Mozilla/5.0" http://localhost/
curl -A "Lynx/2.8" http://localhost/
```

(Hay que crear antes los tres ficheros HTML, cada uno con un texto distinto.)

### Mantener una URL antigua con parámetro (`QUERY_STRING`)

`index.php?lang=es` pasa a `/es/index.php`:

```apache
RewriteCond %{QUERY_STRING} lang=([a-z]+)
RewriteRule ^(index\.php)$ /%1/$1? [L]
```

`%1` es el grupo de la condición y `$1` el de la regla. El `?` final elimina la cadena de consulta original.

### Bloquear una IP (`REMOTE_ADDR`)

```apache
RewriteCond %{REMOTE_ADDR} ^145\.164\.1\.8$
RewriteRule ^ - [F]
```

`REMOTE_ADDR` es la IP del cliente. El artículo redirige con `RewriteRule ^(.*)$ / [R,NC,L]`, que provoca un bucle de redirecciones (la propia raíz coincide con la regla); con `[F]` se devuelve directamente un `403 Forbidden`. Para probarlo con tu propia IP: `RewriteCond %{REMOTE_ADDR} ^127\.0\.0\.1$` y `curl -I http://localhost/`.

### Evitar el hot-linking (`HTTP_REFERER`)

Las imágenes solo se muestran si la petición viene de nuestra web (o sin referer); si las incrusta otro sitio, se sirve `hotlink.gif`:

```apache
RewriteCond %{HTTP_REFERER} !^$
RewriteCond %{HTTP_REFERER} !^http://(www\.)?localhost/ [NC]
RewriteCond %{REQUEST_URI} !hotlink\.(gif|png) [NC]
RewriteRule .*\.(gif|jpg|png)$ /hotlink.gif [NC,L]
```

La tercera condición evita un bucle (no se reescribe la propia imagen `hotlink`). Se sustituye `localhost` por el dominio real del sitio. Prueba:

```bash
curl -I http://localhost/imagen.png                                    # sin referer: se sirve
curl -I -e http://otrositio.com/ http://localhost/imagen.png           # referer ajeno: se sirve hotlink.gif
```

## Ejemplo 6: URL amigables con WordPress

1. Instalar WordPress con `mod_rewrite` desactivado y comprobar que las URL tienen la forma `?p=123`.
2. Activar el módulo: `sudo a2enmod rewrite`.
3. Permitir el `.htaccess` de WordPress en el directorio del sitio:

   ```apache
   <Directory /var/www/html/wordpress>
       AllowOverride All
   </Directory>
   ```

4. En el panel de WordPress: _Ajustes → Enlaces permanentes_ y elegir, por ejemplo, "Nombre de la entrada". WordPress crea el `.htaccess` con sus reglas de reescritura.

