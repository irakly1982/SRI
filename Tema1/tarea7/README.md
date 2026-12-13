# Actividad #7: Autenticación básica
## Preparación

Los módulos necesarios (`authn_file`, `authz_user`, `authz_groupfile`) vienen activados en Ubuntu. Para el ejercicio 5 y 6 hace falta además la compatibilidad con las directivas antiguas (`Order`, `Allow`, `Deny`, `Satisfy`):

```bash
sudo a2enmod access_compat
sudo systemctl restart apache2
```

## 1. Crear cinco usuarios

Con `htpasswd` (el primero con `-c` para crear el fichero; los siguientes **sin** `-c`, o se borraría el anterior). El fichero va fuera del `DocumentRoot`:

```bash
sudo htpasswd -c /etc/apache2/.htpasswd usuario1
sudo htpasswd /etc/apache2/.htpasswd usuario2
sudo htpasswd /etc/apache2/.htpasswd usuario3
sudo htpasswd /etc/apache2/.htpasswd usuario4
sudo htpasswd /etc/apache2/.htpasswd usuario5
```

Comprobación (las contraseñas aparecen cifradas):

```bash
cat /etc/apache2/.htpasswd
```

## 2. Crear dos grupos

Fichero `/etc/apache2/.htgroups`:

```bash
sudo nano /etc/apache2/.htgroups
```

```
grupo1: usuario1 usuario2
grupo2: usuario3 usuario4 usuario5
```

## 3. Directorio `privado1`: acceso para todos los usuarios

```bash
sudo mkdir /var/www/html/privado1
echo '<h1>Zona privada 1</h1>' | sudo tee /var/www/html/privado1/index.html
```

En `/etc/apache2/sites-available/000-default.conf`, dentro del `VirtualHost`:

```apache
<Directory /var/www/html/privado1>
    AuthType Basic
    AuthName "Zona privada 1"
    AuthBasicProvider file
    AuthUserFile /etc/apache2/.htpasswd
    Require valid-user
</Directory>
```

`Require valid-user` admite a cualquier usuario del fichero `.htpasswd`.

## 4. Directorio `privado2`: solo el grupo1

```bash
sudo mkdir /var/www/html/privado2
echo '<h1>Zona privada 2</h1>' | sudo tee /var/www/html/privado2/index.html
```

```apache
<Directory /var/www/html/privado2>
    AuthType Basic
    AuthName "Zona privada 2"
    AuthBasicProvider file
    AuthUserFile /etc/apache2/.htpasswd
    AuthGroupFile /etc/apache2/.htgroups
    Require group grupo1
</Directory>
```

Se recarga y se prueba:

```bash
sudo apache2ctl configtest
sudo systemctl reload apache2

curl -I http://localhost/privado1/                       # 401
curl -I -u usuario4:clave http://localhost/privado1/     # 200 (cualquier usuario)
curl -I -u usuario1:clave http://localhost/privado2/     # 200 (grupo1)
curl -I -u usuario4:clave http://localhost/privado2/     # 403 (autenticado, pero no es del grupo1)
```

> 📸 _Capturas: ventana de usuario y contraseña, y respuestas de curl._
> `![Autenticación básica](img/auth-basica.png)`

## 5. La directiva `Satisfy`

Cuando un directorio tiene a la vez **control por host** (`Order`, `Allow`, `Deny`) y **control por usuario** (`Require` con `AuthType`), `Satisfy` define cómo se combinan:

| Valor | Significado |
|---|---|
| `Satisfy All` (por defecto) | Se deben cumplir **las dos** condiciones: venir de un host permitido **y** autenticarse |
| `Satisfy Any` | Basta con cumplir **una**: venir de un host permitido **o** autenticarse |

Pertenece a `mod_access_compat` (en Apache 2.4 la forma moderna es `<RequireAny>` y `<RequireAll>`).

## 6. `privado2` solo accesible desde localhost, con `Satisfy`

```apache
<Directory /var/www/html/privado2>
    AuthType Basic
    AuthName "Zona privada 2"
    AuthBasicProvider file
    AuthUserFile /etc/apache2/.htpasswd
    AuthGroupFile /etc/apache2/.htgroups
    Require group grupo1

    Order Deny,Allow
    Deny from all
    Allow from 127.0.0.1

    Satisfy All
</Directory>
```

### Comportamiento

| Petición | `Satisfy All` | `Satisfy Any` |
|---|---|---|
| Desde localhost, sin usuario | Pide contraseña (401) | **Entra sin contraseña** |
| Desde localhost, usuario del grupo1 | Entra | Entra |
| Desde localhost, usuario del grupo2 | 403 | Entra (cumple la condición de host) |
| Desde otra IP, usuario del grupo1 | 403 (falla el host) | Entra (cumple la condición de usuario) |
| Desde otra IP, sin usuario | 403 | Pide contraseña (401) |

Conclusión: con `All` hay que cumplir ambas condiciones (máxima restricción); con `Any` basta una (el acceso desde localhost no exige contraseña y, desde fuera, quien se autentique entra).

Pruebas (la segunda IP se prueba desde otra máquina o con la IP real del servidor):

```bash
curl -I http://localhost/privado2/
curl -I -u usuario1:clave http://localhost/privado2/
curl -I http://IP_DEL_SERVIDOR/privado2/
curl -I -u usuario1:clave http://IP_DEL_SERVIDOR/privado2/
```

### Equivalente en Apache 2.4 sin `Satisfy`

`Satisfy Any`:

```apache
<RequireAny>
    Require ip 127.0.0.1
    Require group grupo1
</RequireAny>
```

`Satisfy All`:

```apache
<RequireAll>
    Require ip 127.0.0.1
    Require group grupo1
</RequireAll>
```
