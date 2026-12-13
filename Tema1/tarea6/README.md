# Actividad #6: Virtual Hosts
## Teoría

El hosting virtual permite servir varios sitios web con un único servidor Apache. Hay dos tipos:

| Tipo | Cómo distingue el sitio | Cuándo se usa |
|---|---|---|
| **Basado en nombre** | Cabecera `Host` de la petición (`ServerName`) | Lo habitual: varios dominios con la misma IP |
| **Basado en IP** | IP a la que llega la petición | Cuando cada sitio necesita su propia IP |
| **Basado en puerto** | Puerto de escucha (`Listen`) | Pruebas o servicios internos |

Si ningún virtual host coincide con el nombre pedido, Apache usa el **primero** que se cargó (por orden alfabético de ficheros en `sites-enabled`).

## Práctica (dos sitios: `ejemplo1.com` y `ejemplo2.com`)

### 1. Crear la estructura de directorios

```bash
sudo mkdir -p /var/www/ejemplo1.com/public_html
sudo mkdir -p /var/www/ejemplo2.com/public_html
sudo chown -R $USER:$USER /var/www/ejemplo1.com/public_html /var/www/ejemplo2.com/public_html
sudo chmod -R 755 /var/www
```

### 2. Crear una página de prueba en cada sitio

```bash
echo '<h1>Bienvenido a ejemplo1.com</h1>' > /var/www/ejemplo1.com/public_html/index.html
echo '<h1>Bienvenido a ejemplo2.com</h1>' > /var/www/ejemplo2.com/public_html/index.html
```

### 3. Crear los ficheros de Virtual Host

Se parte del fichero por defecto:

```bash
sudo cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/ejemplo1.com.conf
sudo cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/ejemplo2.com.conf
```

`/etc/apache2/sites-available/ejemplo1.com.conf`:

```apache
<VirtualHost *:80>
    ServerAdmin admin@ejemplo1.com
    ServerName ejemplo1.com
    ServerAlias www.ejemplo1.com
    DocumentRoot /var/www/ejemplo1.com/public_html
    ErrorLog ${APACHE_LOG_DIR}/ejemplo1.com-error.log
    CustomLog ${APACHE_LOG_DIR}/ejemplo1.com-access.log combined
</VirtualHost>
```

`/etc/apache2/sites-available/ejemplo2.com.conf`:

```apache
<VirtualHost *:80>
    ServerAdmin admin@ejemplo2.com
    ServerName ejemplo2.com
    ServerAlias www.ejemplo2.com
    DocumentRoot /var/www/ejemplo2.com/public_html
    ErrorLog ${APACHE_LOG_DIR}/ejemplo2.com-error.log
    CustomLog ${APACHE_LOG_DIR}/ejemplo2.com-access.log combined
</VirtualHost>
```

Si se cambia el `DocumentRoot` a una ruta fuera de `/var/www/`, hay que dar permiso con un bloque `<Directory>` y `Require all granted`.

### 4. Activar los sitios y desactivar el de por defecto

```bash
sudo a2ensite ejemplo1.com.conf
sudo a2ensite ejemplo2.com.conf
sudo a2dissite 000-default.conf
sudo apache2ctl configtest
sudo systemctl reload apache2
```

### 5. Resolución de nombres

Como los dominios no existen en internet, se añaden al fichero `hosts` de la máquina desde la que se prueba (con la IP del servidor, o `127.0.0.1` si es la misma):

```bash
echo "127.0.0.1   ejemplo1.com www.ejemplo1.com ejemplo2.com www.ejemplo2.com" | sudo tee -a /etc/hosts
```

Si el navegador está en otra máquina (por ejemplo, el servidor es una máquina virtual en red local), se edita el `hosts` de esa máquina con la IP del servidor (en Windows: `C:\Windows\System32\drivers\etc\hosts`).

### 6. Comprobación

```bash
curl http://ejemplo1.com
curl http://ejemplo2.com
```

Cada comando debe devolver la página de su sitio. También se puede probar sin tocar `hosts`:

```bash
curl -H "Host: ejemplo2.com" http://localhost
```


Para ver cómo ha interpretado Apache la configuración:

```bash
sudo apache2ctl -S
```

## Variante: virtual host basado en IP

Se añade una segunda IP a la interfaz de red (ejemplo temporal):

```bash
sudo ip addr add 192.168.1.51/24 dev eth0
```

```apache
<VirtualHost 192.168.1.50:80>
    DocumentRoot /var/www/ejemplo1.com/public_html
</VirtualHost>

<VirtualHost 192.168.1.51:80>
    DocumentRoot /var/www/ejemplo2.com/public_html
</VirtualHost>
```
