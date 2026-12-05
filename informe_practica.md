# Práctica: instalación y configuración de Apache2

**Alumno:** Michael Aguilar  
**Fecha:** 5 de diciembre de 2026  
**Sistema:** Ubuntu 24.04.5 LTS

Instalación, configuración, PHP y pruebas de carga.

<div class="page-break"></div>

## Índice

1. Entorno e instalación
2. Estructura, directivas y módulos
3. Resolución local de nombres
4. Puerto 8080 y páginas web
5. Listado de directorios
6. Alias y permisos
7. Redirección
8. Registros
9. PHP
10. Pruebas de carga con ApacheBench
11. Conclusiones y referencias

## 1. Entorno e instalación

La práctica se realizó directamente en este equipo con Ubuntu 24.04.5 LTS. La interfaz Wi-Fi tenía la dirección `192.168.1.38`. Se instalaron Apache2, PHP con el módulo de Apache y ApacheBench (`apache2-utils`). Las versiones comprobadas fueron Apache 2.4.58 (Ubuntu), PHP 8.3.6 y ApacheBench 2.3. La salida completa está en [apache_version.txt](evidencias/apache_version.txt), [php_version.txt](evidencias/php_version.txt) y [ab_version.txt](evidencias/ab_version.txt).

Después de instalar Apache, el servicio quedó activo y la página predeterminada respondió HTTP 200. La captura 00 conserva esa primera comprobación antes de personalizar el sitio.

![Captura 00: página predeterminada de Apache](evidencias/capturas/00_apache_predeterminada.png)

El servicio final se ejecuta con `systemd`; su estado se guardó en [systemctl_status.txt](evidencias/systemctl_status.txt). `apache2ctl configtest` devolvió `Syntax OK`.

## 2. Estructura, directivas y módulos

Las rutas principales utilizadas son:

| Elemento | Ruta habitual |
|---|---|
| Configuración principal | `/etc/apache2/apache2.conf` |
| Puertos | `/etc/apache2/ports.conf` |
| Sitios disponibles y habilitados | `/etc/apache2/sites-available/` y `/etc/apache2/sites-enabled/` |
| Módulos disponibles y habilitados | `/etc/apache2/mods-available/` y `/etc/apache2/mods-enabled/` |
| Configuración adicional | `/etc/apache2/conf-available/` y `/etc/apache2/conf-enabled/` |
| Registros | `/var/log/apache2/` |

Las salidas de `apache2ctl -V`, `-S` y `-M` están en [apache_V_anfitrion.txt](evidencias/apache_V_anfitrion.txt), [apache_S_anfitrion.txt](evidencias/apache_S_anfitrion.txt) y [apache_M_anfitrion.txt](evidencias/apache_M_anfitrion.txt). El listado de `/etc/apache2` está en [apache_directorios.txt](evidencias/apache_directorios.txt).

Directivas empleadas:

- `Listen 8080`: hace que Apache atienda conexiones TCP en el puerto 8080.
- `<VirtualHost *:8080>`: define el sitio para las solicitudes recibidas en ese puerto.
- `ServerName michael-victus`: fija el nombre principal del sitio.
- `DocumentRoot /var/www/html`: establece dónde se encuentran las páginas públicas.
- `<Directory>`: aplica permisos y opciones de Apache a una ruta local.
- `Options -Indexes`: desactiva la generación automática del índice de directorio.
- `Alias /tmp/ /srv/tmpweb/`: publica una carpeta que está fuera del DocumentRoot.
- `Redirect permanent`: responde con una redirección HTTP permanente, código 301.
- `Include`: carga otros ficheros de configuración, por ejemplo, los que activan sitios y módulos.

Módulos activos relevantes:

| Módulo | Función y estado |
|---|---|
| `dir` | Busca un fichero índice como `index.html` al solicitar un directorio. Activo. |
| `mime` | Asocia extensiones con tipos MIME para servir el contenido correctamente. Activo. |
| `access_compat` | Mantiene compatibilidad con directivas antiguas de control de acceso. Activo por defecto. |
| `rewrite` | Permite reescribir URL mediante reglas. Se habilitó para esta práctica. |
| `php` | Ejecuta PHP con `mod_php`. Se activó al instalar `libapache2-mod-php`; usa `mpm_prefork`. |
| `autoindex` | Genera el listado de directorios cuando `Indexes` está permitido. Activo, aunque el listado se deshabilitó para el sitio. |

