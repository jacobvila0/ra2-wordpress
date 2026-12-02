# INFORME RA3 — Administración de gestores de contenidos

**Proyecto:** PlasmaZone  
**Asignatura:** Implantación de Aplicaciones Web  
**Ciclo:** 2.º ASIX  
**Prácticas:** RA3 — Administración de gestores de contenidos (prácticas 1 a 5)  
**Entorno:** WordPress con Docker Compose en Kubuntu local  
**Rama de Git:** `ra3-admin`

---

## 1. Gestión de usuarios y perfiles

### 1.1. Preparación del entorno

Para esta práctica hemos utilizado la instalación de WordPress que ya teníamos funcionando en Docker.

Hemos creado la rama `ra3-admin` para separar el trabajo de administración del contenido realizado anteriormente.

También hemos incorporado WP-CLI mediante un servicio de Docker Compose y un script llamado `wp`. Esta herramienta nos permite administrar WordPress desde la terminal sin tener que hacerlo todo desde el navegador.

Comprobamos su funcionamiento con los comandos:

```bash
./wp core version
./wp user list
```

La versión de WordPress obtenida fue **7.1.4**.

### 1.2. Usuarios creados

Hemos creado diferentes usuarios para comprobar los permisos de los roles de WordPress.

| Usuario | Rol | Función |
|---|---|---|
| `jacoku-wp` | Administrador | Gestionar toda la web |
| `editor-plasmazone` | Editor | Usuario existente del proyecto |
| `coord.web` | Editor | Revisar y publicar contenidos |
| `profe.redes` | Autor | Crear y publicar entradas propias |
| `alumna.fct` | Colaborador | Redactar entradas para revisión |
| `familia.garcia` | Suscriptor | Acceder a su perfil |

Utilizamos el panel de administración y WP-CLI para crear las cuentas. Comprobamos que los usuarios tenían los roles correctos mediante:

```bash
./wp user list --fields=ID,user_login,roles
```

### 1.3. Pruebas de permisos

**Colaborador — `alumna.fct`**

Creamos una entrada llamada **«Mi primera semana en prácticas»**. El usuario podía redactarla, pero WordPress mostraba la opción «Enviar para revisión», en lugar de permitir la publicación directa.

**Editor — `coord.web`**

Accedimos con este usuario y publicamos la entrada que había creado `alumna.fct`. La entrada quedó publicada manteniendo como autora a la alumna. Esto demuestra que el Editor puede gestionar entradas de otros usuarios.

**Autor — `profe.redes`**

Creamos y publicamos la entrada **«La importancia de las redes informáticas»**. En el listado de entradas del Autor solo aparecían sus publicaciones, por lo que no disponía de la gestión de entradas ajenas que tiene el Editor.

**Suscriptor — `familia.garcia`**

Al iniciar sesión comprobamos que el menú de administración estaba muy limitado y permitía principalmente acceder al escritorio y modificar el perfil. No disponía de opciones para crear entradas ni gestionar plugins.

### 1.4. Creación de un rol personalizado

Creamos un rol llamado **Revisor**, partiendo de los permisos del Editor:

```bash
./wp role create revisor "Revisor" --clone=editor
```

Después retiramos las capacidades de eliminación de entradas y páginas, además de la gestión de categorías:

```bash
./wp cap remove revisor \
  delete_posts delete_others_posts \
  delete_published_posts delete_private_posts \
  delete_pages delete_others_pages \
  delete_published_pages delete_private_pages \
  manage_categories
```

También creamos el usuario `revisor.fp`, asociado al nuevo rol.

Para comprobar que no tenía permisos de borrado ejecutamos:

```bash
./wp cap list revisor | grep delete || echo "Sin capacidades de borrado"
```

El resultado fue:

```text
Sin capacidades de borrado
```

Esto confirma que retiramos las capacidades de eliminación del rol.

### 1.5. Seguridad del registro

Comprobamos las opciones de registro de usuarios mediante:

```bash
./wp option get users_can_register
./wp option get default_role
```

Los resultados fueron:

```text
0
subscriber
```

El valor `0` significa que el registro público está desactivado. Además, el rol predeterminado está configurado como Suscriptor, que tiene permisos limitados.

Estas configuraciones ayudan a evitar que los visitantes obtengan permisos elevados sin autorización.

---

## 2. Selección y administración de módulos

### 2.1. ¿Qué es un plugin?

Un plugin es un complemento que añade funcionalidades a WordPress sin necesidad de modificar directamente el código del sistema.

En PlasmaZone hemos utilizado plugins para gestionar formularios, avisos de cookies, seguridad y registros de actividad.

Consultamos los plugins mediante:

```bash
./wp plugin list
docker compose exec wordpress ls wp-content/plugins
```

Así verificamos tanto su estado dentro de WordPress como sus archivos en el contenedor.

### 2.2. R1 — Formulario que almacene mensajes

| Alternativa | Características |
|---|---|
| Contact Form 7 + Flamingo | Permite crear formularios y guardar los mensajes recibidos en WordPress |
| WPForms Lite | Permite crear formularios mediante una interfaz visual; el almacenamiento de entradas depende de sus funciones y versión |

**Elección: Contact Form 7 + Flamingo.**

Elegimos esta combinación porque Contact Form 7 ya estaba instalado y utilizado en la página Contacto de PlasmaZone. Solo necesitábamos añadir Flamingo para almacenar los mensajes.

