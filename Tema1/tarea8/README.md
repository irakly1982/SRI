# Actividad #8: Autenticación Digest

## Diferencia con la autenticación básica

En la autenticación básica la contraseña viaja en claro (solo codificada en base64). En la **Digest** el cliente envía un resumen (hash MD5) calculado con usuario, contraseña, _realm_ (dominio) y un valor aleatorio del servidor, por lo que la contraseña no viaja en claro. Aun así, MD5 es débil y no cifra el contenido; para proteger de verdad se usa HTTPS.

## Preparación

```bash
sudo a2enmod auth_digest
sudo systemctl restart apache2
```

## 1. Crear los subdirectorios

```bash
sudo mkdir /var/www/html/grupo1 /var/www/html/grupo2
echo '<h1>Grupo 1</h1>' | sudo tee /var/www/html/grupo1/index.html
echo '<h1>Grupo 2</h1>' | sudo tee /var/www/html/grupo2/index.html
```

## 2. Crear los usuarios con `htdigest`

La sintaxis es `htdigest [-c] fichero dominio usuario`. El hash depende del dominio (_realm_), por lo que el mismo usuario en dos dominios son dos entradas distintas. `-c` solo en la primera creación del fichero:

```bash
sudo htdigest -c /etc/apache2/.htdigest dominio1 usuario1
sudo htdigest /etc/apache2/.htdigest dominio1 usuario2
sudo htdigest /etc/apache2/.htdigest dominio2 usuario3
sudo htdigest /etc/apache2/.htdigest dominio2 usuario4
```

Comprobación:

```bash
cat /etc/apache2/.htdigest
```

El formato es `usuario:dominio:hash`.

## 3. Configurar los directorios

En `000-default.conf`, dentro del `VirtualHost`:

```apache
<Directory /var/www/html/grupo1>
    AuthType Digest
    AuthName "dominio1"
    AuthDigestProvider file
    AuthUserFile /etc/apache2/.htdigest
    Require valid-user
</Directory>

<Directory /var/www/html/grupo2>
    AuthType Digest
    AuthName "dominio2"
    AuthDigestProvider file
    AuthUserFile /etc/apache2/.htdigest
    Require valid-user
</Directory>
```

`AuthName` debe coincidir **exactamente** con el dominio con el que se creó el usuario: es el _realm_ con el que se calcula el hash. Así, solo los usuarios de `dominio1` pueden entrar en `grupo1`, y solo los de `dominio2` en `grupo2`, aunque todos estén en el mismo fichero.

> **Nota sobre el enunciado:** pide que `grupo2` sea accesible "para los usuarios del dominio dominio1", pero parece una errata, porque lo lógico es que `grupo2` use `dominio2`. Si de verdad se quiere `dominio1` en ambos, basta con poner `AuthName "dominio1"` en `grupo2`.

```bash
sudo apache2ctl configtest
sudo systemctl reload apache2
```

## 4. Comprobación

```bash
curl -I http://localhost/grupo1/                                   # 401
curl -I --digest -u usuario1:clave http://localhost/grupo1/        # 200
curl -I --digest -u usuario3:clave http://localhost/grupo1/        # 401 (es de dominio2)
curl -I --digest -u usuario3:clave http://localhost/grupo2/        # 200
curl -I --digest -u usuario1:clave http://localhost/grupo2/        # 401 (es de dominio1)
```

> 📸 _Capturas: ventana de autenticación (se ve el dominio) y respuestas de curl._
> `![Digest](img/digest.png)`

## Instalación de phpMyAdmin (opcional)

Los enlaces recomendados explican cómo instalar y proteger phpMyAdmin. En Ubuntu moderno:

```bash
sudo apt install phpmyadmin
```

Una forma de protegerlo es añadir una capa de autenticación de Apache (Basic o Digest) a su directorio, con `AllowOverride All` y un `.htaccess`, o con un bloque `<Directory /usr/share/phpmyadmin>` como los de arriba.