También están activos módulos de autorización, alias, compresión, filtrado y negociación de contenido. La lista completa aparece en el archivo de módulos citado arriba.

## 3. Resolución local de nombres

Se añadió a `/etc/hosts` esta asociación para el equipo:

```text
192.168.1.38 michael-victus michaelaguilar www.michaelaguilar.daw prueba.michaelaguilar.daw noticias.michaelaguilar.daw departamentos.michaelaguilar.daw
```

`getent hosts` confirmó que los nombres resuelven a `192.168.1.38`; los resultados están en [resolucion_hosts.txt](evidencias/resolucion_hosts.txt). Esta edición solo afecta a este equipo. Para acceder desde otro ordenador habría que añadir allí una entrada equivalente o configurar DNS.

## 4. Puerto 8080 y páginas web

Se cambió `Listen 80` por `Listen 8080` en `/etc/apache2/ports.conf` y el sitio predeterminado se configuró como `<VirtualHost *:8080>`. La configuración de puertos utilizada está en [ports_conf.txt](evidencias/ports_conf.txt). Se personalizó `index.html` y se creó `info.html`.

![Captura 01: página principal](evidencias/capturas/01_inicio.png)

![Captura 02: página informativa](evidencias/capturas/02_info.png)

Ambas páginas respondieron HTTP 200 en `http://michael-victus:8080/` y `http://michael-victus:8080/info.html`.

## 5. Listado de directorios

Se creó `/var/www/html/carpeta/` con `archivo1.txt` y `archivo2.txt`, sin fichero índice. Primero se habilitó temporalmente `Options Indexes`; Apache respondió HTTP 200 y mostró esos nombres (captura 07). Exponer listados puede revelar nombres y estructura de archivos. Desactivar el índice evita esa exposición accidental, aunque por sí solo no protege archivos que sean accesibles directamente.

La configuración final usa `Options FollowSymLinks`, sin `Indexes`. Al volver a solicitar `/carpeta/`, Apache respondió HTTP 403 (captura 06). El registro `AH01276` explica que no hay `DirectoryIndex` y que el índice generado está prohibido; está en [error_excerpt.txt](evidencias/error_excerpt.txt).

![Captura 07: listado permitido temporalmente](evidencias/capturas/07_listado_habilitado.png)

![Captura 06: listado desactivado](evidencias/capturas/06_carpeta_bloqueada.png)

## 6. Alias y permisos

Se creó `/srv/tmpweb/prueba.html`, fuera de `/var/www/html`, y se configuró:

```apache
Alias /tmp/ /srv/tmpweb/
<Directory /srv/tmpweb>
    Options -Indexes
    Require all granted
</Directory>
```

`http://michael-victus:8080/tmp/prueba.html` respondió HTTP 200 (captura 03). `namei -l` mostró los permisos de toda la ruta en [alias_permissions.txt](evidencias/alias_permissions.txt). Si Apache no puede recorrer un directorio o leer el fichero, suele responder 403 y registrar el problema. Si el puerto de `Listen` no coincide con el del VirtualHost, Apache no atenderá las solicitudes en el puerto esperado.

![Captura 03: contenido servido mediante Alias](evidencias/capturas/03_alias.png)

## 7. Redirección

Se configuró:

```apache
Redirect permanent /inicio http://michael-victus:8080/
```

La solicitud a `/inicio` devolvió `301 Moved Permanently` y la cabecera `Location` apuntó a la página principal. Una redirección 302 indica un cambio temporal; una 301 anuncia un cambio permanente y puede quedar almacenada en caché por clientes y buscadores. La respuesta observada está en [comprobaciones_anfitrion.txt](evidencias/comprobaciones_anfitrion.txt).

## 8. Registros

Apache guarda las solicitudes en `/var/log/apache2/access.log` y los avisos y errores en `/var/log/apache2/error.log`. Se conservaron ejemplos en [access_excerpt.txt](evidencias/access_excerpt.txt) y [error_excerpt.txt](evidencias/error_excerpt.txt).

Ejemplo real de `access.log`:

```text
192.168.1.38 - - [05/Dec/2026:17:07:13 +0100] "GET /info.html HTTP/1.1" 200 415 "-" "curl/8.5.0"
```

Los campos son: IP del cliente (`192.168.1.38`), identificador remoto (`-`), usuario autenticado (`-`), fecha y zona horaria, método y ruta HTTP, versión HTTP, código de respuesta (`200`), bytes enviados (`415`), referencia (`-`) y agente (`curl/8.5.0`).