Instalamos Flamingo con:

```bash
./wp plugin install flamingo --activate
```

Después modificamos el formulario y añadimos el campo obligatorio `ciclo`, con las opciones ASIR, DAW y SMR.

En la configuración adicional añadimos:

```text
skip_mail: on
```

Esta opción evita que Contact Form 7 intente enviar correos, ya que en esta práctica no hemos configurado un servidor SMTP.

Realizamos una prueba desde la página Contacto y comprobamos el almacenamiento del mensaje en **Flamingo → Mensajes entrantes**.

### 2.3. R2 — Aviso y consentimiento de cookies

Comparamos diferentes plugins utilizando:

```bash
./wp plugin search cookie --fields=name,slug,active_installs,rating,last_updated --per-page=6
```

Los resultados principales fueron:

| Plugin | Instalaciones activas | Valoración | Última actualización |
|---|---:|---:|---|
| Complianz | 1.000.000 | 94/100 | 04/11/2026 |
| CookieYes | 1.000.000 | 96/100 | 27/10/2026 |

**Elección: Complianz.**

Los dos plugins tenían una cantidad elevada de instalaciones, buenas valoraciones y actualizaciones recientes.

Elegimos Complianz porque dispone de un asistente que facilita la configuración del consentimiento de cookies y las opciones de privacidad.

Lo instalamos y configuramos para PlasmaZone, teniendo en cuenta la normativa europea de protección de datos.

Para comprobar su funcionamiento se debe verificar que el banner aparece a los visitantes nuevos, que permite aceptar o rechazar el consentimiento de forma equivalente y que ofrece acceso a la información sobre cookies.

La instalación del plugin, por sí sola, no garantiza el cumplimiento legal: también es necesario configurar correctamente las cookies y servicios que utiliza la web.

En el inventario de la práctica 5, el plugin de consentimiento que figuraba instalado y activo era CookieYes (`cookie-law-info`). Por tanto, la elección inicial de Complianz no coincide con el estado registrado el 2 de diciembre. No se ha documentado el cambio entre ambas configuraciones.

### 2.4. R3 — Registro de actividad

| Alternativa | Características |
|---|---|
| Simple History | Permite consultar un historial de acciones realizadas en WordPress |
| WP Activity Log | Ofrece un registro de actividad más detallado y diferentes opciones de seguimiento |

**Elección: Simple History.**

Elegimos Simple History porque cubre las necesidades básicas de la práctica y permite consultar actividades como los accesos de usuarios y los cambios realizados en el sitio.

Instalamos el plugin con:

```bash
./wp plugin install simple-history --activate
```

Después accedimos al historial de actividad desde el panel de WordPress para consultar los registros.

### 2.5. Limpieza de plugins

Al revisar los plugins instalados, encontramos que Akismet y Hello Dolly estaban inactivos y no se utilizaban en PlasmaZone.

Para mantener la instalación más limpia, ejecutamos:

```bash
./wp plugin delete akismet hello
```

Mantener únicamente los plugins necesarios ayuda a reducir el mantenimiento y los componentes innecesarios de la aplicación.


### 2.6. Conclusiones de la práctica 1

Durante esta práctica hemos aprendido a gestionar usuarios, roles y permisos de WordPress, tanto desde el panel de administración como mediante WP-CLI.

También hemos creado un rol personalizado con permisos específicos y comprobado las diferencias entre Administrador, Editor, Autor, Colaborador y Suscriptor.

Por último, hemos seleccionado e instalado plugins para ampliar las funcionalidades de PlasmaZone: almacenamiento de formularios, consentimiento de cookies y registro de actividad.

La práctica nos ha ayudado a entender la importancia de aplicar permisos adecuados, mantener los plugins actualizados y utilizar únicamente los complementos necesarios.


---

## 3. Práctica 2 — Copias de seguridad automatizadas

### 3.1. Objetivo

El objetivo de esta práctica ha sido aprender a realizar copias de seguridad de WordPress y MariaDB, automatizarlas y comprobar que permiten recuperar información eliminada.

Hemos trabajado con nuestro proyecto PlasmaZone, instalado con Docker Compose en Kubuntu.

### 3.2. Copia de los volúmenes Docker

Primero identificamos los volúmenes:

- `ra2-wordpress_db_data`: datos de MariaDB.
- `ra2-wordpress_wp_data`: archivos de WordPress.

Realizamos una copia manual del volumen de WordPress utilizando un contenedor Alpine.

El archivo generado fue `volumen_wp_data.tar.gz`, con un tamaño aproximado de 68 MB.

Comprobamos que el archivo comprimido no tenía errores con `gzip -t`.

### 3.3. Copia de la base de datos

Utilizamos `mariadb-dump` para exportar la base de datos de WordPress y comprimimos el resultado con gzip.

El archivo `prueba.sql.gz` ocupaba aproximadamente 283 KB.

Comprobamos el contenido del SQL y verificamos que incluía 18 tablas, correspondientes a WordPress y sus plugins.

### 3.4. Automatización mediante backup.sh

Creamos el script `scripts/backup.sh` para realizar las copias mediante una sola orden:

`./scripts/backup.sh`

El script realiza las siguientes tareas:

1. Comprueba que MariaDB y WordPress están funcionando.
2. Exporta la base de datos a un archivo `.sql.gz`.
3. Comprime la carpeta `wp-content` en un archivo `.tar.gz`.
4. Comprueba la integridad de ambos archivos.
5. Conserva como máximo las siete últimas copias de cada tipo.

