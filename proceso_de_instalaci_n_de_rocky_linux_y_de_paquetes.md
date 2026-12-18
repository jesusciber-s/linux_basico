# Proceso de instalación de Rocky Linux y gestión de paquetes

Guía documentada con los pasos realizados para la instalación de **Rocky Linux Minimal 10.3** en una máquina virtual y la gestión básica de paquetes mediante `dnf`.

## 1. Particiones

Configuración del particionado manual sobre un disco duro virtual (`ATA VBOX HARDDISK (sda)`) de **20 GiB** de espacio total:

| Punto de montaje | Nombre / Volumen | Tipo de dispositivo | Sistema de archivos | Tamaño |
| :--- | :--- | :--- | :--- | :--- |
| `/home` | `rlm-home` | LVM (`rlm`) | `xfs` | `8,38 GiB` |
| `/` | `rlm-root` | LVM (`rlm`) | `xfs` | `8,38 GiB` |
| `swap` | `rlm-swap` | LVM (`rlm`) | `swap` | `1,86 GiB` |
| `BIOS Boot` | `sda1` | Partición estándar | BIOS Boot | `2 MiB` |

* **Espacio disponible sin asignar:** `1,36 GiB`

![Particionado manual en Rocky Linux](img_roky/1.png)

## 2. Activación del root

Se habilita la cuenta de superusuario (`root`) estableciendo una contraseña administrativa.

* Opción seleccionada: **Activar la cuenta de root**
* Acceso SSH de root con contraseña: **Desactivado**

![Activación de la cuenta root](img_roky/2.png)

## 3. Creación de usuario

Se crea una cuenta de usuario estándar con privilegios de administrador:

* **Nombre completo:** `usuario`
* **Nombre de usuario:** `usuario`
* **Privilegios:** Miembro del grupo `wheel` (privilegios administrativos con `sudo`)
* **Contraseña:** Requerida para usar la cuenta

![Creación de usuario](img_roky/3.png)

## 4. Gestión de paquetes con `dnf`

### Buscar un paquete

```bash
[usuario@localhost ~]$ dnf search wget
Última comprobación de caducidad de metadatos hecha hace 0:03:33, el vie 18 dic 2026 20:32:32.
==================================== Coincidencia exacta en Nombre: wget
wget.x86_64 : A utility for retrieving files using the HTTP or FTP protocols
[usuario@localhost ~]$
```

![Buscar un paquete con dnf search](img_roky/4.png)

### Instalación del paquete

```bash
[usuario@localhost ~]$ sudo dnf install wget
Última comprobación de caducidad de metadatos hecha hace 0:02:50, el vie 18 dic 2026 20:34:07.
Dependencias resueltas
================================================================================
 Paquete     Arquitectura     Versión                Repositorio        Tam
================================================================================
Instalando:
 wget        x86_64           1.24.5-8.el10_2        appstream          791 k

Resumen de la transacción
================================================================================
Instalar  1 Paquete

Tamaño total de la descarga: 791 k
Tamaño instalado: 3.3 M
¿Está de acuerdo [s/N]?:
```

![Instalación del paquete wget](img_roky/5.png)

### Desinstalación del paquete

```bash
[usuario@localhost ~]$ sudo dnf remove wget
Dependencias resueltas.
================================================================================
 Paquete     Arquitectura     Versión                Repositorio        Tam
================================================================================
Eliminando:
 wget        x86_64           1.24.5-8.el10_2        @appstream         3.3 M

Resumen de la transacción
================================================================================
Eliminar  1 Paquete

Espacio liberado: 3.3 M
¿Está de acuerdo [s/N]?:
```

![Desinstalación del paquete wget](img_roky/6.png)

### Eliminar dependencias huérfanas

```bash
[usuario@localhost ~]$ sudo dnf autoremove
Última comprobación de caducidad de metadatos hecha hace 0:04:06, el vie 18 dic 2026 20:34:07.
Dependencias resueltas.
Nada por hacer.
¡Listo!
[usuario@localhost ~]$
```

![Eliminar dependencias con dnf autoremove](img_roky/7.png)