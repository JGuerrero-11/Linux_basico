<!-- Registro de cambios del repositorio Linux_basico -->

# Changelog

Todos los cambios notables en la documentación de este proyecto se documentan en este archivo siguiendo el formato [Keep a Changelog](https://keepachangelog.com/es-ES/1.0.0/) y las convenciones de **Conventional Commits**.

---

## [1.0.0] - 2026-12-02

### Añadido (`feat` / `docs` / `chore`)
- **`assets/img/`**: extracción y organización de 9 recursos visuales procedentes de los apuntes (`gnu_linux.jpg`, `linux_distribuciones.jpg`, `debian_ramas_flujo.png`, `debian_toy_story.jpg`, `nasa_iss_debian.jpg`, `iso_usb.jpg`, `gnome_desktop.jpg`, `fhs_arbol_directorios.jpg`, `nano_interfaz.jpg`).
- **`1.md`**: guía completa de **Introducción a Linux y conceptos base** (unidades 1 a 4 de los apuntes) con índice de anclas internas, tablas comparativas, alertas de GitHub (`[!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]`), diagramas Mermaid nativos, imágenes relativas y navegación cruzada.
- **`2.md`**: guía de referencia rápida (**cheat sheet**) con los comandos, opciones, redirecciones, editores (`nano` y `vim`), filtros, compresión, permisos, gestión de paquetes (`apt`, `dpkg`, `snap`, `flatpak`, GPG, PPA, Backports), discos (`/etc/fstab`), red (Debian `/etc/network/interfaces`, Ubuntu Netplan, IP aliasing) y SSH/SCP extraídos exclusivamente de los 13 PDFs de apuntes.
- **`wiki/Home.md` y `wiki/_Sidebar.md`**: plantillas listas para la GitHub Wiki del repositorio y replicadas en la pestaña Wiki online.
- **`CHANGELOG.md`**: creación del historial de cambios de la documentación.

### Modificado
- **`README.md`**: rediseño completo como portada del proyecto y centro de navegación estilo Wiki, incorporando badges, mapa de documentación, tabla de contenidos con anclas verificadas a `1.md` y `2.md`, y árbol de estructura del repositorio.

---

<!-- Navegación inferior -->
<div align="center">

[🏠 Volver al inicio (`README.md`)](README.md) · [📖 Introducción (`1.md`)](1.md) · [💻 Comandos (`2.md`)](2.md)

</div>
