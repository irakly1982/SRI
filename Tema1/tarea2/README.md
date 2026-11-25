# Actividad #2: Configuración de Apache y scripts de administración
 
## Índice
 
**Actividad 2.1: Configuración de Apache**
 
1. [Puerto 81 además del 80](#1-puerto-81-además-del-80)
2. [Dominio marisma.intranet en hosts](#2-dominio-marismaintranet-en-hosts)
3. [ServerTokens](#3-servertokens)
4. [ServerSignature](#4-serversignature)
5. [Directorios prueba y prueba2](#5-directorios-prueba-y-prueba2)
6. [Redirección de la carpeta prueba a prueba2](#6-redirección-de-la-carpeta-prueba-a-prueba2)
7. [Redirección de una sola página](#7-redirección-de-una-sola-página)
8. [Directiva UserDir](#8-directiva-userdir)
9. [Alias hacia una carpeta del usuario](#9-alias-hacia-una-carpeta-del-usuario)
10. [Directiva Options e indexado de directorios](#10-directiva-options-e-indexado-de-directorios)
**Actividad 2.2: Scripts**
 
- [Script 1: añadir puerto de escucha](#script-1-añadir-puerto-de-escucha)
- [Script 2: añadir dominio al fichero hosts](#script-2-añadir-dominio-al-fichero-hosts)
- [Script 3: crear una página web](#script-3-crear-una-página-web)
---
 
# Actividad 2.1: Configuración de Apache
 
## Puesta en marcha
 
```bash
sudo systemctl start apache2
sudo systemctl enable apache2
sudo systemctl status apache2
```
 
Para localizar dónde aparece cada directiva usamos `grep` sobre la configuración:
 
```bash
grep -rn "Listen" /etc/apache2/
```

## 1. Puerto 81 además del 80
 
Las directivas `Listen` están en `/etc/apache2/ports.conf`. Añadimos el puerto 81 manteniendo el 80:
 
```bash
sudo nano /etc/apache2/ports.conf
```
 
```apache
Listen 80
Listen 81
```
 
Comprobamos y recargamos (si hay firewall activo, abrimos también el puerto):
 
```bash
sudo apache2ctl configtest
sudo systemctl restart apache2
sudo ufw allow 81/tcp
```
 
Verificamos que Apache escucha en ambos puertos y que responde:
 
```bash
sudo ss -tlnp | grep apache2
curl -I http://localhost:80
curl -I http://localhost:81
```
 
> 📸 _Captura: `ss` con los puertos 80 y 81, y respuesta de curl._
> `![Puerto 81](img/01-puerto81.png)`
 
## 2. Dominio marisma.intranet en hosts
 
Añadimos el dominio apuntando a la máquina local en `/etc/hosts`:
 
```bash
echo "127.0.0.1    marisma.intranet" | sudo tee -a /etc/hosts
```
 
```bash
grep marisma /etc/hosts
curl -I http://marisma.intranet
```
 
> 📸 _Captura: línea en hosts y respuesta de curl._
> `![Hosts](img/02-hosts.png)`
 
## 3. ServerTokens
 
`ServerTokens` controla cuánta información sobre el servidor se envía en la cabecera `Server`. Localizamos la directiva:
 
```bash
grep -rn "ServerTokens" /etc/apache2/
```
 
Aparece en `/etc/apache2/conf-available/security.conf`. Vemos la cabecera antes del cambio:
 
```bash
curl -I http://localhost | grep -i "^Server"
```
 
Editamos el fichero para mostrar solo el nombre del producto:
 
```bash
sudo nano /etc/apache2/conf-available/security.conf
```
 
```apache
ServerTokens Prod
```
 
```bash
sudo systemctl reload apache2
curl -I http://localhost | grep -i "^Server"
```
 
Antes se muestra algo como `Server: Apache/2.4.xx (Ubuntu)`; después, únicamente `Server: Apache`.
 
> 📸 _Captura: cabecera `Server` antes y después._
> `![ServerTokens](img/03-servertokens.png)`
 
## 4. ServerSignature
 
`ServerSignature` añade un pie de página con información del servidor en las páginas generadas por Apache (errores, listados de directorio). Se encuentra en el mismo fichero:
 
```bash
grep -rn "ServerSignature" /etc/apache2/
```
 
Para comprobar si se ve el pie, provocamos un error 404:
 
```bash
curl http://localhost/no-existe
```
 
Con el valor por defecto de Ubuntu (`Off`) **no aparece** pie de página. Lo cambiamos a `On`:
 
```bash
sudo nano /etc/apache2/conf-available/security.conf
```
 
```apache
ServerSignature On
```
 
```bash
sudo systemctl reload apache2
curl http://localhost/no-existe
```
 
Ahora el final de la página de error incluye una línea como `Apache Server at localhost Port 80` (con `ServerTokens Prod` solo aparece `Apache`). El valor `EMail` añade además un enlace `mailto:` con el `ServerAdmin`. Para dejarlo como estaba:
 
```apache
ServerSignature Off
```
 
```bash
sudo systemctl reload apache2
```
 
> 📸 _Captura: error 404 con y sin pie de página._
> `![ServerSignature](img/04-serversignature.png)`
 
## 5. Directorios prueba y prueba2
 
Creamos los dos directorios dentro del DocumentRoot con un par de páginas en cada uno:
 
```bash
sudo mkdir /var/www/html/prueba /var/www/html/prueba2
 
echo '<h1>Prueba - Pagina 1</h1>' | sudo tee /var/www/html/prueba/pagina1.html
echo '<h1>Prueba - Pagina 2</h1>' | sudo tee /var/www/html/prueba/pagina2.html
echo '<h1>Prueba2 - Pagina 1</h1>' | sudo tee /var/www/html/prueba2/pagina1.html
echo '<h1>Prueba2 - Pagina 2</h1>' | sudo tee /var/www/html/prueba2/pagina2.html
```
 
```bash
curl http://localhost/prueba/pagina1.html
curl http://localhost/prueba2/pagina1.html
```
 
> 📸 _Captura: contenido de ambas carpetas servido por Apache._
> `![Directorios](img/05-directorios.png)`
 
## 6. Redirección de la carpeta prueba a prueba2
 
La directiva `Redirect` (módulo `mod_alias`) se añade dentro del `VirtualHost`:
 
```bash
sudo nano /etc/apache2/sites-available/000-default.conf
```
 
```apache
<VirtualHost *:80>
    ...
    Redirect /prueba /prueba2
</VirtualHost>
```
 
```bash
sudo apache2ctl configtest
sudo systemctl reload apache2
```
 
Con curl vemos el código `302` y la cabecera `Location` (`-L` sigue la redirección):
 
```bash
curl -I http://localhost/prueba/pagina1.html
curl -L http://localhost/prueba/pagina1.html
```
 
Se obtiene el contenido de `/prueba2/pagina1.html`. Para que la redirección sea permanente se usaría `Redirect permanent` (código 301).
 
> 📸 _Captura: respuesta 302 y contenido final._
> `![Redirect carpeta](img/06-redirect-carpeta.png)`
 
## 7. Redirección de una sola página
 
También se puede redirigir un único fichero indicando la ruta completa. Añadimos en el mismo `VirtualHost`:
 
```apache
Redirect /prueba2/pagina2.html /prueba2/pagina1.html
```
 
```bash
sudo systemctl reload apache2
curl -I http://localhost/prueba2/pagina2.html
curl -L http://localhost/prueba2/pagina2.html
```
 
Solo `pagina2.html` se redirige; el resto de páginas de la carpeta siguen sirviéndose con normalidad.
 
> 📸 _Captura: redirección de una sola página._
> `![Redirect página](img/07-redirect-pagina.png)`
 
## 8. Directiva UserDir
 
`UserDir` permite que cada usuario publique su propio contenido en `http://servidor/~usuario/`. Habilitamos el módulo:
 
```bash
sudo a2enmod userdir
sudo systemctl restart apache2
```
 
Su configuración está en `/etc/apache2/mods-available/userdir.conf` (por defecto `UserDir public_html`). Creamos el contenido del usuario:
 
```bash
mkdir ~/public_html
echo '<h1>Web personal de '$USER'</h1>' > ~/public_html/index.html
chmod 711 ~
chmod 755 ~/public_html
```
 
Apache necesita permiso de paso (`x`) en la carpeta personal. Probamos:
 
```bash
curl http://localhost/~$USER/
```
 
> 📸 _Captura: página personal servida mediante UserDir._
> `![UserDir](img/08-userdir.png)`
 
## 9. Alias hacia una carpeta del usuario
 
Creamos una subcarpeta dentro del directorio del usuario:
 
```bash
mkdir ~/public_html/miweb
echo '<h1>Contenido servido con Alias</h1>' > ~/public_html/miweb/index.html
```
 
Añadimos el alias y los permisos de acceso en el `VirtualHost` (sustituye `usuario` por tu nombre de usuario):
 
```apache
Alias /miweb /home/usuario/public_html/miweb
 
<Directory /home/usuario/public_html/miweb>
    Require all granted
</Directory>
```
 
```bash
sudo apache2ctl configtest
sudo systemctl reload apache2
curl http://localhost/miweb/
```
 
> 📸 _Captura: alias funcionando._
> `![Alias](img/09-alias.png)`
 
## 10. Directiva Options e indexado de directorios
 
### ¿Para qué sirve y dónde aparece?
 
`Options` define qué características del servidor están disponibles en un directorio. Algunos valores habituales:
 
| Valor | Efecto |
|---|---|
| `Indexes` | Si no hay `index.html`, muestra el listado del directorio |
| `FollowSymLinks` | Permite seguir enlaces simbólicos |
| `ExecCGI` | Permite ejecutar scripts CGI |
| `MultiViews` | Negociación de contenido |
| `None` | Desactiva todas las opciones |
| `All` | Activa todas excepto `MultiViews` |
 
Se escribe dentro de bloques `<Directory>`, `<Location>` o `.htaccess` (este último solo si `AllowOverride` lo permite). Para localizarla:
 
```bash
grep -rn "Options" /etc/apache2/apache2.conf /etc/apache2/sites-available/
```
 
En Ubuntu aparece en `/etc/apache2/apache2.conf`:
 
```apache
<Directory /var/www/>
    Options Indexes FollowSymLinks
    AllowOverride None
    Require all granted
</Directory>
```
 
### ¿Indexa Apache los directorios?
 
Creamos un directorio sin página de inicio y lo consultamos:
 
```bash
sudo mkdir /var/www/html/sinindice
sudo touch /var/www/html/sinindice/fichero.txt
curl http://localhost/sinindice/
```
 
Devuelve una página `Index of /sinindice` con el listado, por lo que **sí indexa**.
 
### Cómo desactivarlo
 
Quitamos `Indexes` con el signo menos en `apache2.conf`:
 
```apache
<Directory /var/www/>
    Options -Indexes +FollowSymLinks
    AllowOverride None
    Require all granted
</Directory>
```
 
```bash
sudo apache2ctl configtest
sudo systemctl reload apache2
curl -I http://localhost/sinindice/
```
 
Ahora la respuesta es `403 Forbidden`.
 
> 📸 _Captura: listado de directorio antes y 403 después._
> `![Options](img/10-options.png)`
 
---
 
# Actividad 2.2: Scripts
 
Todos los scripts comprueban el número de parámetros y, si faltan, muestran la sintaxis correcta. Están en la carpeta [`scripts/`](scripts/). Se les da permiso de ejecución con:
 
```bash
chmod +x scripts/*.sh
```
 
## Script 1: añadir puerto de escucha
 
**Archivo:** [`scripts/anadir_puerto.sh`](scripts/anadir_puerto.sh)
 
Añade una directiva `Listen` a `/etc/apache2/ports.conf` si el puerto no está ya presente. Valida que el puerto sea un número entre 1 y 65535, comprueba la configuración y recarga Apache.
 
```bash
sudo ./scripts/anadir_puerto.sh 8080
sudo ./scripts/anadir_puerto.sh 8080   # segunda vez: avisa de que ya existe
./scripts/anadir_puerto.sh             # sin parámetros: muestra la sintaxis
```
 
> 📸 _Captura: ejecución del script (puerto nuevo, repetido y sin parámetros)._
> `![Script 1](img/11-script1.png)`
 
## Script 2: añadir dominio al fichero hosts
 
**Archivo:** [`scripts/anadir_host.sh`](scripts/anadir_host.sh)
 
Añade una línea `IP dominio` a `/etc/hosts` comprobando antes que el dominio no exista y que la IP tenga un formato válido.
 
```bash
sudo ./scripts/anadir_host.sh marisma.intranet 127.0.0.1
sudo ./scripts/anadir_host.sh marisma.intranet 127.0.0.1   # ya existe
./scripts/anadir_host.sh                                   # sin parámetros
```
 
> 📸 _Captura: ejecución del script._
> `![Script 2](img/12-script2.png)`
 
## Script 3: crear una página web
 
**Archivo:** [`scripts/crear_pagina.sh`](scripts/crear_pagina.sh)
 
Crea un fichero HTML con un título (`<title>`), una cabecera (`<h1>`) y un mensaje (`<p>`). Si el fichero ya existe no lo sobrescribe.
 
```bash
./scripts/crear_pagina.sh bienvenida "Mi página" "Bienvenido" "Este es mi primer mensaje"
sudo cp bienvenida.html /var/www/html/
curl http://localhost/bienvenida.html
```
 
> 📸 _Captura: ejecución del script y página resultante._
> `![Script 3](img/13-script3.png)`
 
---
 
## Conclusiones
 
Se ha puesto en marcha Apache y se han modificado sus parámetros principales (puertos, cabeceras, redirecciones, directorios de usuario, alias y opciones de directorio), comprobando cada cambio con `curl`. Además, se han automatizado tres tareas habituales de administración mediante scripts de shell con validación de parámetros.
