# Actividad #9: Autenticación con mod_authn_dbd (MySQL)

## Idea

En lugar de guardar los usuarios en un fichero `.htpasswd`, Apache consulta una base de datos MySQL: `mod_dbd` gestiona la conexión y `mod_authn_dbd` ejecuta la consulta que obtiene la contraseña (cifrada) del usuario.

## 1. Instalar el controlador y activar los módulos

```bash
sudo apt install mysql-server libaprutil1-dbd-mysql
sudo a2enmod dbd authn_dbd authn_socache
sudo systemctl restart apache2
```

## 2. Crear la base de datos, la tabla y el usuario de MySQL

```bash
sudo mysql
```

```sql
CREATE DATABASE authdb;

CREATE TABLE authdb.users (
    user_name   VARCHAR(50)  NOT NULL PRIMARY KEY,
    user_passwd VARCHAR(255) NOT NULL
);

CREATE USER 'apacheauth'@'localhost' IDENTIFIED WITH mysql_native_password BY 'clave_segura';
GRANT SELECT ON authdb.users TO 'apacheauth'@'localhost';
FLUSH PRIVILEGES;
exit
```

El usuario de Apache solo necesita permiso `SELECT`. Se usa `mysql_native_password` porque el controlador de Apache puede no soportar el método de autenticación por defecto de MySQL 8.

## 3. Insertar usuarios con la contraseña cifrada

`mod_authn_dbd` espera el mismo formato de hash que `htpasswd`. Se genera con `-B` (bcrypt) y se toma la parte posterior a los dos puntos:

```bash
htpasswd -nbB usuario1 clave1
# usuario1:$2y$05$....
```

```sql
INSERT INTO authdb.users (user_name, user_passwd)
VALUES ('usuario1', '$2y$05$....');
```

Se repite con los usuarios que se quieran crear (los hashes bcrypt contienen el carácter `$`, que hay que copiar tal cual).

## 4. Configurar Apache

Las directivas `DBD*` deben ir en el contexto del servidor o de un virtual host, no dentro de `<Directory>`. En `/etc/apache2/sites-available/000-default.conf`:

```apache
DBDriver mysql
DBDParams "host=localhost,dbname=authdb,user=apacheauth,pass=clave_segura"
DBDMin  1
DBDKeep 2
DBDMax  10
DBDExptime 300

<Directory /var/www/html/privadodb>
    AuthType Basic
    AuthName "Zona con autenticacion DBD"
    AuthBasicProvider dbd
    AuthDBDUserPWQuery "SELECT user_passwd FROM users WHERE user_name = %s"
    Require valid-user
</Directory>
```

- `AuthBasicProvider dbd` indica que las contraseñas están en la base de datos.
- `AuthDBDUserPWQuery` es la consulta que devuelve el hash para el usuario (`%s` se sustituye por el nombre).
- `DBDMin`, `DBDKeep` y `DBDMax` controlan el número de conexiones abiertas.

Directorio de prueba:

```bash
sudo mkdir /var/www/html/privadodb
echo '<h1>Zona protegida con MySQL</h1>' | sudo tee /var/www/html/privadodb/index.html
sudo apache2ctl configtest
sudo systemctl reload apache2
```

## 5. Comprobación

```bash
curl -I http://localhost/privadodb/                         # 401
curl -I -u usuario1:clave1 http://localhost/privadodb/      # 200
curl -I -u usuario1:otra http://localhost/privadodb/        # 401
```

Si falla, se revisa el registro de errores:

```bash
sudo tail -n 20 /var/log/apache2/error.log
```

> 📸 _Capturas: tabla de usuarios, ventana de autenticación y respuesta 200._
> `![DBD](img/dbd.png)`

## Nota de seguridad

La contraseña de MySQL queda en texto claro en `DBDParams`. Por eso el fichero de configuración solo debe ser legible por root, el usuario de MySQL solo debe tener `SELECT` sobre esa tabla, y en un entorno real la autenticación básica debe ir sobre HTTPS (actividad 10).