Durante las pruebas apareció una vez el error `file changed as we read it`, porque algún archivo cambió mientras tar lo comprimía.

Al repetir la operación, la copia terminó correctamente.

### 3.5. Prueba de restauración

Creamos el script `scripts/restore.sh` para recuperar la base de datos y los archivos de WordPress.

Para comprobar su funcionamiento realizamos una prueba de pérdida de información controlada.

**Copia utilizada:** `20261117-163120`

**Archivos de la copia:**

- `db_20261117-163120.sql.gz` — 291 KB.
- `wp-content_20261117-163120.tar.gz` — 47 MB.

Primero creamos la entrada `Prueba restauracion RA3`, con ID 98.

Después realizamos una copia de seguridad que incluía esta entrada y el plugin Flamingo.

A continuación, eliminamos la entrada y el plugin mediante:

`./wp post delete 98 --force`

`./wp plugin delete flamingo`

Finalmente ejecutamos:

`./scripts/restore.sh 20261117-163120`

Confirmamos la restauración escribiendo `SI`.

**Resultados obtenidos:**

- La base de datos se restauró sin errores.
- Los archivos de `wp-content` se recuperaron.
- WordPress y Nginx volvieron a iniciarse.
- La entrada ID 98 apareció nuevamente con su título original.
- El plugin Flamingo volvió a aparecer instalado y activo, en su versión 2.6.4.

Por tanto, comprobamos que los archivos de copia permiten recuperar el contenido eliminado en esta prueba.

### 3.6. Programación automática con cron

Configuramos cron para ejecutar `backup.sh` los martes y miércoles a las 13:30.

La tarea guarda la salida del script en `backups/backup.log`.

Comprobamos que el servicio cron estaba activo y que la tarea había quedado registrada.

La ejecución automática requiere que Kubuntu esté encendido y que Docker y los contenedores necesarios estén disponibles.

### 3.7. Seguridad de las copias

Las copias de seguridad se guardan en la carpeta `backups/`.

Esta carpeta está excluida del repositorio mediante `.gitignore`, ya que las copias pueden contener datos privados de WordPress.

En GitHub se guardarán los scripts de copia y restauración, pero no los archivos de datos.

### 3.8. Conclusión

En esta práctica hemos aprendido a copiar volúmenes Docker, exportar bases de datos, crear scripts Bash y automatizar tareas con cron.

La parte más importante ha sido realizar una restauración real, porque hemos demostrado que podemos recuperar una entrada y un plugin después de eliminarlos.


---

## 4. Práctica 3 — Importación y exportación de contenidos

### 4.1. Objetivo

El objetivo de esta práctica ha sido aprender a importar y exportar
contenidos y usuarios de WordPress utilizando diferentes formatos:
WXR (XML), CSV, JSON y SQL.

Hemos trabajado con PlasmaZone, nuestro WordPress instalado
mediante Docker Compose en Kubuntu.

### 4.2. Exportación en formato WXR

Exportamos el contenido de WordPress desde Herramientas → Exportar
y también desde WP-CLI con el comando:

./wp export --stdout > exportaciones/sitio_20261124.xml

El archivo XML generado contenía 45 elementos de diferentes tipos,
incluyendo entradas, páginas, archivos adjuntos y otros contenidos.

El formato WXR permite trasladar contenidos entre instalaciones
de WordPress sin copiar toda la base de datos.

### 4.3. Importación de contenidos WXR

Instalamos el plugin oficial WordPress Importer y ejecutamos:

./wp import /datos/contenidos_asir.xml --authors=create

La importación se realizó correctamente y añadió:

- 6 entradas nuevas, con los ID del 101 al 106.
- 2 páginas: "Horario del ciclo" y "Normas del aula técnica".
- Las categorías Noticias, Eventos y Prácticas.
- Los autores asociados a las publicaciones.

Comprobamos los resultados mediante WP-CLI.

### 4.4. Importación de usuarios desde CSV

Utilizamos el archivo datos/usuarios.csv proporcionado
por el profesorado.

Ejecutamos:

./wp user import-csv /datos/usuarios.csv

El resultado fue:

- 8 registros procesados.
- 3 usuarios creados.
- 5 usuarios actualizados.

Después de la importación, WordPress tenía 11 usuarios.

Este formato permite administrar usuarios mediante
archivos estructurados en filas y columnas.

### 4.5. Exportación a CSV y JSON

Exportamos las entradas de WordPress mediante WP-CLI:

./wp post list --post_type=post \
  --fields=ID,post_title,post_date,post_status \
  --format=csv > exportaciones/entradas.csv

El archivo contenía 13 entradas.

También exportamos los usuarios:

./wp user list --fields=user_login,user_email,roles \
  --format=json > exportaciones/usuarios.json

El archivo JSON contenía 11 usuarios y fue validado
correctamente mediante python3 -m json.tool.

CSV es adecuado para listados y hojas de cálculo,
mientras que JSON permite representar datos estructurados.

### 4.6. Consultas mediante la API REST

Consultamos las tres últimas entradas públicas de WordPress:

curl -s "http://localhost:8080/wp-json/wp/v2/posts?per_page=3&_fields=id,title,link"

La API devolvió correctamente las entradas con ID 98, 84 y 82.

También consultamos los usuarios públicos:

