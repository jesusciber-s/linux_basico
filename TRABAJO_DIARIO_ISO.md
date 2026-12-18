# Trabajo diario ISO (8g y 8h)

## 1. Instalación de Debian

1. Procede a la instalación de Debian gráfico. Le vamos a llamar Debian-Hanoi.
2. Crea los usuarios: usuario (usuario) y root (peque).
3. Debe existir al menos tres particiones: `/`, `/home` y Swap o intercambio.

![Particionado de discos](img/1.3.png)

4. Instala el servidor ssh. ¿Sabes para qué se utiliza?

   Se usa para conectarse de forma remota a otro equipo/host.

5. ¿Cuántos usuarios se crean en la instalación? ¿Cuáles?

   Se crean dos usuarios, el root y el usuario normal.

7. Cambia el nombre del host por TuNombre.

   Se puede usar `sudo nano /etc/hostname` o `sudo hostnamectl set-hostname TuNombre`.

---

## 2. Acceso remoto

1. Desde tu host (máquina Windows o Ubuntu) accede a la máquina virtual.

![ssh usuario@192.168.0.53](img/2.1.png)

2. Crea un nuevo usuario llamado heidi.

![adduser heidi](img/2.2.png)

3. Averigua los usuarios que están actualmente conectados (`who`).

![who](img/2.3.png)

4. Sal de la sesión actual, y entra como heidi.

![Entrar como heidi](img/2.4.png)

5. ¿En qué terminal te encuentras (`tty`)?

   Me encuentro en `/dev/pts/1`.

---

## 3. Características del servidor remoto

**Fecha actual en formato Día-mes-año:**

![date](img/3.1.png)

**Versión de Debian:**

![lsb_release -a](img/3.1.1.png)

**Núcleo:**

![uname -r](img/3.1.2.png)

**Memoria RAM libre:**

![free -h](img/3.1.3.png)

**Tipo de CPU y núcleos:**

![lscpu](img/3.1.4.png)

**Disco duro y capacidad:**

![lsblk](img/3.1.5.png)

**Capacidad libre del punto de montaje de `/`:**

![df -h /](img/3.1.6.png)

**Capacidad libre del punto de montaje `/home`:**

![df -h /home](img/3.1.7.png)

**Tamaño ocupado de los usuarios que hay en `/home` (usuario y heidi):**

