# Práctica: instalación y configuración de Nginx

**Alumno:** Michael Aguilar  
**Fecha:** 5 de diciembre de 2026  
**Entorno:** Ubuntu 24.04.5 LTS

Instalación, bloques de servidor, PHP-FPM y pruebas de carga.

<div class="page-break"></div>

## Índice

1. Entorno e instalación
2. Estructura y directivas de Nginx
3. Resolución local de nombres
4. Puerto 8080 y sitio principal
5. Listado de directorios
6. Alias a una ruta externa
7. Redirección
8. Virtual host de noticias
9. Registros
10. PHP-FPM
11. ApacheBench y comparación con Apache
12. Conclusiones y referencias

## 1. Entorno e instalación

La práctica se realizó en Ubuntu 24.04.5 LTS directamente en el equipo, no dentro de una máquina virtual. La interfaz Wi-Fi tenía la dirección `192.168.1.38`; por tanto, no se cambió la red del equipo entre NAT y puente. Se instalaron Nginx, PHP-FPM, PHP CLI y ApacheBench (`apache2-utils`). Versiones: Nginx 1.24.0 (Ubuntu), PHP 8.3.6 y ApacheBench 2.3. Las salidas están en [nginx_version.txt](evidencias/nginx_version.txt), [php_version.txt](evidencias/php_version.txt) y [ab_version.txt](evidencias/ab_version.txt).

La página predeterminada respondió HTTP 200 antes de cambiar el puerto y el contenido. La captura 00 muestra la bienvenida inicial de Nginx. Se guardó la configuración efectiva inicial en [nginx_T_base.txt](evidencias/nginx_T_base.txt), se validó con `nginx -t` y se copió `/etc/nginx/nginx.conf` a `/etc/nginx/nginx.conf.backup` antes de modificar los sitios.

![Captura 00: página predeterminada de Nginx](evidenciasNginx/capturas/00_nginx_predeterminada.png)

Al preparar el puerto `8080`, se detuvo el proceso Java que lo ocupaba, con autorización previa. Nginx y PHP-FPM quedaron activos como servicios de `systemd`; sus estados están en [nginx_status_final.txt](evidencias/nginx_status_final.txt) y [php_fpm_status_final.txt](evidencias/php_fpm_status_final.txt).

## 2. Estructura y directivas de Nginx

| Elemento | Ubicación usada en Ubuntu |
|---|---|
| Configuración principal | `/etc/nginx/nginx.conf` |
| Bloques de servidor disponibles | `/etc/nginx/sites-available/` |
| Bloques habilitados | `/etc/nginx/sites-enabled/` |
| Configuración global adicional | `/etc/nginx/conf.d/` |
| Módulos disponibles y habilitados | `/etc/nginx/modules-available/` y `/etc/nginx/modules-enabled/` |
| Registros | `/var/log/nginx/access.log` y `/var/log/nginx/error.log` |

En este paquete de Ubuntu no existe `/usr/share/nginx/modules-available/`; la ruta de módulos indicada por la compilación es `/usr/lib/nginx/modules`, pero no hay módulos dinámicos instalados en este equipo. Las carpetas `modules-available` y `modules-enabled` de `/etc/nginx` están vacías. `nginx -V` muestra los módulos que vienen compilados y las opciones de compilación. Evidencias: [directorios_nginx.txt](evidencias/directorios_nginx.txt), [modulos_disponibles.txt](evidencias/modulos_disponibles.txt) y [nginx_version.txt](evidencias/nginx_version.txt).

Directivas y bloques principales:

- `http {}` agrupa la configuración HTTP global, tipos MIME, logs e inclusiones.
- `server {}` define un sitio virtual, con sus nombres, puertos y contenido.
- `location {}` selecciona reglas por ruta o patrón de URL.
- `listen 8080` indica en qué puerto acepta conexiones ese bloque.
- `server_name` enumera los nombres que hacen coincidir una solicitud con un bloque.
- `root` forma la ruta local añadiéndole la URI solicitada.
- `index` fija los ficheros que se buscan al solicitar un directorio.
- `include` incorpora otros ficheros; la configuración principal incluye los sitios habilitados y `snippets/fastcgi-php.conf` incluye parámetros de FastCGI.
- `alias` sustituye la parte de URL correspondiente a la ubicación por una ruta local distinta.