curl -s "http://localhost:8080/wp-json/wp/v2/users?_fields=id,name"

La respuesta mostró cinco autores públicos.

Comprobamos que la API REST permite consultar información
de WordPress utilizando peticiones HTTP y respuestas JSON.

### 4.7. Exportación de una tabla SQL

Exportamos la tabla wp_users de MariaDB mediante mariadb-dump.

El archivo generado fue exportaciones/wp_users.sql,
con un tamaño aproximado de 4,6 KB.

Comprobamos que contenía una tabla y hashes de contraseñas.

Aunque los hashes no son contraseñas en texto plano,
pueden ser objeto de ataques si se filtran.

Por seguridad, la carpeta exportaciones/ está excluida
de Git mediante .gitignore.

### 4.8. Conclusión

Durante esta práctica hemos aprendido a utilizar cuatro
formatos diferentes para intercambiar información:

- WXR: importar y exportar contenido de WordPress.
- CSV: importar usuarios y exportar listados.
- JSON: intercambiar información mediante la API REST.
- SQL: exportar tablas y bases de datos.

También hemos comprendido la importancia de proteger
los archivos exportados, especialmente cuando contienen
datos de usuarios o hashes de contraseñas.

El intercambio cooperativo con otro compañero era opcional
y no se realizó.
---

## 5. Práctica 4 — Plantillas y temas

### 5.1. Elementos del diseño de WordPress

En esta práctica hemos trabajado con los temas de WordPress y hemos estudiado cómo se organiza el diseño de un sitio.

| Elemento | Función | Ejemplo |
|---|---|---|
| Tema | Define el diseño general del sitio | Astra, Twenty Twenty-Five |
| Plantilla | Define cómo se muestra un tipo de contenido | Entrada individual, página, archivo o 404 |
| Parte de plantilla | Elemento reutilizable en distintas plantillas | Cabecera y pie |
| Patrón | Conjunto de bloques prediseñado | Sección de llamada a la acción |
| Estilos | Configuración global de colores, tipografías y espaciados | Paleta de colores de `theme.json` |

Los temas de bloques permiten editar las plantillas desde Apariencia → Editor. En cambio, los temas clásicos utilizan principalmente plantillas PHP y el Personalizador.

### 5.2. Creación de un tema hijo

Creamos un tema hijo de Twenty Twenty-Five mediante WP-CLI:

```bash
./wp scaffold child-theme iaw-hijo --parent_theme=twentytwentyfive --theme_name="IAW Hijo" --activate
```

El tema `iaw-hijo`, versión 0.1.0, utiliza Twenty Twenty-Five como tema padre. La orden crea los archivos `style.css` y `functions.php`. La cabecera `Template: twentytwentyfive` permite que WordPress identifique el tema padre.

Copiamos el archivo `theme.json` proporcionado por el profesorado al repositorio y después al contenedor:

```bash
mkdir -p temas/iaw-hijo
cp recursos-ra3/theme.json temas/iaw-hijo/theme.json
docker compose cp temas/iaw-hijo/theme.json wordpress:/var/www/html/wp-content/themes/iaw-hijo/theme.json
```

El archivo cambia los colores globales del tema: fondo gris claro (`#F4F7FA`), texto y títulos azul marino (`#21295C`) y enlaces azules. Comprobamos visualmente que estos estilos se aplicaban.

El tema hijo permite personalizar el diseño sin modificar directamente los archivos del tema padre. Así evitamos que una actualización del padre sobrescriba nuestras personalizaciones.

Guardamos el archivo `temas/iaw-hijo/theme.json` en Git mediante el commit `e69e5b4` — `RA3: tema hijo y configuracion de estilos`.

### 5.3. Plantillas, partes de plantilla y almacenamiento

La práctica propone editar la plantilla de entradas individuales para mostrar el autor y las categorías, modificar el pie y crear una plantilla personalizada llamada «Página informativa» para la página «Horario del ciclo».

Las modificaciones efectuadas mediante el Editor del sitio se guardan normalmente en la base de datos como contenidos de tipo `wp_template` y `wp_template_part`. Los archivos originales del tema no tienen por qué modificarse. Se pueden consultar mediante:

```bash
./wp post list --post_type=wp_template,wp_template_part --fields=ID,post_name,post_type,post_modified
docker compose exec wordpress ls wp-content/themes/iaw-hijo
```

Por tanto, el volcado SQL permite conservar las plantillas editadas desde el panel, mientras que los archivos del tema se incluyen en las copias de `wp-content`.

La edición y asignación de todas las plantillas solicitadas no se ha verificado. Hemos conservado el tema hijo instalado, pero volvimos a activar Astra para recuperar el diseño original de PlasmaZone:

```bash
./wp theme activate astra
```

No eliminamos el tema hijo ni restauramos la base de datos para recuperar el aspecto anterior.

---

## 6. Práctica 4 — Sindicación de contenidos

### 6.1. Diferencias entre RSS y Atom

La sindicación permite publicar contenidos en un formato estándar para que otros sitios y lectores puedan consultarlos sin visitar directamente la página original. WordPress genera canales de forma automática.

| Característica | RSS 2.0 | Atom 1.0 |
|---|---|---|
| Elemento raíz | `<rss>` con `<channel>` | `<feed>` |
| Cada entrada | `<item>` | `<entry>` |
| Fecha | `<pubDate>` (RFC 822) | `<updated>` y `<published>` (ISO 8601) |
| Identificador | `<guid>` (opcional) | `<id>` (obligatorio) |
| Estándar | Especificación RSS de Harvard | RFC 4287 del IETF |

