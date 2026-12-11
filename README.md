# tce-fetch-ext

Script en Bash para descargar extensiones de Tiny Core Linux (.tcz) junto con todas sus dependencias, desde cualquier distribución GNU/Linux (no requiere comandos ni directorios específicos de TinyCore).

Está basado en el script original de Richard A. Rost (julio de 2019), ampliado con detección automática de versiones y arquitecturas, menús interactivos y múltiples correcciones.

## Características

- Descarga una o varias extensiones y **todo su árbol de dependencias** (archivos `.tcz`, `.tcz.dep` y `.tcz.md5.txt`).
- **Acepta listas de extensiones**: si un parámetro es un archivo (p. ej. `onboot.lst`), descarga todas las extensiones que contiene, una por línea.
- **Sin duplicados**: todas las extensiones y dependencias se descargan juntas en el mismo directorio; una dependencia común se descarga una sola vez y se omite si ya existe.
- **Módulos del kernel al día**: se detecta automáticamente la serie de módulos más reciente del repositorio y las dependencias que referencien series anteriores se sustituyen por la variante actual (p. ej. `raid-dm-6.18.2` por `raid-dm-6.18.35`).
- **Verificación de integridad MD5** en cada descarga, sin conservar los archivos `.md5.txt`. Los archivos ya existentes también se verifican: si el hash no coincide, se eliminan y se descargan de nuevo.
- **Detección automática de versiones** disponibles en el repositorio mediante sondeo en paralelo; el menú muestra las 5 más recientes y señala la última.
- **Timeouts de red** (30 s, 2 intentos por archivo), pensados para no bloquearse con el servidor del repositorio.
- **Detección de arquitecturas**: `x86`, `x86_64`, `armv6`, `armv7` y `aarch64`.
- **Menús interactivos** con cancelación (opción `0`), y salida limpia con `Ctrl+C` en cualquier momento.
- **Uso no interactivo** mediante opciones `-v` y `-a` (ideal para scripts, cron o systemd timers).
- **Descarga en el home del usuario** que invoca el script (con `sudo`, el del usuario original, no el de root), sin depender del directorio actual.
- **Log de ejecución** (`tinycore-extensions-vVERSION-ARCH.log`) junto al directorio de descargas, con registro del repositorio usado.
- **Código de salida** distinto de cero si hubo errores de descarga o MD5, apto para automatización.
- Los archivos descargados se asignan al usuario `tc` (UID 1001) y grupo `staff` (GID 50), sin detenerse si no existen en el sistema.

## Requisitos

- Bash 4 o superior
- `wget`, `md5sum`, `awk`, `sort`, `grep`, `sed`, `getent`
- Ejecución como **root** (necesario para `chown`)

## Instalación rápida

Sin necesidad de clonar el repositorio:

```bash
wget https://raw.githubusercontent.com/algodelinux/tce-fetch-ext/main/tce-fetch-ext
chmod +x tce-fetch-ext
sudo ./tce-fetch-ext nano
```

O clonando el repositorio:

```bash
git clone https://github.com/algodelinux/tce-fetch-ext.git
cd tce-fetch-ext
sudo ./tce-fetch-ext nano
```

## Uso

```
tce-fetch-ext [-v VERSIÓN] [-a ARQUITECTURA] EXTENSIÓN [EXTENSIÓN ...]
tce-fetch-ext info [-v VERSIÓN] [-a ARQUITECTURA]
tce-fetch-ext -h | --help
```

### Opciones

| Opción | Descripción |
|---|---|
| `-v VERSIÓN` | Versión de TinyCore (p. ej. `15.x`). Si se omite, se detectan las disponibles y se muestra un menú. |
| `-a ARQUITECTURA` | Arquitectura (`x86`, `x86_64`, `armv6`, `armv7`, `aarch64`). Si se omite, se detectan las disponibles y se muestra un menú. |
| `EXTENSIÓN...` | Nombres de las extensiones, sin la extensión `.tcz` (distinguen mayúsculas), o un archivo con una extensión por línea (p. ej. `onboot.lst`). |
| `info` | Muestra el contenido del repositorio. |
| `-h`, `--help` | Muestra la ayuda. |

### Ejemplos

```bash
# Descargar nano (menús interactivos de versión y arquitectura)
sudo ./tce-fetch-ext nano

# Descargar varias extensiones, versión y arquitectura fijadas
sudo ./tce-fetch-ext -v 15.x -a x86_64 nano vim efibootmgr

# Descargar todas las extensiones de un archivo de lista
sudo ./tce-fetch-ext onboot.lst

# Ver el contenido del repositorio de la versión 15.x
sudo ./tce-fetch-ext info -v 15.x
```

## Estructura de descargas

Las extensiones y sus dependencias se descargan todas juntas en el mismo directorio, dentro del **home del usuario que invoca el script** (con `sudo`, el del usuario original, no el de root), independientemente del directorio actual:

```
~/tinycore-extensions-v15.x-x86_64/
├── nano.tcz
├── nano.tcz.md5.txt
├── nano.tcz.dep
├── vim.tcz
├── vim.tcz.md5.txt
├── vim.tcz.dep
└── ... (dependencias comunes, una sola vez cada una)
```

## Cómo funciona

1. Comprueba que se ejecuta como root y que están las dependencias.
2. Si no se indicó `-v`, sondea en paralelo los directorios de las versiones del repositorio (5.x a 30.x) y muestra un menú con las 5 más recientes; si no se indicó `-a`, sondea las arquitecturas disponibles para la versión elegida.
3. Si un parámetro es un archivo (p. ej. `onboot.lst`), lo expande como lista de extensiones, una por línea.
4. Crea en el home del usuario el directorio `tinycore-extensions-vVERSIÓN-ARQUITECTURA` y descarga allí el `.tcz`, su `.md5.txt` y su `.dep` de cada extensión y de las dependencias del árbol.
5. Verifica el MD5 de cada archivo, tanto de los recién descargados como de los que ya existían (en ese caso, se omite si es correcto o se reemplaza si está corrupto); los fallos sin recuperar se contabilizan como error y los `.md5.txt` no se conservan.
6. Mantiene un registro en `~/tinycore-extensions-vVERSIÓN-ARQUITECTURA.log` (junto al directorio de descargas). El árbol de dependencias (`.tcz.tree`) se usa en memoria y no se conserva.

## Repositorio de extensiones

Los archivos se descargan de [http://tinycorelinux.net/VERSIÓN/ARQUITECTURA/tcz/](http://tinycorelinux.net/).

## Licencia y créditos

Script original de Richard A. Rost (julio de 2019). Modificado y mantenido por Esteban M. Navas Martín (2025-2026).