El mensaje `AH01276` en `error.log` se produjo al probar `/carpeta/` con `Indexes` desactivado. Fue el resultado esperado: no existía un índice y Apache tenía prohibido generar el listado. Se comprobó que la página es accesible cuando corresponde, pero se mantiene bloqueado el listado automático.

## 9. PHP

Se instaló `libapache2-mod-php` y se comprobó `php_module` en `apache2ctl -M`. Cuando Apache recibe una solicitud para un fichero `.php`, `mod_php` ejecuta el script en el servidor y envía al navegador el resultado generado, sin entregar el código fuente.

`phpinfo.php` confirmó que PHP se ejecuta con Apache (captura 04). `archivos.php` mostró los nombres dentro del DocumentRoot del laboratorio (captura 05); el ejemplo se limitó a esa carpeta para no recorrer rutas sensibles del sistema.

![Captura 04: salida de phpinfo](evidencias/capturas/04_phpinfo.png)

![Captura 05: listado acotado generado con PHP](evidencias/capturas/05_archivos_php.png)

## 10. Pruebas de carga con ApacheBench

Se enviaron 1.000 solicitudes a `info.html` y 1.000 a `phpinfo.php` con concurrencias 1, 10 y 50. Para PHP se usó `ab -l`: `phpinfo()` produce datos variables y su longitud cambia entre solicitudes, por lo que `-l` evita marcar esa variación como fallo. Todas las pruebas completaron 1.000 peticiones sin fallos. Las salidas completas están en los ficheros `ab_*.txt` de la carpeta [evidencias](evidencias/).

| Página | Concurrencia | Completadas | Fallidas | Media por solicitud (ms) | Media con concurrencia (ms) | Peticiones/s | Transferencia (KB/s) |
|---|---:|---:|---:|---:|---:|---:|---:|
| Estática `info.html` | 1 | 1000 | 0 | 0.157 | 0.157 | 6370.97 | 2700.20 |
| Estática `info.html` | 10 | 1000 | 0 | 0.608 | 0.061 | 16459.82 | 6976.14 |
| Estática `info.html` | 50 | 1000 | 0 | 3.028 | 0.061 | 16514.19 | 6999.18 |
| PHP `phpinfo.php` | 1 | 1000 | 0 | 0.523 | 0.523 | 1912.97 | 137554.17 |
| PHP `phpinfo.php` | 10 | 1000 | 0 | 0.965 | 0.096 | 10366.88 | 745452.74 |
| PHP `phpinfo.php` | 50 | 1000 | 0 | 4.894 | 0.098 | 10215.86 | 734593.13 |

Las pruebas con concurrencia 10 y 50 lograron más peticiones por segundo que con concurrencia 1. Al pasar de 10 a 50 aumentó el tiempo medio de cada solicitud sin mejorar de forma apreciable el rendimiento total. PHP procesó menos solicitudes por segundo que el contenido estático. Su transferencia en KB/s es mayor porque `phpinfo.php` genera una página extensa, de unos 73 KB.

También se lanzaron al mismo tiempo dos pruebas con concurrencia 10, una por cada página, desde procesos separados. Ambas completaron 1.000 peticiones sin fallos; resultados en [ab_simultanea_estatica.txt](evidencias/ab_simultanea_estatica.txt) y [ab_simultanea_php.txt](evidencias/ab_simultanea_php.txt). Son mediciones locales en este equipo y no representan el rendimiento desde otra máquina de la red.

## 11. Conclusiones y referencias

Se instaló Apache2 en Ubuntu y se verificaron el servicio, el VirtualHost en el puerto 8080, la resolución local de nombres, páginas estáticas, listado de directorios, Alias, redirección 301, registros, PHP y pruebas de carga. El listado automático permanece desactivado y `apache2ctl configtest` confirma que la configuración es válida.

Para liberar el puerto 8080 se detuvo, con autorización, un proceso Java Spring Boot que lo ocupaba. La práctica deja Apache utilizando ese puerto. Se guardó una copia de la configuración Apache y de `/etc/hosts` previa a los cambios en `evidencias/configuracion_original_anfitrion/` para facilitar su restauración al limpiar el entorno.

Referencias oficiales:

- [Documentación de Apache HTTP Server 2.4](https://httpd.apache.org/docs/2.4/)
- [Directivas de Apache](https://httpd.apache.org/docs/2.4/mod/directives.html)
- [Módulos de Apache](https://httpd.apache.org/docs/2.4/mod/)
- [Manual de PHP](https://www.php.net/manual/es/)