### 6.2. Canales de WordPress

En PlasmaZone, las rutas previstas para consultar los canales son:

| Canal | URL local | Comprobación |
|---|---|---|
| RSS general | `http://localhost:8080/feed/` | HTTP 200, comprobado el 2/12/2026 |
| Atom | `http://localhost:8080/feed/atom/` | Sin verificación específica |
| RSS de Eventos | `http://localhost:8080/category/eventos/feed/` | Sin verificación específica |
| RSS de comentarios | `http://localhost:8080/comments/feed/` | Sin verificación específica |

La comprobación del canal general se realizó durante las pruebas posteriores a la actualización de WordPress. Una respuesta HTTP 200 demuestra que la ruta responde, pero no sustituye la validación del contenido XML.

Para comparar los canales y obtener ejemplos reales de sus elementos se pueden utilizar estas órdenes:

```bash
curl -s http://localhost:8080/feed/ | head -25
curl -s http://localhost:8080/feed/atom/ | head -15
curl -s http://localhost:8080/category/eventos/feed/ | grep '<title>'
curl -s http://localhost:8080/comments/feed/ | grep -c '<item>'
curl -s http://localhost:8080/feed/ | grep -m1 '<pubDate>'
curl -s http://localhost:8080/feed/atom/ | grep -m1 '<updated>'
```

### 6.3. Configuración y validación del canal

La configuración solicitada consiste en mostrar un máximo de cinco entradas y publicar únicamente sus extractos. Esto permite que los lectores conozcan las novedades y visiten PlasmaZone para leer las entradas completas.

Las órdenes para consultar la configuración son:

```bash
./wp option get posts_per_rss
./wp option get rss_use_excerpt
curl -s http://localhost:8080/feed/ | grep -c '<item>'
curl -s http://localhost:8080/feed/ | grep -c 'content:encoded'
```

Los valores esperados con dicha configuración son 5, 1, 5 y 0, respectivamente, si existen al menos cinco entradas publicadas.

Para validar el canal local se puede guardar su XML y utilizar la opción de entrada directa del validador W3C (`https://validator.w3.org/feed/`).

### 6.4. Productor y consumidor de canales

Como productor, WordPress genera sus propios canales. Se pueden añadir enlaces relativos como `/feed/` y `/category/eventos/feed/` para facilitar las suscripciones.

Como consumidor, WordPress permite incorporar contenidos externos mediante el bloque RSS. El canal de noticias de WordPress.org (`https://wordpress.org/news/feed/`) es un ejemplo de fuente externa.

No se ha comprobado la configuración de cinco extractos, la validación del XML, la incorporación de iconos y enlaces de suscripción ni la creación de la página con bloques RSS externos. Por tanto, estos apartados describen el procedimiento y no se presentan como pruebas realizadas.

---

## 7. Práctica 5 — Actualizaciones controladas

### 7.1. Objetivo e inventario de versiones

El objetivo es actualizar WordPress y su entorno de forma controlada, comprobando cada cambio y disponiendo de una copia de seguridad para volver atrás si aparece algún problema.

Primero realizamos un inventario de las versiones mediante:

```bash
docker compose images
docker compose exec wordpress php -v | head -1
./wp core version --extra
./wp core check-update
./wp plugin list --fields=name,version,update,update_version
./wp theme list --fields=name,version,update
```

**Versiones antes y después de las actualizaciones del 2 de diciembre de 2026:**

| Componente | Versión antes | Versión después | Resultado |
|---|---|---|---|
| PHP | 8.3.35 | 8.4.28 | Actualizado |
| WordPress | 7.1.4 | 7.1.5 | Actualización menor |
| Revisión de BD de WordPress | 61833 | 61833 | Ya estaba al día |
| Imagen WordPress | `7.1-php8.3-fpm` | `7.1-php8.4-fpm` | Actualizada |
| Imagen WP-CLI | `cli-php8.3` | `cli-php8.4` | Actualizada |
| MariaDB | `11` | `11` | Sin cambios |
| Nginx | `stable` | `stable` (1.30.6 observada en el log) | Sin cambio de imagen |

**Plugins:**

| Plugin | Versión antes | Versión después | Resultado |
|---|---|---|---|
| Contact Form 7 | 6.2.5 | 6.2.6 | Actualizado |
| CookieYes (`cookie-law-info`) | 3.5.9 | 3.5.10 | Actualizado |
| Flamingo | 2.6.4 | 2.6.4 | Sin actualización |
| Limit Login Attempts Reloaded | 3.4.4 | 3.4.10 | Actualizado |
| Simple History | 5.36.0 | 5.37.1 | Actualizado |
| Spectra Blocks | 1.0.15 | 1.0.16 | Actualizado |
| WordPress Importer | 0.9.7 | 0.9.7 | Sin actualización |

**Temas:**

| Tema | Versión antes | Actuación |
|---|---|---|
| Astra | 4.14.2 | Actualización disponible en el inventario; no ejecutada |
| IAW Hijo | 0.1.0 | Sin actualización |
| Twenty Twenty-Five | 1.5 | Sin actualización |
| Twenty Twenty-Four | 1.6 | Sin actualización |
| Twenty Twenty-Three | 1.7 | Sin actualización |

