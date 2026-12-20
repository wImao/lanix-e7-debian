# Debian 12 para Lanix Ilium Pad E7 (SD)

> ⚠️ **Requisito previo y descargo de responsabilidad**
>
> - **Bootloader desbloqueado:** para flashear imágenes de arranque (`boot`) o recuperación (`recovery`) necesitas tener el **bootloader desbloqueado** (o acceso de flasheo en modo Loader/Maskrom) y un respaldo previo de tus particiones originales.
> - **Descargo de responsabilidad:** este proyecto se entrega tal cual, con fines experimentales y educativos. **No nos hacemos responsables** de *hardbricks*, tarjetas microSD muertas, corrupción de archivos, particiones perdidas, pérdida de datos, dispositivos explosivos, guerras termonucleares ni de que te quedes sin alarma para ir al trabajo. Si decides usarlo, lo haces **bajo tu propio riesgo**.

**Debian 12 (bookworm) `armhf`** adaptado para la **Lanix Ilium Pad E7** (Rockchip RK3126C, `armv7l`, 1024x600, 1 GB de RAM).

Esta es la versión **(SD)**: un sistema **no destructivo** que se ejecuta **desde la microSD** y **no borra ni modifica Android**. Android sigue instalado en la memoria interna y puedes volver a él cuando quieras.