La configuración efectiva completa final está en [nginx_T_final.txt](evidencias/nginx_T_final.txt), los sitios habilitados en [sitios_habilitados.txt](evidencias/sitios_habilitados.txt), y las configuraciones finales en [default](evidencias/configuracion_nginx_final_default.conf) y [noticias](evidencias/configuracion_nginx_final_noticias.conf). La validación final de `nginx -t` devolvió “syntax is ok” y “test is successful” ([nginx_t_final.txt](evidencias/nginx_t_final.txt)).

## 3. Resolución local de nombres

Se añadió en `/etc/hosts` esta asociación, usando el identificador de Michael Aguilar:

```text
192.168.1.38 michael-victus michaelaguilar www.michaelaguilar.daw prueba.michaelaguilar.daw noticias.michaelaguilar.daw departamentos.michaelaguilar.daw
```

`getent hosts` resolvió los cinco nombres a `192.168.1.38` y `ping -c 1 michael-victus` respondió. Los resultados están en [resolucion_hosts.txt](evidencias/resolucion_hosts.txt) y la asociación final en [hosts_final.txt](evidencias/hosts_final.txt). La entrada solo afecta a este equipo; otros clientes necesitarían una entrada equivalente o DNS local.

## 4. Puerto 8080 y sitio principal

El bloque `default` escucha en `8080` para IPv4 e IPv6, usa como nombres principales `michael-victus` y `www.michaelaguilar.daw`, y sirve `/var/www/html`. El sitio se habilita mediante el enlace simbólico `/etc/nginx/sites-enabled/default`. `index.html` es la página principal y `info.html` sirve como recurso estático para ApacheBench.

![Captura 01: página principal](evidenciasNginx/capturas/01_inicio.png)

![Captura 02: página estática de información](evidenciasNginx/capturas/02_info.png)

Las dos páginas respondieron HTTP 200 en `http://michael-victus:8080/` y `http://michael-victus:8080/info.html`. El resumen de respuestas está en [comprobaciones_http.txt](evidencias/comprobaciones_http.txt).

## 5. Listado de directorios

Se creó `/var/www/html/carpeta/` con `archivo1.txt` y `archivo2.txt`, sin `index.html`. Con la configuración inicial/final, que deja `autoindex off`, Nginx devolvió HTTP 403 porque no encontró un índice y no está autorizado a producir uno (captura 03). Esta diferencia fue visible frente a la configuración Apache de la práctica anterior, que mostraba nombres al permitir `Indexes`.

Después se habilitó temporalmente:

```nginx
location /carpeta/ {
    autoindex on;
}
```

Nginx mostró los dos archivos (captura 08). Luego se restauró la configuración final, que contiene `autoindex off`; `/carpeta/` volvió a responder 403. Desactivar el listado evita revelar nombres y organización de ficheros a quien explore el sitio, aunque no sustituye permisos ni reglas de acceso: un archivo conocido todavía puede servirse si es público.

![Captura 03: listado desactivado](evidenciasNginx/capturas/03_carpeta_sin_autoindex.png)

![Captura 08: listado habilitado temporalmente](evidenciasNginx/capturas/08_carpeta_autoindex_activo.png)

## 6. Alias a una ruta externa

Se creó `/srv/tmpweb/prueba.html`, fuera de `/var/www`, y se configuró:

```nginx
location /tmp/ {
    alias /srv/tmpweb/;
    autoindex off;
}
```

`http://michael-victus:8080/tmp/prueba.html` respondió HTTP 200 (captura 04). `namei -l` mostró los permisos de cada componente de la ruta en [alias_permisos.txt](evidencias/alias_permisos.txt). Se usa `alias` porque `/tmp/` debe corresponder directamente a `/srv/tmpweb/`; con `root`, Nginx añadiría la URI completa a la raíz configurada. Si Nginx no puede atravesar un directorio o leer el fichero, la solicitud suele fallar con 403 y el registro indica la ruta.

![Captura 04: página servida con Alias](evidenciasNginx/capturas/04_alias.png)

## 7. Redirección