No hemos actualizado los temas durante este procedimiento. Se ha conservado Astra como diseño del sitio y el tema hijo como resultado de la práctica anterior.

### 7.2. Copia de seguridad y rama de actualización

Antes de realizar cambios ejecutamos:

```bash
./scripts/backup.sh
git status --short
git switch -c ra3-actualizacion
```

La copia terminó correctamente. Su identificador es `20261202-171058`.

| Archivo | Tamaño |
|---|---:|
| `backups/db_20261202-171058.sql.gz` | 289 KB |
| `backups/wp-content_20261202-171058.tar.gz` | 45 MB |

Git no mostraba cambios pendientes y se creó la rama `ra3-actualizacion`. De este modo, separamos la actualización del trabajo anterior y contamos con una copia realizada el mismo día.

### 7.3. Actualización de plugins

Contact Form 7 ya estaba en la versión 6.2.5 y tenía disponible la 6.2.6. No fue necesario instalar una versión más antigua para realizar la prueba.

Primero simulamos las actualizaciones y después las aplicamos:

```bash
./wp plugin list --name=contact-form-7 --fields=name,version,update_version
./wp plugin update --all --dry-run
./wp plugin update --all
./wp plugin list --fields=name,version,update,update_version
```

La simulación mostró cinco plugins con actualizaciones disponibles. El resultado final fue:

```text
Success: Updated 5 of 5 plugins.
```

Todos los plugins mostraban `update: none` tras la operación.

### 7.4. Actualización de PHP

Modificamos únicamente dos líneas del archivo `docker-compose.yml`:

```diff
-    image: wordpress:7.1-php8.3-fpm
+    image: wordpress:7.1-php8.4-fpm

-    image: wordpress:cli-php8.3
+    image: wordpress:cli-php8.4
```

Comprobamos la configuración y descargamos las nuevas imágenes:

```bash
git diff docker-compose.yml
docker compose config -q
docker compose pull wordpress wpcli
docker compose up -d
docker compose exec wordpress php -v | head -1
./wp core version
docker compose ps
```

PHP pasó a la versión 8.4.28. Los servicios `db`, `nginx` y `wordpress` estaban en funcionamiento.

WordPress seguía en la versión 7.1.4 porque sus archivos ya estaban instalados en el volumen persistente `wp_data`. Cambiar la imagen de PHP no sustituye automáticamente la instalación existente de WordPress.

No se eliminaron los volúmenes durante la actualización.

### 7.5. Actualización del núcleo de WordPress

Consultamos la actualización disponible y ejecutamos:

```bash
./wp core check-update
./wp core update --minor
./wp core update-db
./wp core verify-checksums
./wp core version
```

WordPress se actualizó de 7.1.4 a 7.1.5. La base de datos ya estaba en la revisión 61833, por lo que no necesitó cambios adicionales.

La opción `--minor` limita la actualización a versiones menores. La orden `verify-checksums` compara los archivos del núcleo con las sumas oficiales para comprobar su integridad.

Obtuvimos el resultado:

```text
Success: WordPress installation verifies against checksums.
Warning: File should not exist: wp-config-docker.php
```

Durante la actualización apareció un aviso indicando que no se podían recuperar las sumas de comprobación para la limpieza de archivos antiguos. La verificación posterior sí se completó correctamente. El archivo adicional `wp-config-docker.php` pertenece a la configuración de la imagen Docker y no al conjunto de archivos del núcleo oficial; no lo eliminamos.

### 7.6. Verificación y fusión de la rama

Comprobamos el estado del servidor mediante:

```bash
tail -30 logs/error.log
for ruta in / /wp-login.php /feed/; do
    echo "$ruta"
    curl -s -o /dev/null -w "%{http_code}\n" "http://localhost:8080$ruta"
done
```

| Ruta | Resultado |
|---|---|
| `/` | 200 OK |
| `/wp-login.php` | 200 OK |
| `/feed/` | 200 OK |

También accedimos al panel de administración para consultar Simple History. En `error.log` observamos mensajes de inicio de Nginx y un aviso de almacenamiento temporal de una respuesta FastCGI en disco, sin errores críticos en las últimas 30 líneas revisadas.

La prueba de envío del formulario de Contacto y su almacenamiento en Flamingo se realizó en la práctica 1, pero no consta una nueva prueba completa posterior a estas actualizaciones. Tampoco se ha verificado por separado el contenido de una entrada individual en esta fase.

Guardamos los cambios de configuración y los fusionamos con la rama principal del bloque:

```bash
git add docker-compose.yml
git commit -m "RA3: PHP 8.4 y actualizaciones"
git switch ra3-admin
git merge ra3-actualizacion
git push origin ra3-admin
```

El commit obtenido fue `cfd2af7`. La fusión fue de tipo fast-forward, sin conflictos. El push terminó correctamente y `git status --short` no mostraba cambios pendientes en ese momento.

### 7.7. Procedimiento de vuelta atrás

Si una actualización de PHP provoca problemas, se puede recuperar la configuración anterior del Compose desde Git y recrear los contenedores sin borrar los volúmenes.

Si se han modificado los archivos de WordPress o la base de datos, la copia utilizada para recuperar el estado anterior sería `20261202-171058`:

```bash
./scripts/restore.sh 20261202-171058
```