- **Licencia:** MIT (`LICENSE`)
- **Versión estable:** [v1.0](https://github.com/wImao/lanix-e7-debian/releases/tag/v1.0)

## Contenido de Releases

| Archivo | Tamaño | Descripción |
|---|---|---|
| `debian_lanix_sd.img.xz` | ~139 MB | Imagen de disco comprimida (descomprimida: ~1.4 GB, MBR con una partición ext4 `DEBIAN_ROOT` en el LBA 2048) |
| `boot_debian_sd.img` | ~8.7 MB | Boot dedicado que arranca Debian directamente desde la partición `DEBIAN_ROOT` de la microSD |

## Acceso

| Usuario | Contraseña |
|---|---|
| `root` | `lanix` |
| `lanix` | `lanix` |

Conexión por cable microUSB a la PC (gadget USB):

- **Red USB RNDIS:** la tablet tiene la IP **`172.16.42.1/24`** y le asigna por DHCP una IP `172.16.42.10-20` a la PC. SSH: `ssh root@172.16.42.1`.
- **Consola serie USB:** `/dev/ttyGS0`, **115200 8N1** (en Windows aparece como un puerto COM; ábrelo con PuTTY → *Serial*).
- **Wi-Fi:** edita `/etc/wpa_supplicant/wpa_supplicant.conf` con tu red y ejecuta `/etc/init.d/lanix-wifi restart`. Luego `ssh root@<IP-de-wlan0>`.

> Cambia las contraseñas con `passwd` si vas a conectar la tablet a una red.

## Servicios propios

- `lanix-usb` — gadget USB RNDIS + consola serie ACM.
- `lanix-wifi` — carga el driver `8723cs` y conecta `wlan0` con `wpa_supplicant` + `dhclient`.
- `lanix-zram` — swap comprimido de 256 MB (lz4) para aprovechar mejor el 1 GB de RAM.
- `lanix-gui` — arranca la interfaz gráfica.

Los scripts están en `rootfs/etc/init.d/`, el initramfs en `initramfs/init` y la configuración de Xorg recomendada en `xorg/10-lanix-fbdev.conf`.

## Instalación

1. **Descarga** `debian_lanix_sd.img.xz` desde [Releases v1.0](https://github.com/wImao/lanix-e7-debian/releases/tag/v1.0) y **descomprímelo** para obtener `debian_lanix_sd.img` (~1.4 GB):
   - Linux: `xz -d debian_lanix_sd.img.xz`
   - Windows: clic derecho → 7-Zip → *Extraer aquí*.

   Verifica antes el SHA-256:
   ```
   331dae8c2ac19e62b4883535c3f960db31a306e743727df0b610b785a40b21f2  debian_lanix_sd.img.xz
   93b908b86921bc6dba0589778b88bacd9b0d39b5aa1427fa4b4b4eb2d30fe76c  boot_debian_sd.img
   ```

2. **Opción A — Con Hybrid Boot (recomendada):**
   1. Instala [lanix-e7-hybrid-boot](https://github.com/wImao/lanix-e7-hybrid-boot) (respaldando antes tu `boot` original).
   2. Formatea una microSD en **FAT32** y crea la carpeta `linux`.
   3. Copia `debian_lanix_sd.img` dentro de `linux/` (puedes renombrarlo a `debian.img`).
   4. Inserta la microSD y enciende: arranca Debian. Sin la microSD (o sin la imagen) arranca Android, **sin reflashear**.

3. **Opción B — Con boot dedicado (`boot_debian_sd.img`):**
   1. Graba `debian_lanix_sd.img` **directamente en la microSD** (esto borra la microSD):
      - Linux: `sudo dd if=debian_lanix_sd.img of=/dev/sdX bs=4M conv=fsync status=progress` (revisa bien que `/dev/sdX` sea la microSD).
      - Windows: BalenaEtcher o Rufus.
   2. **Respalda tu `boot` original.**
   3. Flashea `boot_debian_sd.img` en la partición `boot` (offset `0x00020000`) con RKDevTool, o desde TWRP ([lanix-e7-twrp](https://github.com/wImao/lanix-e7-twrp)).
   4. Para volver a Android, restaura tu `boot` original.

4. **Paquetes, Xorg y entorno gráfico:**
   - Instala solo paquetes concretos, sin recomendados, y limpia la caché:
     ```sh
     apt-get update
     apt-get install --no-install-recommends -y xterm xserver-xorg-input-libinput && apt-get clean
     ```
   - Configuración de Xorg verificada en hardware (`modesetting` + `libinput` para el táctil `gslX680-d708` en `/dev/input/event0`): copia `xorg/10-lanix-fbdev.conf` a `/etc/X11/xorg.conf.d/10-lanix-fbdev.conf`.
   - Para el entorno gráfico táctil instala [lanix-shell](https://github.com/wImao/lanix-shell) siguiendo su guía de instalación.

## ⚠️ Advertencias y errores conocidos / por corregir

- **No uses Linux por largos periodos de tiempo desde la microSD:** las escrituras constantes del sistema operativo (logs, caché, paquetes) y los apagones bruscos de la tablet acortan muy rápido la vida útil de la microSD y pueden corromper su tabla de archivos (dejándola ilegible en Windows hasta reformatearla en TWRP o dañándola de forma permanente). Usa la microSD solo para pruebas iniciales o recuperación, y para uso regular mueve la imagen `.img` al almacenamiento interno (`/sdcard/linux/` con `lanix-e7-hybrid-boot` v2.1+).
- **NO ejecutes `apt upgrade` completo:** en pruebas reales, `apt upgrade -y` **rompió el arranque** de esta imagen de 1.4 GB. Instala solo paquetes concretos con `--no-install-recommends` y limpia con `apt-get clean`.
- **Kernel de fábrica 4.4.103 sin consolas virtuales (`# CONFIG_VT is not set`):** Xorg debe iniciarse **sin VT** usando `modesetting` + `libinput` sobre `/dev/input/event0`. El driver `evdev` ignora el táctil `gslX680-d708`.
- **OpenSSH (`sshd`) y `ldconfig` inestables en hardware:** en pruebas en la tablet, `sshd` cerró conexiones en `kex_exchange_identification` y `ldconfig` dio *Segmentation fault* en instalaciones pesadas. Usa la **consola serie USB** (`ttyGS0` a 115200) o la terminal local como respaldo.
- **Límites del kernel de fábrica:** sin soporte de **exFAT**, **OverlayFS** ni **SquashFS**; la imagen es de 1.4 GB y tiene espacio justo.
- **Batería y apagado por inactividad (DPMS):** mantén la tablet cargada mientras trabajas y ten presente que el apagado de pantalla por inactividad puede obligar a desactivar DPMS en Xorg (la config de `xorg/10-lanix-fbdev.conf` ya lo desactiva).
- **Respalda tu `boot` original** antes de flashear cualquier imagen de arranque (Opción A o B).

## Proyectos relacionados

- [lanix-e7-hybrid-boot](https://github.com/wImao/lanix-e7-hybrid-boot) — arranque híbrido Linux/Android desde microSD
- [lanix-e7-twrp](https://github.com/wImao/lanix-e7-twrp) — TWRP 8.1 para Lanix Ilium Pad E7
- [lanix-shell](https://github.com/wImao/lanix-shell) — launcher táctil para Debian en la Lanix E7