La ruta exacta `/inicio` contiene `return 301 http://michael-victus:8080/;`. `curl -I http://michael-victus:8080/inicio` devolvió `301 Moved Permanently` y la cabecera `Location` apuntó a la portada.

- **301** indica que el cambio es permanente; clientes y buscadores pueden conservarlo en caché.
- **302** indica que el cambio es temporal.
- **404** comunica que la ruta o el recurso no existe.
- **rewrite** transforma una URI según una regla; puede servir internamente otra ruta o combinarse con una redirección. Para esta ruta fija se usó `return`.

La respuesta observada se incluye en [comprobaciones_http.txt](evidencias/comprobaciones_http.txt).

## 8. Virtual host de noticias

Se creó `/etc/nginx/sites-available/noticias` y se habilitó mediante el enlace simbólico `/etc/nginx/sites-enabled/noticias`. El bloque escucha también en `8080`, reconoce `noticias.michaelaguilar.daw` y usa `/var/www/noticias` como raíz.

![Captura 05: segundo sitio de noticias](evidenciasNginx/capturas/05_noticias.png)

La URL `http://noticias.michaelaguilar.daw:8080/` respondió HTTP 200 y mostró el contenido de noticias. Nginx primero recibe la conexión en el puerto y dirección `listen`, y después compara el encabezado HTTP `Host` con `server_name`; así selecciona el bloque coincidente. Si no encuentra coincidencia, usa el servidor predeterminado para esa combinación de dirección y puerto.

## 9. Registros

Los registros consultados están en `/var/log/nginx/access.log` y `/var/log/nginx/error.log`. Se guardaron muestras completas en [access_log.txt](evidencias/access_log.txt) y [error_log.txt](evidencias/error_log.txt).

Entrada real de acceso:

```text
192.168.1.38 - - [05/Dec/2026:21:25:59 +0100] "GET /info.html HTTP/1.0" 200 403 "-" "ApacheBench/2.3"
```

La IP cliente fue `192.168.1.38`; después aparecen dos campos de identidad no disponibles (`-`), fecha y zona horaria, método/ruta/versión HTTP, estado (`200`), bytes enviados (`403`), referer (`-`) y agente (`ApacheBench/2.3`).

Ejemplo real de error:

```text
2026/12/05 21:28:07 [error] 102605#102605: *12074 directory index of "/var/www/html/carpeta/" is forbidden, client: 192.168.1.38, server: michael-victus, request: "GET /carpeta/ HTTP/1.1", host: "michael-victus:8080"
```

El mensaje se produjo al probar un directorio sin índice con `autoindex off`. Para observar la diferencia se habilitó `autoindex on` temporalmente; después se devolvió a `off` y el 403 final quedó confirmado. El ejemplo está en [error_log_ejemplo.txt](evidencias/error_log_ejemplo.txt).

## 10. PHP-FPM

PHP-FPM ejecuta los scripts PHP como un servicio separado; Nginx les pasa solicitudes FastCGI por el socket Unix `/run/php/php8.3-fpm.sock`. La configuración de `location ~ \.php$` incluye `snippets/fastcgi-php.conf` y apunta a ese socket. La configuración actual de PHP-FPM usa el usuario `www-data`, modo `dynamic` y `pm.max_children = 5`; se documentó en [php_fpm_pool.txt](evidencias/php_fpm_pool.txt).

`phpinfo.php` confirmó que se está procesando PHP mediante FPM (captura 06). `archivos.php` devuelve solo los nombres de archivos dentro del directorio público de la práctica (captura 07); se limitó el ejemplo para no recorrer rutas sensibles del equipo. No debe dejarse `phpinfo.php` publicado en un servidor de producción porque muestra detalles del entorno.

![Captura 06: phpinfo procesado por FPM](evidenciasNginx/capturas/06_phpinfo.png)

![Captura 07: salida del script de archivos](evidenciasNginx/capturas/07_archivos_php.png)

## 11. ApacheBench y comparación con Apache

Se midieron 1.000 solicitudes por recurso, con concurrencias 1, 10 y 50. Para PHP se usó `ab -l`, ya que el contenido de `phpinfo()` cambia entre solicitudes y su longitud no es constante. Las seis pruebas completaron 1.000 peticiones sin fallos. Las salidas completas están en `evidencias/ab_*.txt`.