Git permite recuperar la configuración versionada, mientras que el script de restauración permite recuperar la base de datos y `wp-content`. El núcleo de WordPress no está incluido en la copia de `wp-content`, por lo que, si se necesitara volver a una versión anterior del núcleo, habría que recuperar también sus archivos o reinstalar expresamente esa versión.

No fue necesario realizar una restauración durante esta actualización.

---

## 8. Práctica 5 — Informes de acceso

### 8.1. Generación de tráfico

Generamos 30 peticiones a diferentes identificadores de entradas y una petición a una página inexistente:

```bash
for i in $(seq 1 30); do curl -s -o /dev/null "http://localhost:8080/?p=$i"; done
curl -s -o /dev/null http://localhost:8080/no-existe
tail -5 logs/access.log
```

Comprobamos que Nginx registraba las peticiones y que `/no-existe` devolvía un código 404. Algunas peticiones a entradas produjeron redirecciones 301.

Las pruebas se realizaron desde el equipo local. No realizamos la visita desde el ordenador de otro compañero ni los tres intentos fallidos de inicio de sesión solicitados para esa prueba.

### 8.2. Formato de los registros de Nginx

Consultamos la definición del formato `main`:

```bash
docker compose exec nginx grep -A3 log_format /etc/nginx/nginx.conf
```

El resultado fue:

```nginx
log_format main '$remote_addr - $remote_user [$time_local] "$request" '
                '$status $body_bytes_sent "$http_referer" '
                '"$http_user_agent" "$http_x_forwarded_for"';
```

Analizamos una línea real de `logs/access.log`:

```text
192.168.65.1 - - [02/Dec/2026:16:23:44 +0000] "GET /no-existe HTTP/1.1" 404 542796 "-" "curl/8.18.0" "-"
```

| Campo | Valor | Significado |
|---|---|---|
| `$remote_addr` | `192.168.65.1` | IP observada por Nginx |
| `$time_local` | `02/Dec/2026:16:23:44 +0000` | Fecha y hora UTC |
| `$request` | `GET /no-existe HTTP/1.1` | Método, URL y protocolo |
| `$status` | `404` | Recurso no encontrado |
| `$body_bytes_sent` | `542796` | Bytes del cuerpo de la respuesta |
| `$http_referer` | `-` | Sin página de procedencia registrada |
| `$http_user_agent` | `curl/8.18.0` | Programa que realiza la petición |
| `$http_x_forwarded_for` | `-` | No hay una IP reenviada registrada |

La IP que observa Nginx corresponde al acceso a través de la red del entorno Docker. Por ello, una única IP registrada no demuestra que exista un único usuario real.

### 8.3. Script de informe de accesos

Creamos `scripts/informe-accesos.sh` siguiendo el script proporcionado por el profesorado. Le dimos permisos de ejecución y lo ejecutamos:

```bash
chmod +x scripts/informe-accesos.sh
./scripts/informe-accesos.sh
```

El script comprueba que existe el registro, crea la carpeta `informes/`, cuenta las peticiones e IP distintas, agrupa códigos HTTP y URL con `awk`, `sort` y `uniq`, y cuenta las peticiones POST a `/wp-login.php`.

Finalmente utiliza la imagen `allinurl/goaccess` con el formato `COMBINED`, monta `logs/` en modo de solo lectura y genera un informe HTML en `informes/`. El contenedor se elimina al terminar gracias a `--rm`.

**Resultados obtenidos el 2 de diciembre de 2026:**

| Indicador | Resultado |
|---|---:|
| Peticiones registradas | 1.763 |
| IP distintas | 1 |
| Peticiones POST a `/wp-login.php` | 15 |
| IP con más peticiones de inicio de sesión | `192.168.65.1` (15) |

Las 15 peticiones POST son solicitudes al formulario de acceso; no equivalen a 15 intentos fallidos. Los registros de acceso revisados incluían respuestas 302, compatibles con redirecciones después de iniciar sesión correctamente.

### 8.4. Códigos de respuesta

| Código HTTP | Peticiones | Significado |
|---|---:|---|
| 200 | 1.001 | Petición correcta |
| 304 | 625 | Recurso no modificado; se puede utilizar la caché |
| 403 | 60 | Acceso prohibido |
| 302 | 41 | Redirección temporal |
| 404 | 21 | Recurso no encontrado |
| 301 | 10 | Redirección permanente |
| 499 | 5 | Conexión cerrada por el cliente antes de completar la respuesta |
| **Total** | **1.763** | |

La mayoría de peticiones corresponden a respuestas 200 y 304. Ambas suman 1.626 peticiones, aproximadamente el 92,2 % del total. No se encontraron códigos 5xx en el recuento obtenido.

### 8.5. URL más solicitadas

| URL | Peticiones |
|---|---:|
| `/wp-admin/admin-ajax.php` | 225 |
| `/` | 26 |
| `/wp-json/spectra-blocks/v1/style-guide/config?_locale=user` | 22 |
| `/wp-json/spectra-blocks/v1/style-guide/compute?_locale=user` | 22 |
| `/wp-login.php` | 16 |
| `/wp-json/wp/v2/users/me?context=edit&_locale=user` | 15 |
| `/wp-admin/about.php` | 15 |
| `/wp-json/complianz/v1/fields/set?_locale=user` | 14 |
| `/wp-admin/` | 12 |
| `/wp-json/spectra-blocks/v1/global-styles/custom-vars?_locale=user` | 11 |

