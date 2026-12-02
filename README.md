<!-- Portada principal del repositorio Linux_basico -->

# Linux_basico

![Linux](https://img.shields.io/badge/OS-Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Debian](https://img.shields.io/badge/Distro-Debian%20GNU%2FLinux-A81D33?style=flat-square&logo=debian&logoColor=white)
![Markdown](https://img.shields.io/badge/Docs-Markdown%20Wiki-000000?style=flat-square&logo=markdown&logoColor=white)
![License](https://img.shields.io/badge/License-GPL--3.0-blue?style=flat-square)

Documentación estructurada estilo **Wiki** elaborada estrictamente a partir de los apuntes de **Implantación de Sistemas Operativos (CFGS Administración de Sistemas Informáticos en Red)**. Incluye la base teórica de GNU/Linux y Debian, diagramas de arquitectura, figuras originales de los apuntes y una guía rápida completa de comandos en Bash.

> [!NOTE]
> Todo el contenido técnico de este repositorio procede exclusivamente de los materiales de clase (unidades 1 a 12 y anexo de edición). No se añaden comandos, opciones ni definiciones externas.

---

## Mapa de la documentación

| Documento | Descripción | Acceso directo |
| :--- | :--- | :--- |
| **1. Introducción a Linux y conceptos base** | Historia (Unix, GNU/Linux), características, capas gráficas, distribuciones, Debian, instalación base, GNOME, Bash y estructura del sistema de archivos (FHS). | [`1.md`](1.md) |
| **2. Resumen de comandos de Linux** | *Cheat sheet* completo agrupado por temas: instalación/ISO, Bash, navegación, ficheros, `nano`/`vim`, filtros, compresión, permisos, `apt`/`dpkg`, discos, red y SSH. | [`2.md`](2.md) |
| **Wiki del repositorio** | Portada (`Home.md`) y barra lateral (`_Sidebar.md`) listas para la pestaña Wiki de GitHub. | [`wiki/Home.md`](wiki/Home.md) · [`wiki/_Sidebar.md`](wiki/_Sidebar.md) |
| **Registro de cambios** | Historial detallado de la reestructuración y commits realizados. | [`CHANGELOG.md`](CHANGELOG.md) |

---

## Tabla de contenidos rápida

### 📖 [1. Introducción a Linux y conceptos base (`1.md`)](1.md)

1. [Introducción a Linux](1.md#1-introducción-a-linux)
2. [Breve historia de Linux](1.md#2-breve-historia-de-linux)
3. [Características del S.O. Linux](1.md#3-características-del-so-linux)
4. [Distribuciones en Linux](1.md#4-distribuciones-en-linux)
5. [Debian GNU/Linux](1.md#5-debian-gnulinux)
6. [Conceptos base de instalación de Debian](1.md#6-conceptos-base-de-instalación-de-debian)
7. [Primeros pasos: GNOME, consola y Bash](1.md#7-primeros-pasos-gnome-consola-y-bash)
8. [Estructura del sistema de archivos en Linux](1.md#8-estructura-del-sistema-de-archivos-en-linux)

### 💻 [2. Resumen de comandos de Linux (`2.md`)](2.md)

1. [Preparación e instalación de Debian (`sha256sum`, `dd`, `sync`)](2.md#1-preparación-e-instalación-de-debian)
2. [Primeros pasos en Bash, usuarios, ayuda y apagado](2.md#2-primeros-pasos-en-bash-usuarios-ayuda-y-apagado)
3. [Navegación y estructura del sistema de archivos](2.md#3-navegación-y-estructura-del-sistema-de-archivos)
4. [Gestión básica de archivos, metacaracteres, enlaces y búsqueda](2.md#4-gestión-básica-de-archivos-directorios-metacaracteres-enlaces-y-búsqueda)
5. [Edición y visualización de ficheros (`nano`, `vim`, `cat`, `head`, `tail`, `dmesg`)](2.md#5-edición-y-visualización-de-ficheros)
6. [Redireccionamiento y filtros de texto (`grep`, `tr`, `sed`, `sort`, `uniq`, `paste`, `join`, `cut`, `awk`)](2.md#6-redireccionamiento-y-filtros-de-texto)
7. [Empaquetado y compresión (`tar`, `gzip`, `zip`, `bzip2`, `file`)](2.md#7-empaquetado-y-compresión-de-archivos)
8. [Permisos, propietarios, máscara, permisos especiales y `PATH`](2.md#8-permisos-propietarios-máscara-permisos-especiales-y-path)
9. [Instalación y gestión de paquetes (`apt`, `dpkg`, GPG, `snap`, `flatpak`, PPA, Backports)](2.md#9-instalación-y-gestión-de-paquetes)
10. [Administración de discos, particiones, montaje y `/etc/fstab`](2.md#10-administración-de-discos-particiones-montaje-y-etcfstab)
11. [Configuración de la red e IP aliasing](2.md#11-configuración-de-la-red-e-ip-aliasing)
12. [Administración remota con SSH y SCP](2.md#12-administración-remota-con-ssh-y-scp)

---

## Estructura del repositorio

```text
Linux_basico/
├── assets/
│   └── img/
│       ├── debian_ramas_flujo.png
│       ├── debian_toy_story.jpg
│       ├── fhs_arbol_directorios.jpg
│       ├── gnome_desktop.jpg
│       ├── gnu_linux.jpg
│       ├── iso_usb.jpg
│       ├── linux_distribuciones.jpg
│       ├── nano_interfaz.jpg
│       └── nasa_iss_debian.jpg
├── wiki/
│   ├── Home.md
│   └── _Sidebar.md
├── 1.md
├── 2.md
├── CHANGELOG.md
├── LICENSE
└── README.md
```

---

## Licencia

Este proyecto se distribuye bajo la licencia **GNU General Public License v3.0 (GPL-3.0)**. Consulta el archivo [`LICENSE`](LICENSE) para más detalles.