| Página | Concurrencia | Completadas | Fallidas | Media por solicitud (ms) | Media con concurrencia (ms) | Peticiones/s | Transferencia (KB/s) |
|---|---:|---:|---:|---:|---:|---:|---:|
| Estática `info.html` | 1 | 1000 | 0 | 0.120 | 0.120 | 8366.80 | 5270.10 |
| Estática `info.html` | 10 | 1000 | 0 | 0.690 | 0.069 | 14499.69 | 9133.10 |
| Estática `info.html` | 50 | 1000 | 0 | 3.405 | 0.068 | 14682.78 | 9248.43 |
| PHP `phpinfo.php` | 1 | 1000 | 0 | 0.532 | 0.532 | 1881.40 | 128002.78 |
| PHP `phpinfo.php` | 10 | 1000 | 0 | 2.156 | 0.216 | 4638.18 | 315567.52 |
| PHP `phpinfo.php` | 50 | 1000 | 0 | 11.224 | 0.224 | 4454.86 | 303095.16 |

Con 10 conexiones simultáneas aumentaron las peticiones/s respecto a una conexión. Pasar a 50 apenas elevó el rendimiento estático y aumentó el tiempo medio de cada solicitud PHP. PHP-FPM limita los procesos hijos a cinco; con más solicitudes que workers, algunas esperan a que se libere un proceso. `phpinfo()` también transfiere más datos que `info.html`, lo que explica la mayor tasa en KB/s pese a tener menos peticiones/s.

En la práctica anterior, Apache con mod_php en este equipo midió aproximadamente 16.460 peticiones/s para el recurso estático y 10.367 peticiones/s para `phpinfo.php`, ambos con concurrencia 10 y 1.000 solicitudes. En esta prueba Nginx obtuvo 14.500 y 4.638 peticiones/s, respectivamente. Esta comparación es orientativa, no un benchmark controlado: los ficheros `info.html` no tenían el mismo tamaño entre prácticas y las mediciones se realizaron en momentos distintos. La diferencia de modelo sí quedó visible: Nginx sirvió el contenido estático directamente y delegó PHP a un pool FastCGI separado; Apache anterior ejecutó PHP mediante `mod_php` bajo `mpm_prefork`.

Se lanzaron además dos pruebas de concurrencia 10 en paralelo, una estática y otra PHP, con 1.000 solicitudes cada una y cero fallos; resultados en [ab_simultanea_estatica.txt](evidencias/ab_simultanea_estatica.txt) y [ab_simultanea_php.txt](evidencias/ab_simultanea_php.txt).

## 12. Conclusiones y referencias

Se instaló Nginx y se verificaron los bloques de servidor en el puerto 8080, la resolución local de nombres, contenido estático, el comportamiento de `autoindex`, un Alias externo, una redirección 301, un segundo virtual host, los registros, PHP-FPM y ApacheBench. Nginx mantuvo `autoindex` desactivado en la configuración final y `nginx -t` validó ambos sitios.

La práctica mostró que Nginx y Apache resuelven de modo distinto la concurrencia y el PHP: Nginx mantiene separado el servidor web y los workers FPM, mientras que la configuración Apache anterior integraba PHP mediante `mod_php`. El número de workers PHP y el tamaño de las respuestas influyen directamente en la comparación observada.

Referencias oficiales:

- [Documentación oficial de Nginx](https://nginx.org/en/docs/)
- [Directivas del módulo HTTP principal de Nginx](https://nginx.org/en/docs/http/ngx_http_core_module.html)
- [Procesamiento de solicitudes y selección de server blocks](https://nginx.org/en/docs/http/request_processing.html)
- [Módulo autoindex de Nginx](https://nginx.org/en/docs/http/ngx_http_autoindex_module.html)
- [Módulo FastCGI de Nginx](https://nginx.org/en/docs/http/ngx_http_fastcgi_module.html)
- [Manual oficial de PHP-FPM](https://www.php.net/manual/en/install.fpm.php)
- [Manual de ApacheBench](https://httpd.apache.org/docs/2.4/programs/ab.html)