La URL más solicitada fue `/wp-admin/admin-ajax.php`, utilizada por WordPress y sus plugins para realizar peticiones en segundo plano. También se observan consultas a la API REST y al panel de administración, lo que es coherente con el uso del sitio durante las prácticas.

### 8.6. Informe HTML con GoAccess

El archivo generado fue:

`informes/accesos_20261202-1727.html`

Tiene un tamaño aproximado de 2 MB. Lo abrimos con:

```bash
xdg-open "$(ls -t informes/accesos_*.html | head -1)"
```

En el informe HTML comprobamos los siguientes resultados:

| Indicador de GoAccess | Resultado |
|---|---|
| Periodo analizado | 11/11/2026 – 02/12/2026 |
| Peticiones totales | 1.763 |
| Peticiones válidas | 1.763 |
| Peticiones no procesadas | 0 |
| Visitantes únicos según GoAccess | 9 |
| URL solicitadas distintas | 648 |
| Recursos no encontrados distintos | 21 |
| Datos transferidos | 240,37 MiB |

Los visitantes únicos de GoAccess se calculan teniendo en cuenta la IP, la fecha y el agente de usuario. Por eso aparecen nueve visitantes únicos según el analizador, aunque el script únicamente detecta una IP diferente. No significa que hayan visitado el sitio nueve personas distintas.

Comprobamos que `informes/` ya estaba incluida en `.gitignore`. No se deben subir a GitHub los archivos HTML generados ni los registros originales.

### 8.7. Auditoría con Simple History

Accedimos al registro de eventos de Simple History desde el panel de WordPress. Comprobamos que el plugin había registrado las cinco actualizaciones de plugins y la actualización del núcleo de WordPress, identificando WP-CLI como origen de los cambios.

| Hora local del 2/12/2026 | Elemento actualizado | Versión anterior | Versión nueva |
|---|---|---|---|
| 17:13 | Contact Form 7 | 6.2.5 | 6.2.6 |
| 17:13 | CookieYes | 3.5.9 | 3.5.10 |
| 17:13 | Limit Login Attempts Reloaded | 3.4.4 | 3.4.10 |
| 17:13 | Simple History | 5.36.0 | 5.37.1 |
| 17:13 | Spectra Blocks | 1.0.15 | 1.0.16 |
| 17:19 | WordPress | 7.1.4 | 7.1.5 |

En la captura se observan 11 eventos durante el día, 99 en los últimos 30 días y 125 eventos almacenados en la base de datos. El historial también recoge cambios de tema.

No se realizó la prueba de inicios de sesión fallidos de un compañero, por lo que no se incluyen eventos de esa prueba.

### 8.8. Comparación de los registros

| Característica | Nginx / GoAccess | Simple History |
|---|---|---|
| Dirección IP | IP observada por el servidor | Según el evento registrado |
| URL solicitada y método HTTP | Sí | No es su función principal |
| Código de respuesta HTTP | Sí | No |
| Usuario de WordPress | No directamente | Sí, cuando se identifica |
| Actualización de plugins y núcleo | No directamente | Sí, con las versiones registradas |
| Cambios en contenidos y configuración | No directamente | Sí, según el evento |

Nginx permite conocer qué IP solicitó una URL y qué respuesta obtuvo. Simple History permite saber qué usuario o herramienta realizó una acción dentro de WordPress y qué cambió. Ambos registros se complementan para realizar una auditoría más completa.

---

## 9. Conclusiones y cierre del RA3

Durante el bloque hemos administrado PlasmaZone desde el panel de WordPress y mediante WP-CLI. Hemos gestionado usuarios y permisos, seleccionado plugins, realizado copias de seguridad y comprobado una restauración, importado y exportado información en diferentes formatos y creado un tema hijo.

También hemos actualizado PHP, cinco plugins y el núcleo de WordPress de forma controlada, utilizando una copia de seguridad y una rama de Git. Finalmente hemos analizado los registros de Nginx mediante un script Bash y GoAccess, y hemos comprobado las actualizaciones en Simple History.

La parte más importante ha sido comprender que Git guarda la configuración y los scripts, mientras que los volúmenes y sus copias contienen la información persistente de la aplicación.

**Commits del bloque ya publicados en `ra3-admin`:**

| Commit | Descripción |
|---|---|
| `c8b6a9f` | RA3: WP-CLI, usuarios y módulos |
| `de359ec` | RA3: script de copias y restauración |
| `6effeb7` | RA3: importacion y exportacion WXR CSV JSON SQL |
| `e69e5b4` | RA3: tema hijo y configuracion de estilos |
| `cfd2af7` | RA3: PHP 8.4 y actualizaciones |

Repositorio: <https://github.com/jacobvila0/ra2-wordpress>.

Para el cierre del bloque queda guardar este informe y el script `scripts/informe-accesos.sh` en Git, subirlos a `ra3-admin` y crear una pull request hacia `main` con el título «RA3 · Administración del gestor de contenidos», incluyendo el enlace al informe.

Se mantendrá el stack disponible para su revisión. Las carpetas `backups/`, `logs/`, `informes/` y `exportaciones/` deben permanecer excluidas del repositorio.

Las pruebas no realizadas o no verificadas se han indicado en sus apartados correspondientes, especialmente las de plantillas y sindicación de la práctica 4, la prueba de acceso desde otro equipo y la nueva comprobación del formulario de contacto después de actualizar.