![du -sh /home/*](img/3.1.8.png)

> `lost+found` la crea el sistema de particiones ext4, no es un usuario.

---

## 4. Red

**IP:**

![ip a](img/4.1.png)

**Estática o dinámica:**

![ip a - dynamic](img/4.1.1.png)

**Puerta de enlace:**

![ip r](img/4.1.2.png)

**DNS:**

![nslookup google.es](img/4.1.3.png)

**Ping a la puerta de enlace:**

![ping 192.168.0.1](img/4.1.4.png)

**Ping al 8.8.8.8:**

![ping 8.8.8.8](img/4.1.5.png)

**Ping a google.es:**

![ping google.es](img/4.1.6.png)

---

## 5. Directorios, ficheros y permisos

Muestra todos los archivos, incluidos los ocultos de tu directorio de trabajo.

![ls -la](img/5.1.png)

Investiga para qué sirve cada uno de ellos: `.bash_logout`, `.bashrc`, `.profile`.

| Fichero | Descripción |
|---|---|
| `.bashrc` | Contiene normalmente: alias de comandos, configuración del historial de comandos, colores de la terminal, apariencia del prompt, funciones personalizadas, autocompletado de comandos. |
| `.profile` | Se utiliza principalmente para configurar las variables de entorno del usuario al iniciar sesión. |
| `.bash_logout` | Permite ejecutar comandos automáticamente cuando el usuario cierra una shell de inicio de sesión. |

- `.bashrc`: cada vez que se abre una shell Bash interactiva sin inicio de sesión.
- `.profile`: al iniciar sesión.
- `.bash_logout`: al cerrar una shell Bash de inicio de sesión.

### Comenta lo que observas en el arranque de sesión

- `/etc/profile`: carga la configuración general para todos los usuarios, como el PATH.
- `~/.profile`: carga la configuración propia de tu usuario y llama a `~/.bashrc`.
- `~/.bashrc`: prepara la terminal con tus alias, funciones y aspectos del indicador.
- `~/.bash_logout`: se ejecuta al cerrar la sesión, normalmente para limpiar la pantalla.

### 1. Realiza una copia del archivo .bashrc y llámale .bashrc.ORIGINAL

![cp .bashrc .bashrc.ORIGINAL](img/5.1.1.png)

### 2. Modifica el .bashrc de forma que te salude y te muestre la fecha, en formato día-mes-año

![Modificación del .bashrc](img/5.2.1.png)

![source ~/.bashrc](img/5.2.2.png)

### 3. Para que se lea este fichero

- a) Opción: se cierra el terminal y se vuelve a loguear.
- b) Opción: escribe en el terminal `source ~/.bashrc`.

Recuerda: la opción b obliga a leer de nuevo el fichero de configuración.

### 4. Añade un alias en el .bashrc

**Fecha**, que muestre la fecha en formato día-mes-año:

![Alias en .bashrc](img/5.4.png)

**Limpiar**, que limpie la pantalla y limpie el historial. Comprueba que funciona:

![Alias Fecha](img/5.4.1.png)

![history tras Limpiar](img/5.4.2.png)

### 5. Cierra la sesión y vuelve a loguearte. Vuelve a visualizar los ficheros incluidos los ocultos. ¿Ha aparecido alguno más? ¿Cuáles?

![ls -la tras volver a entrar](img/5.5.png)

No, siguen los mismos de antes.

### 6. Visualiza el historial: `history`

![history](img/5.6.png)

### 7. Visualiza lo que hay dentro del fichero .bash_history

![cat .bash_history](img/5.7.png)

### 8. Ejecuta el comando `history -c`. Sal del terminal y vuelve a entrar. Visualiza el historial

![history -c](img/5.8.png)

### 9. Ejecuta el comando `history -w`. Sal del terminal y vuelve a entrar. Visualiza el historial

![history -w](img/5.9.png)

### 10. Escribe tu prompt y coméntalo

```
usuario@jesus:~$
```

El indicador (prompt) `usuario@jesus:~$` se lee así:

- `usuario`: el nombre del usuario con el que has iniciado sesión.
- `@`: separador, significa "en".
- `jesus`: el nombre del equipo (hostname).
- `:` separa el equipo de la ruta.
- `~`: la carpeta actual, en este caso tu carpeta personal (`/home/usuario`).
- `$`: indica que eres un usuario normal. Si fueras root, aparecería `#`.

### 11. Para cambiar el prompt hay que cambiar una variable que se llama PS1. Utilizando `grep -rn`, indica en qué fichero y línea se encuentra esa variable

![grep -rn "PS1"](img/5.11.png)

Se encuentra en el fichero `.bashrc` en las líneas 60, 62 y 69.

### 12. Vamos a modificar el prompt: accede al fichero .bashrc y escribe en la última línea

```bash
# Mi prompt personalizado
PS1='[\u@\h \W]\$ '
```

Sal guardando y ejecuta `source ~/.bashrc`.

![PS1 personalizado](img/5.12.1.png)

![Resultado del nuevo prompt](img/5.12.2.png)

### Estructura de directorios y scripts de copia

**1. Crea la siguiente estructura de directorios y archivos. Introduce algo de texto en los archivos:**

![Estructura de directorios](img/5.12.3.png)

**2. Crea un pequeño script `crearCopias.sh` que realice la copia de los archivos que estén en `basesDatos` y lo guarde en `CopiasSeguridad`, en formato .tar.gz (empaquetado y comprimido), añadiéndole la fecha en formato día-mes-año.**

![Script crearCopias.sh](img/5.12.4.png)

**3. Visualiza la copia realizada:**

![ls CopiasSeguridad](img/5.12.5.png)

**4. Ahora visualiza sus permisos e interprétalos:**

![ls -l copia](img/5.12.6.png)

El grupo puede leer y escribir el archivo, el usuario también y otros solo pueden leerlo.

**5. Cámbiale los permisos para que sea ejecutable:**

![chmod 775](img/5.12.7.png)

**6. Ejecuta nuevamente el script, sin necesidad de poner `sh crearcopia.sh`:**

![./crearCopias.sh](img/5.12.8.png)

**7. Borra los archivos que se encuentran en basesDatos:**

![rm -r basesDatos/*](img/5.12.9.png)

**8. Recupera los archivos borrados desde la última copia realizada. Antes de restaurarla, procede a comprobar qué archivos contiene:**

![Restauración con tar](img/5.12.10.png)

---

## 6. Filtros

Necesitas el archivo: `registros.log`

Como administrador de sistemas, una de tus tareas será analizar los registros de los servidores para detectar errores y posibles incidencias.

**1. Muestra las cinco primeras y las cinco últimas líneas del archivo.**

![head y tail](img/6.1.png)

**2. Averigua cuántos registros de tipo INFO, WARNING y ERROR existen.**

![grep -ic](img/6.2.png)

**3. Muestra únicamente los registros relacionados con errores de conexión SSH.**

![grep -i ssh](img/6.3.png)

**4. Extrae los mensajes de error, sin incluir la fecha, la hora ni el tipo de registro. Ordénalos alfabéticamente y elimina los duplicados.**

![cut + sort -u](img/6.4.png)

**5. Genera un archivo llamado `informe_errores.txt` que contenga la fecha actual, el número total de errores y el listado de mensajes de error sin duplicados.**

![Comando 78](img/6.5.png)

![Comando 82](img/6.5.1.png)

![Comando 96](img/6.5.2.png)

![cat informe_errores.txt](img/6.5.3.png)

---

## 7. Filtros

Necesitas: `nombres.txt`, `correos.txt`, `trabajadores.txt`, `salarios.txt`

Una empresa dispone de información sobre sus trabajadores repartida en varios archivos. El departamento de informática necesita combinar estos datos y obtener determinados listados.

**1. Combina los archivos `nombres.txt` y `correos.txt` para obtener un listado con el nombre y el correo electrónico de cada trabajador, separados por ":". Guarda el resultado en `empleados.txt`.**

![paste empleados.txt](img/7.1.png)

**2. Combina los archivos `trabajadores.txt` y `salarios.txt`, relacionando los registros mediante el identificador común. Guarda el resultado en `trabajadores_salarios.txt`.**

![paste trabajadores_salarios](img/7.2.png)

**3. A partir del archivo anterior, muestra únicamente los nombres y salarios de los trabajadores, sin incluir sus identificadores.**

![cut -d: -f2,4](img/7.3.png)

**4. Ordena los trabajadores por salario, de mayor a menor.**

![sort -t: -k4 -r](img/7.4.png)

**5. Muestra únicamente los nombres y salarios de los trabajadores que cobran más de 1750 €.**

![awk salario > 1750](img/7.5.png)

---

## 8. Instalación y puesta en marcha de un servidor web

Vamos a preparar nuestro sistema Linux para que funcione como servidor web utilizando Apache.

**1. Localiza los archivos de configuración de los repositorios de tu sistema e identifica los repositorios configurados.**

![/etc/apt/sources.list](img/8.1.png)

**2. Actualiza la información de los paquetes disponibles y comprueba si existen actualizaciones pendientes.**

![apt update y apt list --upgradable](img/8.2.png)

**3. Antes de instalar Apache, consulta la descripción del paquete, versión disponible, repositorio de procedencia, dependencias y estado actual.**

![apt policy apache2](img/8.3.png)

**4. Instala el servidor web Apache, comprueba que el servicio se encuentra activo y accede a la página web por defecto desde el navegador de tu equipo anfitrión.**

![apt install apache2](img/8.4.1.png)

![Página por defecto de Apache](img/8.4.2.png)

**5. Localiza el archivo HTML correspondiente a la página web por defecto y personaliza la página de inicio reutilizando algún archivo que hayáis creado en Lenguaje de Marcas.**

![Página personalizada](img/8.5.png)

**6. Detén el servicio Apache y comprueba qué ocurre al intentar acceder a la página web. Vuelve a iniciarlo y verifica su funcionamiento.**

![systemctl stop apache2](img/8.6.1.png)

![Error de conexión rechazada](img/8.6.2.png)

![systemctl start apache2](img/8.6.3.png)

![Página funcionando de nuevo](img/8.6.4.png)

---

## 9. Despliegue de una página web

Una vez instalado y configurado nuestro servidor web Apache, vamos a desplegar una página web más elaborada utilizando una plantilla HTML prediseñada.

**1.** Accede a [freewebsitetemplates.com](https://freewebsitetemplates.com/) y selecciona una plantilla que te guste. Elige una que disponga de la opción Download.

**2.** Descarga la plantilla en tu máquina Debian utilizando el comando `wget`.

**3. Identifica el formato del archivo descargado y descomprímelo utilizando la herramienta correspondiente. Si necesitas instalar algún paquete adicional, hazlo.**

![unzip](img/9.3.png)

**4. Examina la estructura de directorios y ficheros de la plantilla. Localiza el archivo `index.html`, las imágenes y las hojas de estilo CSS.**

![tree miweb](img/9.4.png)

**5. Despliega la página web en tu servidor Apache, manteniendo la estructura original de directorios y ficheros.**

![ls /var/www/html](img/9.5.png)

**6. Comprueba desde el navegador de tu equipo anfitrión que la página web se visualiza correctamente, incluyendo las imágenes, los estilos CSS y los enlaces internos.**

![Web desplegada](img/9.6.png)

**7. Modifica el archivo `index.html` para personalizar algún texto de la página web y comprueba que los cambios se visualizan correctamente.**

![Edición de index.html](img/9.7.png)

![Cambio visible en el navegador](img/9.7.1.png)

### Comprobación de paquetes

1. Comprobamos si los paquetes siguientes están instalados: `apt`, `install`, `apache2`, `wget`, `unzip`, `tree`, `file`

![apt policy de los paquetes](img/9.1.1.png)

2. Creamos un pequeño script (ejemplo).

**Nota: cómo obtener el enlace de descarga para utilizar wget.**

1. Accede a la página web desde el navegador del equipo anfitrión.
2. Selecciona la plantilla que deseas descargar.
3. Pulsa con el botón derecho del ratón sobre el botón Download.
4. Selecciona Copiar dirección del enlace.
5. En la terminal de Debian, escribe el comando `wget` seguido de la dirección copiada.

```bash
#!/bin/bash

# Descargar la plantilla
wget -O /root/plantilla.zip https://freewebsitetemplates.com/download/rehabilitationyoga.zip

# Descomprimir la plantilla
unzip -o /root/plantilla.zip -d /root/plantilla

# Desplegar la página web
cp -r /root/plantilla/rehabilitation-yoga/upload/. /var/www/html/
```

---

## 10. Instalación del software desde repositorios externos

Vamos a incorporar un nuevo repositorio al sistema para instalar el navegador Brave.

**1.** Accede a la página oficial de Brave y localiza las instrucciones de instalación para Linux: <https://brave.com/linux/>

**2. Sigue las instrucciones de instalación para Debian, identificando la función de cada uno de los comandos ejecutados.**

![apt install curl](img/10.2.png)

![Descarga de la clave y del repositorio](img/10.2.1.png)

![apt update](img/10.2.2.png)

![apt install brave-browser](img/10.2.3.png)

**3. Localiza la clave pública GPG descargada y el archivo de configuración del nuevo repositorio.**

![Clave GPG y archivo .sources](img/10.3.png)

**4. Comprueba desde qué repositorio se ha instalado el paquete y qué versión tienes instalada.**

![apt policy brave-browser](img/10.4.png)

**5. Elimina el repositorio de Brave y actualiza la información de los repositorios del sistema. ¿Continúa instalado el navegador?**

![rm del repositorio y apt update](img/10.5.png)

Sí, sigue instalado porque lo que he borrado es el archivo del repositorio.

**6. Desinstala Brave eliminando también los archivos de configuración gestionados por el paquete y elimina la clave pública añadida.**

![apt purge brave-browser](img/10.6.png)

**7. Comprueba si existen dependencias que ya no sean necesarias y, tras revisar el listado, elimínalas. Finalmente, limpia la caché de paquetes descargados.**

![apt autoremove](img/10.7.png)
