# Actividad #10: HTTPS con certificado autofirmado y con Let's Encrypt

## Teoría breve

En la criptografía asimétrica cada parte tiene un par de claves: la **pública**, que se distribuye, y la **privada**, que no sale del servidor. Lo que se cifra con una solo se descifra con la otra. En HTTPS el servidor presenta un **certificado** (su clave pública firmada por una autoridad) y, tras verificarlo, cliente y servidor acuerdan una clave de sesión simétrica para cifrar la comunicación.

Un certificado **autofirmado** lo firma el propio servidor, por lo que el navegador avisa de que no es de confianza. Un certificado de **Let's Encrypt** lo firma una autoridad de certificación reconocida, pero exige un nombre de dominio.

## Parte 0: Preparar la instancia EC2

1. Crear una instancia EC2 con Ubuntu Server.
2. En el **grupo de seguridad**, abrir los puertos **22** (SSH), **80** (HTTP) y **443** (HTTPS) desde cualquier origen.
3. Anotar la **IP pública**. Si se quiere que no cambie al reiniciar la instancia, asociar una **IP elástica**.
4. Instalar Apache:

```bash
sudo apt update
sudo apt install apache2 -y
```

> 📸 _Capturas: grupo de seguridad con los puertos abiertos y página de Apache por la IP pública._
> `![EC2](img/ec2.png)`

## Parte 1: Certificado autofirmado con OpenSSL

### 1. Crear el certificado y la clave

```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/private/apache-selfsigned.key \
  -out /etc/ssl/certs/apache-selfsigned.crt
```

Pide los datos del certificado (país, provincia, organización...). El campo **Common Name** debe ser la IP pública o el nombre del servidor. Se puede comprobar:

```bash
openssl x509 -in /etc/ssl/certs/apache-selfsigned.crt -noout -subject -dates
```

### 2. Activar el módulo SSL

```bash
sudo a2enmod ssl
```

### 3. Configurar el Virtual Host SSL

Se edita el fichero que Ubuntu trae de ejemplo, `/etc/apache2/sites-available/default-ssl.conf`, y se dejan estas líneas:

```apache
<VirtualHost *:443>
    ServerAdmin webmaster@localhost
    DocumentRoot /var/www/html

    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined

    SSLEngine on
    SSLCertificateFile    /etc/ssl/certs/apache-selfsigned.crt
    SSLCertificateKeyFile /etc/ssl/private/apache-selfsigned.key
</VirtualHost>
```

(En el fichero original estas directivas están dentro de `<IfModule mod_ssl.c>` y apuntan al certificado "snakeoil"; basta con cambiar las dos rutas.)

### 4. Activar el sitio y reiniciar

```bash
sudo a2ensite default-ssl.conf
sudo apache2ctl configtest
sudo systemctl restart apache2
```

### 5. (Opcional) Redirigir HTTP a HTTPS

```bash
sudo a2enmod rewrite
```

En `/etc/apache2/sites-available/000-default.conf`, dentro del `VirtualHost *:80`:

```apache
RewriteEngine On
RewriteCond %{HTTPS} off
RewriteRule ^ https://%{HTTP_HOST}%{REQUEST_URI} [R=301,L]
```

```bash
sudo systemctl restart apache2
```

### 6. Comprobación

```bash
curl -k -I https://IP_PUBLICA/       # -k: acepta el certificado autofirmado
curl -I http://IP_PUBLICA/           # debe devolver 301 hacia https
```

En el navegador, `https://IP_PUBLICA` muestra un aviso de certificado no confiable (esperado). Al aceptar la excepción se ve la página.

## Parte 2: Let's Encrypt con Certbot

### 1. Registrar el dominio en No-IP

1. Crear una cuenta en [noip.com](https://www.noip.com) y un **hostname** gratuito (por ejemplo `miservidor.ddns.net`).
2. Apuntar el hostname (registro **A**) a la **IP pública** de la instancia. Con una IP elástica no hace falta actualizarla.
3. Comprobar la resolución:

```bash
nslookup miservidor.ddns.net
curl -I http://miservidor.ddns.net
```

Let's Encrypt valida el dominio accediendo por el **puerto 80**, por lo que debe estar abierto en el grupo de seguridad y Apache debe responder en ese nombre.

### 2. Indicar el dominio en Apache

En `000-default.conf`:

```apache
ServerName miservidor.ddns.net
```

```bash
sudo systemctl reload apache2
```

### 3. Instalar Certbot

```bash
sudo snap install core
sudo snap refresh core
sudo apt remove certbot -y
sudo snap install --classic certbot
sudo ln -fs /snap/bin/certbot /usr/bin/certbot
```

### 4. Obtener el certificado

Interactivo:

```bash
sudo certbot --apache
```

No interactivo:

```bash
sudo certbot --apache -m tu@correo.com --agree-tos --no-eff-email \
  -d miservidor.ddns.net --non-interactive --redirect
```

Certbot crea el Virtual Host SSL (`/etc/apache2/sites-available/000-default-le-ssl.conf`), configura el certificado y, si se acepta, la redirección de HTTP a HTTPS.

### 5. Comprobar la renovación automática

Los certificados de Let's Encrypt duran 90 días. Certbot instala un temporizador que los renueva:

```bash
systemctl list-timers | grep certbot
sudo certbot renew --dry-run
```

### 6. Comprobación final

```bash
curl -I https://miservidor.ddns.net
sudo certbot certificates
```

En el navegador aparece el candado, sin ningún aviso. El detalle del certificado muestra como emisor Let's Encrypt.

## Conclusiones

Se han configurado dos formas de HTTPS en Apache: un certificado autofirmado, útil para pruebas pero no confiable para los navegadores, y un certificado de Let's Encrypt emitido por una autoridad reconocida y con renovación automática.
