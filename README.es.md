# ps5-bazzite-toolbox

[English](README.md) · **Español**

Toolbox para **Linux en la PS5** con la imagen
[VivaLaVent/ps5-bazzite-deck](https://github.com/VivaLaVent/ps5-bazzite-deck) (Bazzite Deck: Steam en modo juego
y escritorio KDE). Es **un solo fichero** que se ejecuta en la consola y sirve para:

- **Diagnosticar** problemas sin cambiar nada, y dejar un informe para pedir ayuda.
- **Recuperar la pantalla o la sesión gráfica** cuando se queda en negro.
- **Poner a punto un sistema recién instalado**: idioma, VRAM, ventilador, NAS, EmuDeck/ES-DE… bloque a bloque,
  explicando cada cambio y preguntando antes.
- **Añadir y quitar juegos de Windows** en PortProton y Steam en un paso, normales o aislados del resto del sistema.
- **Cambiar de versión de la imagen** desde GitHub (más nueva o anterior) con comprobación de SHA-256, y volver a
  como estaba antes (en pruebas).

La interfaz está en español o en inglés: sigue el idioma del sistema (`LANG`; si empieza por `es`, español); se fuerza con `--lang es|en` (se guarda en `~/.config/ps5-bazzite-toolbox.conf` como `TOOLBOX_LANG`). No es un proyecto oficial de la imagen ni de sus autores.

**Equipo de pruebas** (versiones v1.4 – v1.8 de la imagen, instalación Legacy):

| | |
|---|---|
| Consola | PS5 original «fat» (chip Wi-Fi/Bluetooth IW620), firmware 4.50 |
| Jailbreak | [ps5-y2jb-autoloader](https://github.com/itsPLK/ps5-y2jb-autoloader) |
| Cargador de Linux | `ps5-linux-loader-v3.5.elf` ([ps5-linux-loader](https://github.com/ps5-linux/ps5-linux-loader)) |
| Envío del cargador | [PS5 Payload Manager](https://github.com/itsPLK/ps5-payload-manager) |
| Disco | SSD externo Lexar ES3 de 1 TB por USB 3.2 (10 Gb/s, USB `21c4:0003`; va estable con `usb-storage.quirks=21c4:0003:u`, que pone la parte `usbquirk` del bloque `usbdisk`) |

Con otros modelos (Slim, Pro), firmwares, cargadores o discos puede funcionar, pero no está probado.

Cada ajuste explica qué cambia, por qué y cómo deshacerlo, y aquí abajo está también **el comando equivalente**, por
si prefieres hacerlo a mano sin instalar nada.

> [!IMPORTANT]
> **¿La PS5 dice «el sistema de archivos no es compatible» en el firmware 4.03 / 4.50?** Las imágenes bootc de
> [ps5-bazzite-deck](https://github.com/VivaLaVent/ps5-bazzite-deck) de VivaLaVent no montan en esos firmwares
> ([issue #47](https://github.com/VivaLaVent/ps5-bazzite-deck/issues/47)). [`utils/ps5-fw4-gpt-fix.py`](utils/ps5-fw4-gpt-fix.py) arregla la imagen (o un disco ya grabado):
> `curl -LO https://github.com/fitamix/ps5-bazzite-toolbox/releases/latest/download/ps5-fw4-gpt-fix.py`
> y luego `python3 ps5-fw4-gpt-fix.py IMAGEN.img --apply`.
> Las imágenes **v2.11 y posteriores** ya vienen arregladas. Solo hace falta para imágenes anteriores o discos ya
> grabados con ellas.
> Detalles: [Imágenes bootc en el firmware 4.x](#imágenes-bootc-en-el-firmware-4x-ps5-fw4-gpt-fixpy).

## Índice

- [Uso rápido](#uso-rápido)
- [Utilidades fuera de la toolbox](#utilidades-fuera-de-la-toolbox): imágenes bootc en el firmware 4.x, icono del YouTube que arranca Linux
- [Opciones del menú y de la línea de comandos](#opciones-del-menú-y-de-la-línea-de-comandos)
- [Diagnóstico](#diagnóstico)
- [Pantalla y sesión gráfica](#pantalla-y-sesión-gráfica)
- [Ajustes de la consola](#ajustes-de-la-consola) (grupos, bloques y partes en detalle, con sus comandos)
- [PortProton y Steam](#portproton-y-steam)
- [Cambiar de versión de la imagen y volver atrás](#cambiar-de-versión-de-la-imagen-y-volver-atrás)
- [Copia de seguridad de tu carpeta personal](#copia-de-seguridad-de-tu-carpeta-personal)
- [Ficheros: qué usa y dónde guarda cada cosa](#ficheros-qué-usa-y-dónde-guarda-cada-cosa)
- [Versiones de la toolbox](#versiones-de-la-toolbox)
- [Cosas que se hacen a mano](#cosas-que-se-hacen-a-mano)

## Uso rápido

En la PS5 (terminal o SSH):

```sh
curl -LO https://github.com/fitamix/ps5-bazzite-toolbox/releases/latest/download/ps5-bazzite-toolbox.sh
bash ps5-bazzite-toolbox.sh
```

Ese enlace descarga siempre la **última versión publicada**. La rama `main` puede llevar cambios aún sin publicar.

La primera vez se ofrece a **instalarse** como el comando `ps5-bazzite-toolbox` (en `~/.local/bin`, sin `sudo`; las
actualizaciones de la imagen no lo borran) y como «Toolbox PS5» en el menú de aplicaciones de KDE.
A partir de ahí basta con `ps5-bazzite-toolbox`, y el fichero descargado ya se puede borrar. Si prefieres no
instalarla, sigue funcionando con `bash ps5-bazzite-toolbox.sh`.

Se ejecuta con tu usuario (no como root). La contraseña de `sudo` la pide solo la primera vez que eliges algo que la
necesita, y no vuelve a pedirla hasta que la cierras.

## Opciones del menú y de la línea de comandos

Sin opciones muestra un menú (sin terminal, por ejemplo lanzada desde otro script, hace el diagnóstico).
Las opciones van por áreas, cada una con su decena, así que sus números no se mueven al añadir otras (desde la 1.14.0);
en vez del número también puedes escribir la palabra de la opción (sale en gris). Cada opción
tiene su equivalente sin menú (`ps5-bazzite-toolbox --…`, o `bash ps5-bazzite-toolbox.sh --…` sin instalar) y, cuando
lo hay, un comando del sistema que hace lo mismo.

| Menú | Palabra | Qué hace | Sin menú | Comando equivalente (sin la caja) |
|---|---|---|---|---|
| **Juegos de Windows** (PortProton y Steam) | | | | |
| 11 | `instalar` | Instalar un juego de Windows (normal o aislado), probarlo y añadirlo a Steam con sus carátulas | `--add-game [Juego.exe]` | — |
| 12 | `juegos` | Mis juegos: cambiar su aislamiento, la generación de fotogramas, las librerías de Windows, las carátulas de Steam, o desinstalarlos | `--games`, `--change-level Juego.exe`, `--framegen Juego.exe`, `--libs [Juego.exe]`, `--art [--name "Nombre"]`, `--remove-game [Juego.exe\|"Nombre"]` | — |
| 13 | `art` | Carátulas de Steam para los juegos no-Steam que no tienen (tienda de Steam, SteamGridDB) | `--art [--name "Nombre"] [--key]` | — |
| 14 | `libs` | Librerías de Windows (Visual C++…) en un prefijo de PortProton, para todos sus juegos | `--libs [Juego.exe]` | — |
| 15 | `coleccion` | Sincronizar la colección «PortProton» de Steam (cierra Steam) | `--pp-collection [--dry-run\|--yes]` | — |
| — | | Lanzar un juego como lo dejó la opción 11 (lo usan Steam y el escritorio) | `--run Juego.exe` | — |
| **Pantalla y sesión** | | | | |
| 21 | `modojuego` | Pasar al modo juego ahora y arrancar siempre en él | `--session gamemode` | `sudo rm /etc/sddm.conf.d/zzz-ps5-session.conf` y reiniciar la sesión |
| 22 | `escritorio` | Pasar al escritorio KDE ahora y arrancar siempre en él | `--session desktop` | ver [Pantalla y sesión](#pantalla-y-sesión-gráfica) |
| 23 | `pantalla` | Pantalla en negro: recuperar la imagen (no cierra nada) | `--screen` | `sudo chvt 2; sleep 3; sudo chvt 1` |
| 24 | `sesion` | Pantalla en negro que no se arregla con el 23: reiniciar la sesión (cierra Steam y lo abierto) | `--session restart` | ver [Pantalla y sesión](#pantalla-y-sesión-gráfica) |
| 25 | `modo` | En qué sesión arranca la consola y cuál hay ahora | `--session status` | `loginctl list-sessions`; `systemctl is-active sddm` |
| **Ficheros** | | | | |
| 31 | `backup` | Copia de seguridad de tu carpeta personal: guardar (eligiendo qué) o recuperar, también desde otro disco | `--backup`, `--restore [carpeta]` | ver [Copia de seguridad](#copia-de-seguridad-de-tu-carpeta-personal) |
| 32 | `copias` | Copias con el NAS (copiarNas): ver las de ahora y las últimas, pararlas | `copiarNas -e`, `copiarNas --parar` | — |
| 33 | `espacio` | Lo que ocupa cada carpeta (también el comando `espacio` y el botón derecho de Dolphin) | `--space [carpeta]` | `du -bsh -- */ .[!.]*/ \| sort -h` |
| **Diagnóstico** (solo mira) | | | | |
| 41 | `monitor` | Vigilar CPU, GPU, VRAM, RAM, swap, temperatura y qué gasta más | `--mem` | — (lee `/sys/class/drm/card*/device/mem_info_*`, `/proc/meminfo`, la temperatura del chip de `k10temp`/`amdgpu`…) |
| 42 | `anterior` | Lo mismo con el arranque anterior (tras un cuelgue o un apagado forzado) | `--check --boot -1` | `journalctl -k -b -1` |
| 43 | `revision` | Revisión completa de este arranque y guarda el informe | `--check` | `journalctl -k -b 0` y `journalctl -b 0` (la caja además los interpreta) |
| 44 | `kernel` | Vigilar el kernel en directo (Ctrl+C vuelve) | `--watch` | `sudo journalctl -k -f -n 0` |
| **Ajustes de la consola** | | | | |
| 51 | `ajustes` | Ver cómo están los ajustes y aplicar los que falten, uno a uno | `--setup --status`, `--setup` | — |
| 52 | `ajuste` | Cambiar un ajuste o un grupo (aunque ya esté hecho o dijeras que no) | `--setup --only vram,nas` | cada bloque, en [Ajustes](#ajustes-de-la-consola) |
| — | | Aplicar sin preguntar: la respuesta recomendada, o la tuya si ya habías dicho que sí a un bloque (sirve para dejar una instalación nueva como la anterior copiando `~/.config/ps5-bazzite-toolbox.conf`) | `--setup --all` | — |
| **Sistema y toolbox** | | | | |
| 61 | `actualizar` | Actualizar esta toolbox (muestra las novedades y pregunta) | `--self-update [v1.1.0]` | — |
| 62 | `linux` | Imagen: instalar otra versión de GitHub, volver a como estaba antes de actualizar (en pruebas) o guardar una copia | `--update [v1.8.4]`, `--rollback` | ver [Cambiar de versión](#cambiar-de-versión-de-la-imagen-y-volver-atrás) |
| 63 | `toolbox` | Instalarla como comando y en el menú de aplicaciones, o desinstalarla | `--install`, `--uninstall` | — |
| — | | Versión y ayuda | `--version`, `--help` | — |
| — | | Idioma de la interfaz (se guarda; va antes de las demás opciones) | `--lang es\|en` | — |

## Diagnóstico

Solo lee. Al final ofrece guardar el informe (sin contraseñas; ver [Ficheros](#ficheros-qué-usa-y-dónde-guarda-cada-cosa))
y repasa lo que ha dado problemas en esta consola:

- **Disco USB:** atascos (`timing out command`), resets, errores de E/S y espacio libre.
- **Gráfica:** reinicios de la GPU, errores de memoria, VRAM disponible.
- **Sistema:** cuelgues del kernel, procesos bloqueados, falta de memoria, programas que se cierran de golpe, si el
  arranque anterior terminó mal.
- **Temperatura y ventilador**, **red** (router, DNS, Wi-Fi, Bluetooth, NAS), **sesión gráfica** y el estado de cada
  bloque de ajustes.

**Vigilar en directo** (opción 41): cada 2 s muestra la carga de CPU (media y el hilo más cargado) y de GPU, VRAM, GTT
(RAM que la gráfica toma prestada), RAM y swap, todo como usado/total, la temperatura del chip (CPU y GPU son el mismo, con un solo
sensor) y los programas que más VRAM usan. La swap de Bazzite es zram (RAM comprimida): `2.5/4.3 GB (0.8)` son 2,5 GB en la swap que ocupan
0,8 GB de RAM. Con [swap en disco](#swapdisco) sale además lo que hay en el disco: `12.1/26.7 GB (4.0, 1.4)`. Al parar (Ctrl+C) resume los picos, dice si falta VRAM, RAM o las dos, si se llenó la swap y si el
límite es la GPU o un hilo de la CPU, y ofrece guardar cada medida en un CSV, con las mismas columnas que el del
monitor web.

## Pantalla y sesión gráfica

- **Recuperar la imagen** (6): pasar a otra consola virtual y volver hace que la gráfica vuelva a configurar la
  salida HDMI. No cierra nada.
- **Reiniciar la sesión** (7): `systemctl restart sddm` deja vivo el compositor anterior y la pantalla sigue en
  negro. La caja cierra primero las sesiones y el compositor, y luego arranca SDDM. A mano:
  ```sh
  sudo systemctl stop sddm
  loginctl list-sessions                      # y por cada sesión del seat0: sudo loginctl terminate-session <id>
  sudo pkill -u "$USER" -x 'gamescope|gamescope-wl|kwin_wayland|plasmashell'
  sudo systemctl start sddm
  ```
- **Escritorio / modo juego** (8, 9): cambia en qué sesión entra la consola al arrancar y la reinicia ya. El
  escritorio se fija con `/etc/sddm.conf.d/zzz-ps5-session.conf`; sin ese fichero entra en el modo juego, como viene
  la imagen. A mano:
  ```sh
  printf '[Autologin]\nUser=%s\nSession=plasma.desktop\n' "$USER" | sudo tee /etc/sddm.conf.d/zzz-ps5-session.conf  # escritorio
  sudo rm -f /etc/sddm.conf.d/zzz-ps5-session.conf                                                                 # modo juego
  ```

## Ajustes de la consola

Los ajustes van en **bloques**, y los bloques en **grupos** (`basic`, `performance`, `nas`, `games`, `desktop`; se aplican
en ese orden). Cada ajuste, al ofrecerse, explica **qué cambia, por qué y cómo deshacerlo**, y pregunta con una
respuesta recomendada (`[S/n]` = sí por defecto, `[s/N]` = no). Lo que depende de cada consola (disco, idioma, NAS…) lo
detecta o lo pregunta.

- **Opción 51** (`ajustes`) enseña el estado de cada bloque (✔ aplicado, ✘ pendiente, – no aplica en esta consola o
  «no aplicado (lo decidiste)») y luego pregunta si aplicar los pendientes, uno a uno. Sin menú: `--setup --status` solo
  lo enseña, `--setup` va por los pendientes.
- **Opción 52** (`--setup --only vram,nas`) vuelve a un bloque concreto, aunque ya esté aplicado o le dijeras que no:
  es la forma de cambiar un valor o deshacerlo. Lista los grupos con sus bloques, y sirve también un grupo entero
  (`--setup --only performance`).
- **Bloques con varias partes:** primero enseña sus partes (✔ hecha, · pendiente, – no aplica aquí) y luego pregunta
  por cada parte pendiente, con su propia explicación; un bloque de una sola parte pregunta una vez. Si lo pides por
  su nombre (`--only X` o la opción 52), las partes ya hechas se ofrecen otra vez (por defecto, no) para cambiar sus
  valores.
- **Tus respuestas** (idioma, VRAM, datos del NAS, lo que no quieres…) se guardan en
  `~/.config/ps5-bazzite-toolbox.conf`, y la próxima vez solo ofrece lo pendiente. Cada parte guarda su propia
  respuesta (`SKIP_<parte>`) con el nombre que tenía en los bloques anteriores a la 1.18.0, así que lo que dijiste
  antes y lo que ya está aplicado siguen contando. Decir que no a un bloque entero es decir que no a cada una de sus
  partes pendientes, y el estado enseña «no aplicado (lo decidiste)» cuando has rechazado todas.
- **Nombres:** `--only` y la opción 52 aceptan los nombres de los bloques, los de los grupos y los **nombres antiguos**
  (la 1.18.0 reagrupó los bloques): los de una parte ejecutan solo esa parte (`--only zram`, `--only bt`,
  `--only locale`, `--only hdmi`…); `cmdline` ejecuta `bootlang` y `usbquirk`; `atajos` ejecuta `exeactions` y `spacetool`;
  `brave` y `edge` ejecutan `navegadores`. `updates`, `wifi` y `cpufreq` ya no existen y lo dicen.
- **Venías de una versión anterior:** tus «no» se conservan: un «no» a `cmdline` pasa a `bootlang` y `usbquirk`; a
  `atajos`, a `exeactions` y `spacetool`; a `brave` y a `edge` a la vez, a `navegadores`; y a `hdmi`, `HDMI_KICK=off`.
  Tras actualizar, `vram` sale pendiente hasta que respondas la pregunta de la GTT.
- Algunos piden **reiniciar**, y los que tocan la memoria o la GPU, **apagar y arrancar con el cargador**
  (un reinicio, también el reinicio en caliente, no los cambia). Lo dice al final.

### Resumen

| Bloque | Qué hace | Recomendado | Reinicio |
|---|---|---|---|
| **Básico** (`basic`) | | | |
| [`language`](#language) | Idioma, teclado y zona horaria (sistema, escritorio y modo juego), también desde el arranque | sí | reiniciar |
| [`usbdisk`](#usbdisk) | Disco USB de arranque sin UAS (`usb-storage.quirks`) y sin consultas SMART de KDE | sí | reiniciar |
| [`controller`](#controller) | Recarga el Bluetooth si arranca sin adaptador (PS5 original) y mantiene activado el Bluetooth de Steam | sí | no |
| [`mouse`](#mouse) | Ratón más rápido en el modo juego (multiplicador de gamescope) | **no** (a tu gusto) | no |
| [`splash`](#splash) | Arranque sin la pantalla de carga (el logo), que una vez lo dejó colgado | sí (**no** en v3.4+: la imagen arregló su pantalla de carga) | reiniciar |
| [`kernelmsg`](#kernelmsg) | Menos mensajes del kernel en la pantalla de texto (la avalancha de «Salina poller») | sí (no aplica en v3.5+) | no |
| [`warmreboot`](#warmreboot) | Reinicio en caliente (sin pasar por el cargador), y `ps5-hdmi-kick` para recuperar la imagen si sale en negro | **no** (experimental) | no |
| **Rendimiento** (`performance`) | | | |
| [`vram`](#vram) | Memoria reservada para la gráfica y GTT de 12 GB (la gráfica puede tomar RAM prestada) | sí (**no** en v3.2+: la imagen pone las dos) | apagar |
| [`gpu40`](#gpu40) | Las 40 unidades de cálculo de la GPU en vez de 36 | **no** (pruébalo tú) | apagar |
| [`memory`](#memory) | Swap comprimida (zram) del tamaño de toda la RAM con `lz4`; swap en el disco detrás de ella; ajustes de memoria para emuladores pesados | zram sí (también en v3.2+); el resto **no** | reiniciar (zram) |
| [`fans`](#fans) | Control del ventilador y temperatura objetivo | sí (**no** con Oberon: solo queda el objetivo) | no |
| **NAS** (`nas`) | | | |
| [`nas`](#nas) | Con un NAS: monta la carpeta por SMB y enlaza las ROMs de EmuDeck/ES-DE; comando `copiarNas`; BIOS e imágenes de ES-DE desde el NAS | sí, si ya diste sus datos (BIOS e imágenes, no) | no |
| **Juegos y emuladores** (`games`) | | | |
| [`emulators`](#emulators) | Arregla el `es_systems.xml` que deja EmuDeck (y añade Citra); el mando de la PS5 en RPCS3 también en modo juego | sí | no |
| [`portproton`](#portproton) | Sincronización rápida y trazado de rayos para todos los juegos de PortProton; botón derecho de Dolphin sobre un `.exe` | sí | no |
| [`unifideck`](#unifideck) | Unifideck (Decky) vuelve a lanzar juegos de Windows con el Python 3.15 de esta imagen | sí, si tienes Unifideck | no |
| **Escritorio y extras** (`desktop`) | | | |
| [`trash`](#trash) | Papelera sin límite de tamaño (Dolphin ya no dice «la papelera está llena») | sí | no |
| [`firewall`](#firewall) | Arregla el cortafuegos, que arranca «fallido» por un módulo que falta en el kernel | sí | no |
| [`browsers`](#browsers) | Brave y Edge (Flatpak) sin pedir la contraseña de la Cartera de KDE, los que tengas instalados | **no** | no |
| [`space`](#space) | Botón derecho de Dolphin «ver lo que ocupa cada carpeta» y comando `espacio` | sí | no |
| [`monitorweb`](#monitorweb) | El monitor en directo en el navegador del móvil, siempre disponible | **no** | no |

**Quitado en la 1.18.0:** los bloques `updates` (solo servía a imágenes que no son bootc), `wifi` (solo a imágenes
anteriores a la v1.5.0; ya tampoco quita `module_blacklist=moal` de `cmdline.txt`) y `cpufreq` (las imágenes v2.11 o
posteriores ya ponen el `rate_limit_us` de `schedutil` a 10 ms ellas mismas; VivaLaVent, incidencia #53). Una instalación
antigua no estorba; para quitar la de `cpufreq`:
`sudo systemctl disable ps5-cpufreq-calm; sudo rm /usr/local/sbin/ps5-cpufreq-calm /etc/systemd/system/ps5-cpufreq-calm.service`.

Los comandos de cada ajuste son lo que hace la caja, con los valores por defecto; cámbialos por los tuyos.

### Básico (`basic`)

`--setup --only basic` repasa todo el grupo.

#### `language`

Idioma, teclado y hora del sistema, y los mismos ya desde el arranque. Tiene dos partes:

- `locale` — Idioma, teclado y zona horaria
- `bootlang` — Idioma y teclado desde el arranque

##### Idioma, teclado y zona horaria (`locale`)

<a id="locale"></a>

**Qué cambia:** idioma del sistema, teclado (consola, escritorio y modo juego), zona horaria y hora automática por red.
**Por qué:** la imagen viene en inglés, con teclado US y hora UTC. Además, el modo juego (gamescope) no lee el
teclado del sistema: con un teclado físico escribe como uno US (por ejemplo, no sale la @ al iniciar sesión en un
navegador) hasta que se le indica en `~/.config/environment.d`, que lee al arrancar. Y el escritorio KDE guarda su propio idioma en
`~/.config/plasma-localerc`, que se queda en inglés (`C.UTF-8`) aunque cambie el del sistema; lo que se abre desde el
escritorio también lo hereda (por ejemplo, el idioma que la caja pone a un juego al instalarlo desde Dolphin).
**Pregunta:** idioma (`es_ES.UTF-8`), teclado (`es`) y zona horaria (`Europe/Madrid`).

```sh
sudo localectl set-locale LANG=es_ES.UTF-8
sudo localectl set-keymap es
sudo localectl set-x11-keymap es
sudo timedatectl set-timezone Europe/Madrid
sudo timedatectl set-ntp true
mkdir -p ~/.config/environment.d
echo XKB_DEFAULT_LAYOUT=es > ~/.config/environment.d/90-ps5-bazzite-toolbox-keyboard.conf   # modo juego
kwriteconfig6 --file plasma-localerc --group Formats --key LANG es_ES.UTF-8            # escritorio
kwriteconfig6 --file plasma-localerc --group Translations --key LANGUAGE es_ES:es
```

**Deshacer:** los mismos comandos con otros valores; para el modo juego, borra ese fichero; para el escritorio, copia
encima el `~/.config/plasma-localerc.bak-*` que deja la caja. Steam tiene su propio idioma y zona horaria (ver
[Cosas que se hacen a mano](#cosas-que-se-hacen-a-mano)).

##### Idioma y teclado desde el arranque (`bootlang`)

<a id="cmdline"></a>

**Qué cambia:** añade `locale.LANG=…` y `vconsole.keymap=…` a `/efi/cmdline.txt` (las opciones con las que arranca el
kernel, una sola línea), con copia previa. Usa el idioma y el teclado de la parte `locale` (`es_ES.UTF-8` y `es` por
defecto).
**Por qué:** así los mensajes y la consola de texto salen en tu idioma y con tu teclado desde el arranque, no solo el
escritorio (las sesiones por SSH no leen los de `locale`).

```sh
sudo cp /efi/cmdline.txt /efi/cmdline.txt.bak-$(date +%Y%m%d-%H%M%S)
sudo sed -i 's/$/ locale.LANG=es_ES.UTF-8 vconsole.keymap=es/' /efi/cmdline.txt     # una sola línea; mira antes que no los tenga ya
```

**Deshacer:** quita `locale.LANG=…` y `vconsole.keymap=…` de `/efi/cmdline.txt` a mano (`sudo nano /efi/cmdline.txt`;
en imágenes bootc, después `sudo ps5-bootc-sync`). Cuenta tras reiniciar.
Las copias `cmdline.txt.bak-<fecha>` son solo de referencia: **no copies ninguna encima de `cmdline.txt`**. En las
imágenes bootc `cmdline.txt` lleva `ostree=/ostree/boot.N/<suma>`, y una copia antigua puede apuntar a un despliegue
que ya no existe (la consola no arrancaría).

#### `usbdisk`

Cuidados del disco USB del que arranca la consola. Tiene tres partes:

- `usbquirk` — Disco USB sin UAS
- `disk` — Sin consultas SMART de KDE
- `usbawake` — Disco USB de arranque siempre despierto

##### Disco USB sin UAS (`usbquirk`)

**Qué cambia:** `usb-storage.quirks=VID:PID:letras` en `/efi/cmdline.txt`, con copia previa, para el disco USB de
arranque: `u` = sin UAS, `m` = transferencias de 32 KB (solo si `u` no basta). Propone `u` para el Lexar ES3
(`21c4:0003`), `u` si este arranque ya tuvo errores UAS, y nada si no los hay. No aplica si no arrancas desde USB.
**Por qué:** algunos adaptadores USB-NVMe con UAS dan resets y errores de E/S.
**Pregunta:** las letras (`u`, `um`, o `-` para ninguna).

```sh
sudo cp /efi/cmdline.txt /efi/cmdline.txt.bak-$(date +%Y%m%d-%H%M%S)
lsusb                                          # el VID:PID de tu disco, p. ej. 21c4:0003
sudo sed -i 's/$/ usb-storage.quirks=21c4:0003:u/' /efi/cmdline.txt     # una sola línea; cambia el VID:PID por el tuyo
```

**Deshacer:** quita `usb-storage.quirks=…` de `/efi/cmdline.txt` a mano (`sudo nano /efi/cmdline.txt`; en imágenes
bootc, después `sudo ps5-bootc-sync`). Cuenta tras reiniciar. Las copias `.bak-*` son solo de referencia (ver
[`bootlang`](#cmdline)).

##### Sin consultas SMART de KDE (`disk`)

<a id="disk"></a>

**Qué cambia:** impide que el monitor de discos de KDE consulte el SMART del disco, y apaga `smartd`.
**Por qué:** algunos adaptadores USB-NVMe se quedan unos 60 s sin responder con esa consulta (la consola parece
colgada). Se pierden los avisos SMART de KDE. No aplica si no arrancas desde USB.

```sh
printf '%s\n' 'polkit.addRule(function (action, subject) {' \
  '    if (action.id == "org.kde.kded.smart.smartctl") return polkit.Result.NO;' '});' |
  sudo tee /etc/polkit-1/rules.d/50-ps5-no-kde-smart.rules
sudo systemctl restart polkit
sudo systemctl disable --now smartd.service
kwriteconfig6 --file kded6rc --group Module-smart --key autoload false
```

**Deshacer:** `sudo rm /etc/polkit-1/rules.d/50-ps5-no-kde-smart.rules; sudo systemctl restart polkit; sudo systemctl enable --now smartd`.

##### Disco USB de arranque siempre despierto (`usbawake`)

**Qué cambia:** una regla de udev, `/etc/udev/rules.d/99-zz-ps5-bazzite-toolbox-usb-awake.rules`, que pone
`power/control=on` en el dispositivo USB del que arranca la consola y en su disco. Lo aplica también en el momento,
sin reiniciar. Los demás dispositivos USB siguen con el ahorro de energía de la imagen. No aplica si no arrancas desde
USB, ni en imágenes que no duermen los discos USB (anteriores a la v3.5.11).
**Por qué:** desde la imagen v3.5.11, `99-ps5-usb-power.rules` deja dormir los discos USB (`usb-storage`) tras 2 s sin
uso. Con el sistema en ese disco, cada despertar puede dar un tirón. `xhci_pci.ps5_ariel_lpm=0` no lo evita: solo
apaga los estados U1/U2 del enlace.

```sh
lsusb                                          # el VID:PID de tu disco, p. ej. 21c4:0003
printf '%s\n' \
  'ACTION=="add|bind|change", SUBSYSTEM=="usb", ENV{DEVTYPE}=="usb_device", ATTR{idVendor}=="21c4", ATTR{idProduct}=="0003", TEST=="power/control", ATTR{power/control}="on"' \
  'ACTION=="add|change", SUBSYSTEM=="block", ENV{DEVTYPE}=="disk", KERNEL=="sd*", ATTRS{idVendor}=="21c4", ATTRS{idProduct}=="0003", TEST=="device/power/control", ATTR{device/power/control}="on"' |
  sudo tee /etc/udev/rules.d/99-zz-ps5-bazzite-toolbox-usb-awake.rules
sudo restorecon /etc/udev/rules.d/99-zz-ps5-bazzite-toolbox-usb-awake.rules
sudo udevadm control --reload                  # cuenta en el siguiente arranque; para ahora: echo on | sudo tee .../power/control
```

**Deshacer:** `sudo rm /etc/udev/rules.d/99-zz-ps5-bazzite-toolbox-usb-awake.rules` y reiniciar.

#### `controller`

Que el Bluetooth y el mando funcionen siempre. Tiene dos partes:

- `bt` — Bluetooth que se recupera solo
- `steambt` — Bluetooth de Steam siempre activado

##### Bluetooth que se recupera solo (`bt`)

<a id="bt"></a>

**Qué cambia:** instala `ps5-bt-guard`, un servicio que al arrancar y al despertar comprueba que el Bluetooth tiene
adaptador y, si no, recarga el driver `btusb` (hasta 2 veces). Solo en consolas con el chip IW620 (PS5 original).
**Por qué:** el IW620 a veces no responde a su primer reinicio y el Bluetooth arranca sin adaptador
(«No default controller available»); el `ps5-bt-revive` de la imagen no reconoce ese error. **No aplica** cuando el
`ps5-bt-revive` de la imagen ya trata la falta de `hci0` como cuelgue y recarga `btusb` (imágenes recientes), salvo que
ya tuvieras instalado `ps5-bt-guard` (entonces se sigue mostrando, para quitarlo).
**A mano:** `/usr/local/sbin/ps5-bt-guard` y `/etc/systemd/system/ps5-bt-guard.service` (función `apply_bt` del
script); lo que hace equivale a:

```sh
bluetoothctl list | grep -q '^Controller' || { sudo modprobe -r btusb; sleep 2; sudo modprobe btusb; }
```

**Deshacer:** `sudo systemctl disable ps5-bt-guard`. Si ni así vuelve: apagar y arrancar con el cargador.

##### Bluetooth de Steam siempre activado (`steambt`)

<a id="steambt"></a>

**Qué cambia:** instala un servicio de tu usuario, `ps5-steam-bt`, que corre antes de cada arranque del modo juego,
con Steam todavía cerrado. Si en la configuración de Steam (`~/.local/share/Steam/config/config.vdf`, `"System"` →
`"Bluetooth"` → `"Enabled"`) el Bluetooth está a `"0"`, lo pone a `"1"`. Si ya está activado, no toca nada.
**Por qué:** con el Bluetooth desactivado en Steam (Ajustes → Bluetooth), Steam apaga el adaptador cada vez que entra
al modo juego y el mando no conecta. Ocurre sin que lo toques cuando Bazzite reinicia Steam: si el modo juego se cae 5
veces seguidas, `gamescope-session-plus` vuelve a poner los ficheros base de Steam, pide iniciar sesión otra vez y deja
el Bluetooth desactivado. Se corrige antes de abrir Steam, porque con Steam abierto el cambio se pierde al cerrarse.
Sirve en cualquier PS5.
**A mano:** `~/.local/share/ps5-bazzite-toolbox/steam-bt-on.sh` y `~/.config/systemd/user/ps5-steam-bt.service`
(función `apply_steambt` del script); luego:

```sh
systemctl --user daemon-reload && systemctl --user enable ps5-steam-bt.service
journalctl --user -b -u ps5-steam-bt          # «switched on» si tuvo que activarlo
```

**Deshacer:** `systemctl --user disable ps5-steam-bt`, y borrar esos dos ficheros. Si quieres el Bluetooth apagado
en Steam, responde que no a esta parte: si no, se vuelve a activar en el siguiente arranque.

#### `mouse`

**Qué cambia:** escribe `~/.config/environment.d/91-ps5-bazzite-toolbox-mouse.conf` con
`GAMESCOPE_BIN="/usr/bin/gamescope --mouse-sensitivity N"`: el modo juego arranca gamescope multiplicando el movimiento
del ratón por N (lo eliges al aplicarlo; 1 = normal y quita el fichero). Cuenta la próxima vez que entres en el modo
juego (pasa al escritorio y vuelve).
**Por qué:** el modo juego no usa la velocidad ni la aceleración del ratón del escritorio; con un ratón o el touchpad de
un teclado inalámbrico, el cursor apenas avanza en una tele 4K. gamescope solo admite un multiplicador (sin
aceleración), y la sesión no tiene una variable para añadirle opciones, pero arranca lo que diga `GAMESCOPE_BIN`.
En el escritorio, la velocidad y la aceleración se cambian en Preferencias → Ratón y touchpad.

**Deshacer:** `rm ~/.config/environment.d/91-ps5-bazzite-toolbox-mouse.conf` (o aplica el bloque otra vez con `1`) y
vuelve a entrar en el modo juego.

#### `splash`

<a id="arranque"></a>

**Qué cambia:** quita la pantalla de carga (*plymouth*): añade `plymouth.enable=0 rd.plymouth=0` a
`/efi/cmdline.txt`, con copia previa. Solo pone el logo de Bazzite; sin ella se ve el texto del arranque.
**Por qué:** una vez dejó un arranque del Lexar parado 3 minutos (`plymouth-read-write.service`) hasta pulsar
`Ctrl+Alt+F3`, y no aporta nada.
**En la imagen v3.4 o posterior no se recomienda** (no por defecto): la imagen arregló su pantalla de carga
(`plymouth.ignore-serial-consoles` en v3.4.7 y el tema `spinner` en v3.4.8). Sigue disponible si prefieres ver el
texto del arranque.

**Lo que no toca, aunque retrase el arranque:**

- `cardwired`, el gestor de GPU de Bazzite para portátiles con dos gráficas: el modo juego lo espera ~10 s, pero
  arranca Steam con `cardwire launch`. Sin él, la sesión se cae, Bazzite reinicia Steam y se queda en el escritorio.
  Si una versión de prueba lo enmascaró, este bloque lo vuelve a activar.
- `ps5-hdmi-kick` corre después de llegar al modo juego.
- La espera a la red la necesita el montaje del NAS.
- Los segundos de los discos son el kernel detectando el USB.

**A mano:**

```sh
sudo cp /efi/cmdline.txt /efi/cmdline.txt.bak && sudo sed -i 's/$/ plymouth.enable=0 rd.plymouth=0/' /efi/cmdline.txt
systemd-analyze; systemd-analyze blame | head     # después de reiniciar: cuánto tarda y qué
```

**Deshacer:** quita `plymouth.enable=0 rd.plymouth=0` de `/efi/cmdline.txt` a mano (`sudo nano /efi/cmdline.txt`; en
imágenes bootc, después `sudo ps5-bootc-sync`). Las copias `.bak-*` son solo de referencia (ver
[`bootlang`](#cmdline)).

#### `kernelmsg`

<a id="consola"></a>

**Qué cambia:** pone `kernel.printk = 4 4 1 7` en `/etc/sysctl.d/20-consola-silenciosa.conf` (con sudo) y lo aplica ya
con `sudo sysctl -w kernel.printk="4 4 1 7"`.
**Por qué:** el kernel de la PS5 escribe `Salina poller: lock busy, rescheduling` (nivel info) unas 390 veces por minuto
con un DualSense conectado por Bluetooth. Con el nivel de consola en 7 llenan la consola de texto que ves cuando
gamescope pierde la pantalla. Los mensajes siguen en el diario (`journalctl -k`); solo sale menos por pantalla.
Hecho cuando el fichero tiene ese valor y `/proc/sys/kernel/printk` empieza por 4.
**No aplica en la imagen v3.5 o posterior:** ahí el mensaje es `pr_debug` (no sale) y `quiet` deja el nivel de consola
en 4, salvo que ya lo tuvieras aplicado (entonces se sigue mostrando, para quitarlo). El diagnóstico solo cuenta los
mensajes «Salina poller» en imágenes anteriores.

**Deshacer:** `sudo rm /etc/sysctl.d/20-consola-silenciosa.conf` y reinicia.

#### `warmreboot`

<a id="hdmi"></a>

**Qué cambia:** activa el reinicio en caliente de la imagen: al reiniciar (desde Steam, el escritorio o
`sudo reboot`) vuelve directo a Linux sin pasar por la PS5 ni por el cargador. Con el reinicio en caliente activado,
ofrece también (sí por defecto) instalar `ps5-hdmi-kick`; la respuesta se guarda como `HDMI_KICK`. (Antes era el bloque
`hdmi`: `--only hdmi` sigue funcionando por su nombre.)
**Por qué no se recomienda:** es experimental. En algunas consolas la imagen sale en negro o corrupta tras el
reinicio (para eso está `ps5-hdmi-kick`, más abajo), y en la PS5 original el Bluetooth a veces no vuelve. Un kernel nuevo
siempre necesita apagar y arrancar con el cargador. Desde la imagen v3.0, la dirección Bluetooth solo de Linux existe
solo en la PS5 Pro; en la original y la Slim el emparejamiento con la PS5 es siempre compartido.

```sh
ps5-warm-reboot on          # estado: ps5-warm-reboot status
```

**`ps5-hdmi-kick`:** un servicio que una vez por arranque, cuando aparece el modo juego o el escritorio, cambia a la
consola 2 y vuelve (lo mismo que la opción 23). Tras un reinicio en caliente, el HDMI a veces sale en negro aunque todo
funcione.
**A mano:** dos ficheros, `/usr/local/sbin/ps5-hdmi-kick` (el script: espera a `gamescope-wl` o `kwin_wayland`,
5 s más, `chvt 2`, 3 s, `chvt` a la consola de antes) y `/etc/systemd/system/ps5-hdmi-kick.service` (un `oneshot`
después de `graphical.target`). Están en la función `apply_hdmi` del script; luego:

```sh
sudo systemctl daemon-reload && sudo systemctl enable ps5-hdmi-kick.service
journalctl -b -u ps5-hdmi-kick                 # lo que hizo en este arranque
```

**Deshacer:** `ps5-warm-reboot off` y `sudo systemctl disable ps5-hdmi-kick`.

### Rendimiento (`performance`)

`--setup --only performance` repasa todo el grupo.

#### `vram`

**Qué cambia:** dos cosas que van juntas:

- **La VRAM**, la memoria reservada para la gráfica, en `/efi/vram.txt` (bytes en hexadecimal). Ofrece 2, 4, 5, 6 y 8 GB
  (0,5 GB se puede escribir a mano), en pasos de 256 MB; recomienda 4 GB. Con menos de 4 GB pide confirmación, porque la
  imagen lo desaconseja. Lo que se reserva para la gráfica deja de estar disponible como RAM.
- **La GTT**, cuánta RAM normal puede prestarle Linux a la gráfica cuando la VRAM se llena. Después de elegir la VRAM
  pregunta (sí por defecto) si añadir `ttm.pages_limit=3145728 ttm.page_pool_size=3145728` a `/efi/cmdline.txt`, con copia
  previa (`cmdline.txt.bak-<fecha>`). Son 12 GB: la gráfica puede tomar prestada RAM hasta ese límite; sin ello, el
límite
  del kernel es la mitad de la RAM. **No reserva nada**: solo usa la RAM que el juego necesita. La respuesta se guarda
  como `VRAM_GTT=on|off`; el bloque cuenta como aplicado solo con los parámetros `ttm`, salvo que hayas dicho que no.

**En la imagen v3.2 o posterior las dos cosas las pone la imagen** y el bloque **no se recomienda** (no por defecto):
`ps5-first-boot` pone 2 GB de VRAM una vez por instalación (marcas en `/var/lib/ps5-bazzite-deck/`) y las opciones del
kernel de la imagen dan una GTT de 10 GB (`ttm.pages_limit=2621440`). Ahí recomienda los 2 GB de la imagen, no pide
confirmación por debajo de 4 GB, da por buena la GTT de la imagen y, si pides 12 GB (no por defecto), solo escribe
`ttm.pages_limit=3145728`, nunca `ttm.page_pool_size`: `ps5-kargs-restore` y `ps5-bootc-sync` respetan tu valor en vez
del de la imagen.

**Por qué (imágenes anteriores a la v3.2):** con 512 MB, los juegos DX12/UE5 se caen con *Not enough memory*. Desde la
imagen v3.0.2, el modo juego se guarda 512 MiB de VRAM para su propia imagen, así que un juego que llena la VRAM ya
no lo tira (*Failed to pin framebuffer*). Por eso **4 GB de VRAM + 12 GB de GTT** bastan para juegos de PC pesados y dejan
mucha más RAM a los emuladores que 6 GB. Medido: un juego de PC pesado de Unreal Engine, 40 minutos con la VRAM llena y
hasta 1,4 GB desbordados a la GTT, sin cierres; un emulador de Switch 2 aguantó más de 2 h antes de los tirones de
memoria, frente a ~35 min con 6 GB.
**Pregunta:** cuánta VRAM (`4`, `4G`, `1536M`…) y si poner la GTT a 12 GB.

```sh
[ -f /efi/vram.txt.orig ] || sudo cp /efi/vram.txt /efi/vram.txt.orig
echo 0x100000000 | sudo tee /efi/vram.txt      # 4 GB (2 GB = 0x80000000, 6 GB = 0x180000000, 8 GB = 0x200000000)
sudo cp /efi/cmdline.txt /efi/cmdline.txt.bak-$(date +%Y%m%d-%H%M%S)
grep -q ttm.pages_limit /efi/cmdline.txt || sudo sed -i -E 's/[[:space:]]*$/ ttm.pages_limit=3145728 ttm.page_pool_size=3145728/' /efi/cmdline.txt
```

**Deshacer:** `sudo cp /efi/vram.txt.orig /efi/vram.txt` y quita `ttm.pages_limit=…` y `ttm.page_pool_size=…` de
`/efi/cmdline.txt` a mano; en v3.2+ vuelve a poner en su lugar el `ttm.pages_limit=2621440` de la imagen (en bootc,
después `sudo ps5-bootc-sync`). Las copias `.bak-*` son solo de referencia (ver [`bootlang`](#cmdline)). Cuenta solo
tras **apagar** y arrancar con el cargador.

#### `gpu40`

**Qué cambia:** `amdgpu.ps5_cu_unlock=3` en `/efi/cmdline.txt`: la GPU usa sus 40 unidades de cálculo en vez de las
36 que activa Sony (unas 11 % más). Solo PS5 original y Slim (en la Pro ya están todas activas).
**Por qué no se recomienda:** es la «lotería del silicio». En muchas consolas funcionan, pero en otras salen
puntitos verdes u otros fallos gráficos, un tinte morado o cuelgues. Pruébalo un buen rato con juegos exigentes;
si ves algo raro, vuelve a 36. El diagnóstico avisa si hay fallos de la GPU con las 40 activas. Las
actualizaciones de la imagen respetan la opción.
**Pregunta:** 40 o 36.

```sh
sudo cp /efi/cmdline.txt /efi/cmdline.txt.bak-$(date +%Y%m%d-%H%M%S)
grep -q ps5_cu_unlock /efi/cmdline.txt || sudo sed -i -E 's/[[:space:]]*$/ amdgpu.ps5_cu_unlock=3/' /efi/cmdline.txt   # 40
sudo sed -i -E 's/ *amdgpu\.ps5_cu_unlock=[0-9]+//' /efi/cmdline.txt               # 36
sudo dmesg | grep active_cu_number                                                # tras arrancar: 40 o 36
```

**Deshacer:** opción 52 → `gpu40` y elegir 36 (o quita `amdgpu.ps5_cu_unlock=3` de `/efi/cmdline.txt` a mano; en
imágenes bootc, después `sudo ps5-bootc-sync`). Cuenta solo tras **apagar** y arrancar con el cargador.

#### `memory`

Cómo se reparte y se aguanta la RAM cuando un juego o un emulador la llena. Tiene tres partes:

- `zram` — Tamaño y compresor de la zram
- `swapdisco` — Swap en el disco
- `memoria` — Ajustes de memoria para emuladores pesados

##### Tamaño y compresor de la zram (`zram`)

<a id="zram"></a>

**Qué cambia:** la swap zram (memoria que se comprime dentro de la propia RAM cuando falta), en dos cosas:
- **Tamaño:** toda la RAM, cuando Bazzite pone la mitad.
- **Compresor:** el algoritmo con el que comprime. Bazzite usa `zstd`; la caja propone `lz4`.

Va en un fichero aparte (`/etc/systemd/zram-generator.conf.d/90-ps5-bazzite-toolbox.conf`), sin tocar el de Bazzite.
Cuenta tras reiniciar, también con el reinicio en caliente: la zram se crea en cada arranque.

**En la imagen v3.2 o posterior también se recomienda.** La imagen trae su propio diseño de memoria: la zram de
Bazzite (la mitad de la RAM, `zstd`) con un fichero de swap de 10 GB por debajo (`/var/swap/swapfile`, `ps5-swapfile`),
que convierte un cierre por falta de memoria en lentitud. Medido en una PS5 original (v3.5.12, arranque por USB) con un
emulador pesado: la zram de la mitad se llenó a los 20-25 min y desbordó al fichero del disco USB (tirones de hasta
1,4 s); con `zram-size = ram` y `lz4`, 84 min sin tocar el disco
([VivaLaVent #214](https://github.com/VivaLaVent/ps5-bazzite-deck/issues/214)). El fichero de la imagen se queda debajo
como reserva; para apagarlo: `sudo touch /etc/ps5-bazzite-deck/swap-off`.

**Por qué el tamaño:** los juegos grandes la llenan y, sin swap libre, el sistema los cierra. La zram no reserva nada:
solo gasta RAM con lo que de verdad guarda.

**Por qué el compresor:** la zram comprime justo cuando se acaba la RAM, que normalmente es jugando, y mientras
comprime, el programa que pidió memoria espera. Con un juego que va justo de memoria eso se nota como tirones.

| Compresor | Velocidad | Cuánto guarda | Para qué |
|---|---|---|---|
| **`lz4`** (recomendado) | muy rápido: varias veces más que `zstd` al comprimir y descomprimir | menos: ~1,7–2 a 1 | **Jugar**, sobre todo emuladores y juegos que llenan la RAM: los tirones por memoria casi desaparecen |
| `zstd` (el de Bazzite) | más lento | más: ~2,5–3 a 1 | Escritorio con muchas cosas abiertas y la CPU sobrada: cabe más en la misma RAM |
| `lzo-rle` (el del kernel) | rápido, algo menos que `lz4` | parecido a `lz4` | Alternativa a `lz4` |

Medido en una PS5 con 4 GB de VRAM y Lichii (Switch 2) a 0,5x, con la RAM llena:

| | `zstd` | `lz4` |
|---|---|---|
| Caídas a 2–5 FPS jugando | una cada ~25 s (al hablar con personajes, al girar) | ninguna en 3,5 minutos (solo al entrar en el mundo) |
| RAM libre de media | 54 MB | 458 MB |
| Lo guardado en la zram | ~2,5–3 a 1 | 5,3 GB en 3,1 GB de RAM (1,7 a 1) |

`lz4` guarda menos, así que la zram ocupa algo más de RAM, pero comprime tan rápido que el juego deja de esperar.
Si con `lz4` se te cierra algún programa por falta de memoria, súbele el tamaño a la zram o añade
[swap en disco](#swapdisco).

**Pregunta:** tamaño (`ram` = toda, `ram / 2` = lo de Bazzite, o en MB) y compresor (`lz4`, `zstd` o `lzo-rle`;
comprueba que el kernel lo tenga). Si encuentra `91-lz4.conf` (la prueba a mano de antes de esta opción), lo borra:
esta parte ya lo cubre.

```sh
sudo mkdir -p /etc/systemd/zram-generator.conf.d
printf '[zram0]\nzram-size = ram\ncompression-algorithm = lz4\n' | sudo tee /etc/systemd/zram-generator.conf.d/90-ps5-bazzite-toolbox.conf
sudo reboot
cat /sys/block/zram0/comp_algorithm     # tras reiniciar: el que va entre [corchetes] es el que usa
```

**Deshacer:** `sudo rm /etc/systemd/zram-generator.conf.d/90-ps5-bazzite-toolbox.conf` y reiniciar (vuelve a la
mitad de la RAM con `zstd`). Para cambiar solo el compresor: opción 52 → `zram`.

##### Swap en el disco (`swapdisco`)

<a id="swapdisco"></a>

**Qué cambia:** crea un fichero de swap en el disco (`/var/swapfile`) con **prioridad 10**, detrás de la zram
(prioridad 100), y lo deja activo en cada arranque con una línea en `/etc/fstab`. La zram se sigue usando primero: el
disco solo entra cuando la zram se ha llenado.
**Por qué:** con la zram llena, si un programa pide más memoria el kernel lo cierra («escasez de memoria evitada»).
Con swap en disco, el juego va más lento en esos picos, pero sigue. Probado con Lichii (Switch 2) y un juego que
pide más de 14 GB: sin ella se cerraba a los 9 minutos; con ella siguió, y el disco solo recogió el pico.
**Riesgo:** si el sistema va en un disco USB y se escribe mucho en la swap, los atascos del USB pueden congelar todo
el sistema unos segundos. Por eso no se aplica por defecto: úsalo si se te cierran juegos por memoria, y quítalo si
notas el ratón congelado. El monitor ([opción 41](#diagnóstico) y [web](#monitorweb)) dice cuánto se usó del disco.
**Pregunta:** tamaño en GB (8, 16, 24 o 32; 16 recomendado; 0 = quitarla). Comprueba que queden 20 GB libres más.
**SELinux:** un fichero creado con `dd` no lleva la etiqueta `swapfile_t` y, con SELinux activo, puede que la swap no se
active al arrancar. El bloque se la pone (`chcon -t swapfile_t`, como hace el `ps5-swapfile` de la imagen con la suya),
también a una swap creada por una versión anterior de la caja, y solo la da por aplicada con la etiqueta.
**No aplica en la imagen v3.2 o posterior**, salvo que ya la tuvieras aplicada (entonces se sigue mostrando, para
quitarla): la imagen tiene su propio fichero de swap de 10 GB (`/var/swap/swapfile`) por debajo de la zram;
`sudo touch /etc/ps5-bazzite-deck/swap-off` lo apaga.

```sh
sudo dd if=/dev/zero of=/var/swapfile bs=1M count=16384 status=progress   # en btrfs: sudo btrfs filesystem mkswapfile --size 16g /var/swapfile
sudo chmod 600 /var/swapfile && sudo mkswap /var/swapfile
sudo chcon -t swapfile_t /var/swapfile                 # SELinux
sudo swapon -p 10 /var/swapfile
printf '# ps5-bazzite-toolbox (bloque swapdisco)\n/var/swapfile none swap defaults,pri=10,nofail 0 0\n' | sudo tee -a /etc/fstab
```

**Deshacer:** opción 52 → `swapdisco` con tamaño 0, o `sudo swapoff /var/swapfile`, borrar sus dos líneas de
`/etc/fstab` y `sudo rm /var/swapfile`.

##### Ajustes de memoria para emuladores pesados (`memoria`)

<a id="memoria"></a>

**EN PRUEBAS.** Ajustes de memoria de Linux para emuladores que llenan la RAM (Lichii, CheezyEmu,
Eglantine). Vienen de la guía de [lichii-bc250](https://github.com/lethevimlet/lichii-bc250) («Step 1»), medidos en una AMD
BC-250, que lleva el mismo chip que la PS5 y también usa Bazzite. Solo lo que sirve en la PS5: la zram y la swap en disco
son las dos partes de arriba, y nada del overclock ni de la reserva de memoria de la placa.
**Qué cambia:** pregunta cada uno por separado y lo escribe en su propio fichero (sobreviven a las actualizaciones de bootc):

| Ajuste | Bazzite | Aquí | Por qué |
|---|---|---|---|
| `vm.swappiness` | 180 | 10 | No mandar el juego al intercambio mientras quede RAM libre: al recuperarlo se congela segundos |
| `vm.compaction_proactiveness` | 20 | 100 | La GPU pide bloques de 2 MB; con la memoria troceada el núcleo libera sitio mandando el juego al intercambio. Gasta algo de CPU |
| `vm.watermark_scale_factor` | 125 | 300 | Tener RAM libre por adelantado para las cargas de zona grandes (una zona grande puede pedir ~3 GB en 30 s). En la BC-250, congelones de 6–14 s bajaron a 3–4 s |
| systemd-oomd en tu sesión | — | 80 % durante 20 s | Si la presión de memoria se queda tan alta, cerrar lo que la provoca en vez de dejar la consola colgada. Puede cerrar más que el juego (Steam) |

**Por qué en pruebas:** en una PS5 original con 4 GB de VRAM y los cuatro ajustes puestos, un emulador de Switch 2
aguantó más de 2 h sin tirones de memoria y la presión no pasó del 7 %. Antes (VRAM 6 GB, ~8,7 GB de RAM para Linux,
lichii-bc250 v21) la carga de zona más grande tuvo la presión al 3,5 % como mucho y 8 GB en la swap. Aún no se ha comparado
con los valores de Bazzite en la misma partida. Por eso no se aplica por defecto. En la imagen v3.2 o posterior la
imagen tiene su propio diseño de memoria (2 GB de VRAM, GTT de 10 GB, zram y su fichero de swap): esto es una
alternativa que tampoco se ha comparado con él.

```sh
printf 'vm.swappiness = 10\n' | sudo tee /etc/sysctl.d/99-ps5-memoria-swappiness.conf
printf 'vm.compaction_proactiveness = 100\n' | sudo tee /etc/sysctl.d/99-ps5-memoria-compaction.conf
printf 'vm.watermark_scale_factor = 300\n' | sudo tee /etc/sysctl.d/99-ps5-memoria-watermark.conf
sudo sysctl --system
sudo mkdir -p /etc/systemd/system/user@.service.d
printf '[Service]\nManagedOOMMemoryPressure=kill\nManagedOOMMemoryPressureLimit=80%%\nManagedOOMMemoryPressureDurationSec=20s\n' | sudo tee /etc/systemd/system/user@.service.d/99-ps5-memoria-oomd.conf
sudo systemctl daemon-reload    # la red de seguridad vigila tu sesión desde el próximo inicio de sesión
```

**Deshacer:** `sudo rm /etc/sysctl.d/99-ps5-memoria-*.conf /etc/systemd/system/user@.service.d/99-ps5-memoria-oomd.conf`,
`sudo systemctl daemon-reload` y reiniciar.

#### `fans`

**Qué cambia:** quién controla el ventilador, y a qué temperatura apunta (60–85 °C; la de fábrica, 80 °C, es
silenciosa pero caliente). Dos formas, y la caja usa solo una:

- **perf**: `ps5-perf`, el que trae la imagen (v1.5.0 o posterior). Nada que instalar y se actualiza con la imagen.
  ```sh
  sudo systemctl disable --now ps5fan.service ps5boost.service      # por si estaba la otra forma
  echo 'FAN_TARGET=70' | sudo tee -a /etc/ps5-bazzite-deck/perf.conf    # solo si quieres otro objetivo
  ps5-perf on && sudo systemctl enable ps5-perf.service
  ```
- **tools**: `ps5fan` y `ps5boost` de [ps5-linux-tools](https://github.com/ps5-linux/ps5-linux-tools) (la caja
  usa la revisión `f1fa98a`, la que se revisó). `ps5fan` enciende el control del ventilador de la propia consola;
  si eliges otro objetivo, `ps5-perf` solo pone esa temperatura (sin su boost de CPU, `CPU_BOOST=0`).
  ```sh
  sudo dnf5 install -y gcc make git
  git clone https://github.com/ps5-linux/ps5-linux-tools ~/ps5-linux-tools
  git -C ~/ps5-linux-tools checkout f1fa98a
  (cd ~/ps5-linux-tools && sudo ./install.sh)
  sudo systemctl enable --now ps5fan.service ps5boost.service
  ```

**La temperatura objetivo según la imagen:**

| Imagen | Cómo se fija | Cuándo cuenta |
|---|---|---|
| hasta v2.7.x | `FAN_TARGET` en `perf.conf`, que aplica `ps5-perf` (`/sys/…/ps5-fan/target_temp`) | al momento |
| v2.8 | no se puede: Linux no toca el objetivo (91 °C de Sony) | — |
| **v2.8.1 y posteriores** | parámetro de arranque **`ps5_fan.target=NN`** en `/efi/cmdline.txt` (40 a 91; sin él, 80 °C; `0` = el de Sony) | **desde el siguiente reinicio** |

La caja detecta cuál tiene tu imagen (en v2.8.1+ existe `/sys/module/ps5_fan/parameters/target`, que enseña el valor
en uso) y en v2.8.1+ escribe el parámetro con copia previa de `cmdline.txt`. A mano:

```sh
sudo sed -i 's/$/ ps5_fan.target=75/' /efi/cmdline.txt     # y reinicia
cat /sys/module/ps5_fan/parameters/target                   # el objetivo en uso
```

**Con Oberon** (v3.4.10+, PS5 original y Slim; se detecta por `/sys/module/mp1/parameters/oberon_supported` = `Y` o por
`ps5-perf status` con `governors: oberon`): el gobernador de la imagen da las frecuencias al firmware de la PS5 cuando
hay carga y `ps5-perf` ya no tiene encendido/apagado, así que los modos perf y tools no aplican y el bloque **no se
recomienda** (no por defecto). El modo tools no se ofrece nunca: `ps5boost` pone CPU/GPU al máximo y pelea con Oberon y
con el ahorro de reloj de la GPU; si `ps5fan`/`ps5boost` estaban activados, el bloque queda pendiente y los desactiva.
Solo queda el objetivo del ventilador (`ps5_fan.target=`), mientras la imagen lo tenga (la v3.5.12 lo tiene).

**Pregunta:** perf o tools (si la imagen trae `ps5-perf` y no hay Oberon), y la temperatura objetivo (60–85 °C hasta
v2.7.x; 60–91 en v2.8.1+).
**Deshacer:** perf → `ps5-perf off`; tools → `sudo systemctl disable --now ps5fan ps5boost`; objetivo → vacío en el
bloque (vuelve a los 80 °C de fábrica; en v2.8.1+ quita `ps5_fan.target=` de `cmdline.txt`; a mano, quítalo tú y en
bootc ejecuta `sudo ps5-bootc-sync`). Las copias `.bak-*` son solo de referencia (ver [`bootlang`](#cmdline)).

### NAS (`nas`)

`--setup --only nas` repasa todo el grupo.

#### `nas`

Si tienes un NAS, aquí se pregunta todo lo que se puede hacer con él (solo hace falta dar sus datos una vez). Tiene cuatro partes:

- `nas` — Montar el NAS y usar sus ROMs
- `copiar` — El comando copiarNas y el enlace ~/NAS
- `bios` — BIOS de los emuladores desde el NAS
- `media` — Imágenes y vídeos de ES-DE desde el NAS

##### Montar el NAS y usar sus ROMs (`nas`)

**Qué cambia:** monta una carpeta compartida de un NAS por SMB en `/var/mnt/nas` (al primer acceso, y sin bloquear
el arranque si el NAS está apagado) y hace que `~/Emulation/roms` de EmuDeck apunte a las ROMs del NAS. La carpeta
local se queda como `~/Emulation/roms.local`. Si ya tienes un montaje SMB en `/etc/fstab`, lo reutiliza. Necesita
EmuDeck instalado.
**Por qué:** ROMs compartidas con otros equipos (p. ej. una Steam Deck), sin copiarlas.
**Pregunta:** IP del NAS, carpeta compartida, usuario y su contraseña (que se guarda en un fichero solo legible por
root), y la ruta de las ROMs dentro de la compartida (`Emulation/roms`). Si el NAS tiene BIOS, ofrece copiar las que
falten.

```sh
rpm -q cifs-utils || sudo dnf5 install -y cifs-utils
printf 'username=USUARIO\npassword=CONTRASEÑA\n' | sudo tee /etc/samba/nas-USUARIO.cred >/dev/null
sudo chmod 600 /etc/samba/nas-USUARIO.cred
sudo mkdir -p /var/mnt/nas
echo "//IP/COMPARTIDA /var/mnt/nas cifs credentials=/etc/samba/nas-USUARIO.cred,uid=$(id -u),gid=$(id -g),vers=3.0,iocharset=utf8,_netdev,nofail,noauto,x-systemd.automount,x-systemd.mount-timeout=15 0 0" | sudo tee -a /etc/fstab
sudo systemctl daemon-reload && sudo systemctl restart remote-fs.target
mv ~/Emulation/roms ~/Emulation/roms.local
ln -s /var/mnt/nas/Emulation/roms ~/Emulation/roms
flatpak override --user --filesystem=/var/mnt/nas          # que los emuladores (Flatpak) lo vean
```

**Deshacer:** `rm ~/Emulation/roms && mv ~/Emulation/roms.local ~/Emulation/roms`, y quitar la línea de `/etc/fstab`.

##### El comando copiarNas y el enlace ~/NAS (`copiar`)

<a id="copiar"></a>

**Qué cambia:** instala el comando `copiarNas` (`/usr/local/bin/copiarNas`) y el enlace `~/NAS` a la carpeta
compartida del NAS. La dirección la da dónde está cada ruta; las del NAS se escriben con `~/NAS/...` (Tab las
autocompleta) o `nas:RUTA` (relativa a la carpeta compartida):

```sh
copiarNas nas:juegos/X ~/Games          # del NAS a la PS5
copiarNas nas:juegos/X                  # del NAS a la carpeta actual
copiarNas ~/Descargas/X nas:juegos      # de la PS5 al NAS
copiarNas -e                            # las copias en marcha y las últimas; sigue la que está en marcha
copiarNas --parar                       # para las copias en marcha
copiarNas --apagar nas:juegos/X ~/Games # copia y apaga la consola al terminar
copiarNas --apagar                      # apaga al terminar las copias que ya están en marcha
copiarNas --no-apagar                   # anula ese apagado
```

Mide lo que hay que copiar, mira el espacio libre en el destino y pregunta (`-s`: sin preguntar). Después `rsync`
corre como unidad de usuario de systemd con la **prioridad de disco más baja** (`IOSchedulingClass=idle`,
`Nice=10`; `-n`: prioridad normal): solo usa el disco cuando nada más lo necesita. La copia sigue aunque cierres la
terminal o pases al modo juego; Ctrl+C solo deja de mirar el progreso. Repetirla sigue donde iba (`--partial`; lo
que ya está igual se salta). Hacia el NAS se saltan los enlaces (SMB no los guarda). Cada copia deja un registro en
`~/.local/share/ps5-bazzite-toolbox/copias/` (las 30 últimas). Como `cp -r`: `carpeta` copia la carpeta dentro del
destino, `carpeta/` solo lo que tiene dentro. Necesita la parte `nas` (de este mismo bloque).
**Por qué:** con un disco USB, una copia grande (FileZilla, Dolphin) lo satura y el sistema se queda pillado a
ratos; y las ventanas del escritorio se cierran al pasar al modo juego, cortando la copia.

**Deshacer:** `sudo rm /usr/local/bin/copiarNas; rm ~/NAS`.

##### BIOS de los emuladores desde el NAS (`bios`)

<a id="bios"></a>

**Qué cambia:** `~/Emulation/bios` pasa a apuntar a la carpeta de BIOS del NAS (`Emulation/bios`; la crea si no
existe). Si tienes BIOS locales que no están en el NAS, ofrece copiarlas antes (sin sobrescribir nada allí). La
carpeta local queda como `~/Emulation/bios.local`. Necesita la parte `nas` (de este mismo bloque).
**Por qué:** una sola copia de las BIOS para todos los equipos.

```sh
cp -rn ~/Emulation/bios/. /var/mnt/nas/Emulation/bios/        # las que falten en el NAS
mv ~/Emulation/bios ~/Emulation/bios.local
ln -s /var/mnt/nas/Emulation/bios ~/Emulation/bios
```

**Deshacer:** `rm ~/Emulation/bios && mv ~/Emulation/bios.local ~/Emulation/bios`.

##### Imágenes y vídeos de ES-DE desde el NAS (`media`)

<a id="media"></a>

**Qué cambia:** la carpeta de imágenes de ES-DE (la de `MediaDirectory` en `~/ES-DE/settings/es_settings.xml`, o
`~/ES-DE/downloaded_media`) pasa a apuntar a la del NAS (`Emulation/downloaded_media`). No copia nada ni toca la
configuración de ES-DE; con ES-DE cerrado. La local queda como `<carpeta>.local`. Necesita la parte `nas` (de este mismo bloque).
**Por qué:** capturas, carátulas y vídeos descargados una vez para todos los equipos.

```sh
mv ~/ES-DE/downloaded_media ~/ES-DE/downloaded_media.local
ln -s /var/mnt/nas/Emulation/downloaded_media ~/ES-DE/downloaded_media
```

**Deshacer:** `rm ~/ES-DE/downloaded_media && mv ~/ES-DE/downloaded_media.local ~/ES-DE/downloaded_media`.

### Juegos y emuladores (`games`)

`--setup --only games` repasa todo el grupo.

#### `emulators`

Arreglos para los emuladores. Tiene dos partes:

- `esde` — Lista de sistemas de ES-DE (y Citra)
- `rpcs3` — Mando de la PS5 en RPCS3

##### Lista de sistemas de ES-DE (y Citra) (`esde`)

<a id="esde"></a>

**Qué cambia:** arregla `~/ES-DE/custom_systems/es_systems.xml`, que EmuDeck deja con rutas de Windows
(`\…_libretro.dll` en vez de `/…_libretro.so`) y una etiqueta rota (`< command>`). Si tienes Citra (AppImage en
`~/Applications` o Flatpak), añade «Citra (Standalone)» a Nintendo 3DS. Comprueba que el XML sigue siendo válido;
si no, deja la copia. Con ES-DE cerrado.
**Por qué:** sin esto, 3DS (y otros) fallan con *citra_libretro.dll*. EmuDeck puede volver a escribir el fichero al
actualizarse: repite el bloque.

```sh
f=~/ES-DE/custom_systems/es_systems.xml
cp "$f" "$f.bak-$(date +%Y%m%d-%H%M%S)"
sed -i -e 's#%CORE_RETROARCH%\\\([A-Za-z0-9_]*\)_libretro\.dll#%CORE_RETROARCH%/\1_libretro.so#g' -e 's#< command>#</command>#g' "$f"
# Citra: en el bloque de n3ds, antes de <platform>n3ds</platform>, añade
#   <command label="Citra (Standalone)">%EMULATOR_CITRA% %ROM%</command>
```

Luego, en ES-DE: Otros ajustes → Emuladores alternativos → Nintendo 3DS → Citra (Standalone).
**Deshacer:** copia encima el `es_systems.xml.bak-<fecha>` más reciente.

##### Mando de la PS5 en RPCS3 (`rpcs3`)

<a id="rpcs3"></a>

**Qué cambia:** en la configuración de mandos de RPCS3 (`~/.config/rpcs3/input_configs/global/Default.yml`, o la del
Flatpak), el jugador 1 pasa del gestor **Evdev** sobre un DualSense al gestor **DualSense** propio de RPCS3, con la misma
distribución de botones (dispositivo `"DualSense Pad #1"`, entre comillas: sin ellas, el `#` se lee como comentario y
RPCS3 no encuentra el mando). Deadzones, luz y vibración no se tocan. Con RPCS3 cerrado; guarda copia
(`Default.yml.bak-evdev-<fecha>`). Solo si el jugador 1 es un DualSense por Evdev.
**Por qué:** en modo juego Steam se queda el DualSense para su mando virtual y Evdev no puede abrirlo
(`evdev add_device in bindPadToDevice failed`): ni los juegos ni el modo Big Picture de RPCS3 responden. El gestor
DualSense habla con el mando directamente (giroscopio, vibración, luz). Además conviene desactivar Steam Input para
RPCS3 en Steam (propiedades → Controlador); eso no lo hace el bloque.

**Deshacer:** copia `Default.yml.bak-evdev-*` encima de `Default.yml`.

#### `portproton`

Lo que facilita jugar a juegos de Windows con PortProton. Tiene dos partes:

- `portproton` — Ajustes por defecto de PortProton
- `exeactions` — Acciones de Dolphin sobre un .exe

##### Ajustes por defecto de PortProton (`portproton`)

**Qué cambia:** ajustes globales de PortProton para todos los juegos, salvo los que su `.ppdb` cambie: sincronización
rápida (FSYNC/ESYNC) y trazado de rayos. Va en un bloque marcado de
`~/.var/app/ru.linux_gaming.PortProton/data/user.conf` (con copia `user.conf.bak-<fecha>`). Ver
[Ajustes para todos los juegos](#portproton-y-steam).
**Además:** un icono **Cerrar PortProton** en el escritorio (`cerrar-portproton.desktop`, en `xdg-user-dir DESKTOP`): ejecuta
`flatpak kill ru.linux_gaming.PortProton` y cierra a la fuerza todo lo que PortProton tenga en marcha (juego colgado, Wine,
icono de la bandeja). **Cierra TODOS los juegos de PortProton a la vez.**
**Por qué:** PortProton los trae apagados; el Proton de Steam lleva la sincronización rápida, y hay juegos que exigen
trazado de rayos. No aplica hasta que abras PortProton una vez (crea `user.conf`).
**A mano:** añade al final de `user.conf`:

```sh
# >>> ps5-bazzite-toolbox (bloque portproton) PP_DEFAULTS: PW_USE_FSYNC=1 PW_USE_ESYNC=1 PW_USE_RAY_TRACING=1
for _pp_kv in PW_USE_FSYNC=1 PW_USE_ESYNC=1 PW_USE_RAY_TRACING=1; do
    grep -qs "^export ${_pp_kv%%=*}=" "${PORTWINE_DB_FILE:-/nonexistent}" || export "${_pp_kv%%=*}=${_pp_kv#*=}"
done
unset _pp_kv
# <<< ps5-bazzite-toolbox
```

**Deshacer:** borra ese bloque. Para un solo juego: `export PW_USE_RAY_TRACING="0"` en su `.ppdb`.

##### Acciones de Dolphin sobre un .exe (`exeactions`)

<a id="atajos"></a>

**Qué cambia:** el botón derecho de Dolphin sobre un `.exe` ofrece «Instalar en PortProton y Steam», «Cambiar
aislamiento» y «Desinstalar» (`~/.local/share/kio/servicemenus/ps5-bazzite-toolbox-add-game.desktop`), que llaman a la
toolbox. Si encuentra el acceso «Colección PortProton» del escritorio que creaban las versiones anteriores, lo borra: la
colección de Steam se actualiza sola al instalar, cambiar o desinstalar un juego (y a mano con la opción 15).
**Por qué:** instalar y quitar juegos de Windows desde el explorador de archivos, sin abrir la toolbox.
Llaman a la toolbox en su sitio actual: si la mueves, repite esta parte (instalada con la opción 63 no se mueve). Si
Dolphin estaba abierto, ciérralo y ábrelo. No aplica si la caja se ejecuta desde una tubería (`curl … | bash`).

**Deshacer:** `rm ~/.local/share/kio/servicemenus/ps5-bazzite-toolbox-add-game.desktop`.

#### `unifideck`

**Qué cambia:** [Unifideck](https://github.com/mubaraknumann/unifideck) (plugin de Decky para Epic, GOG… en Steam)
lanza los juegos de Windows con el Python del sistema, pero solo acepta las versiones de su lista `ACCEPTED_VERSIONS`
(hasta la 3.14 en la 0.8.0). Esta imagen trae Python 3.15, así que todos los juegos de Windows fallan con «No Python
3.10+ interpreter found» (su [incidencia #518](https://github.com/mubaraknumann/unifideck/issues/518)). El bloque
añade la versión del sistema a esa lista en `~/homebrew/plugins/Unifideck/.../selector.py`, con copia
(`selector.py.orig-<versión>`), y comprueba que Unifideck encuentra Python (si no, restaura la copia). Solo si tienes
Unifideck instalado.
**Por qué:** temporal hasta que Unifideck lo arregle: al actualizar el plugin se pierde (repite el bloque; la
comprobación de ajustes lo marca como pendiente). Cuando acepten tu Python, el bloque sale como hecho y no toca nada.

**Deshacer:** copia `selector.py.orig-*` encima de `selector.py`.

### Escritorio y extras (`desktop`)

`--setup --only desktop` repasa todo el grupo.

#### `trash`

<a id="papelera"></a>

**Qué cambia:** quita el límite de tamaño de la papelera de KDE (`~/.config/ktrashrc`, el grupo de tu carpeta de
papelera, `UseSizeLimit=false`).
**Por qué:** por defecto es el 10 % del disco; al llenarse, Dolphin dice que la papelera está llena y no deja borrar
una carpeta grande (un juego). Sin límite crece hasta que la vacías.

**Deshacer:** `kwriteconfig6 --file ktrashrc --group "$(realpath ~/.local/share/Trash)" --key UseSizeLimit true`.

#### `firewall`

**Qué cambia:** quita de la zona del cortafuegos los servicios cuyo módulo no trae el kernel de la PS5 y reinicia
firewalld. En la imagen es `samba-client` (buscar equipos Windows por su nombre), que usa `nf_conntrack_netbios_ns`.
**Por qué:** sin ese módulo, firewalld no puede montar sus reglas («Could not process rule: No such file or
directory»), se queda **fallido** con una zona mínima (`public`: solo SSH) y rechaza cualquier cambio permanente
(`RUNNING_BUT_FAILED`). Se ve con `sudo firewall-cmd --state` (`failed`). La caja encuentra esos servicios mirando el
módulo de cada uno en `/usr/lib/firewalld`, así que sirve también si otra versión trae otro distinto. Con la zona
`FedoraWorkstation` funcionando quedan abiertos a tu red los puertos 1025-65535, como en Bazzite de escritorio (KDE
Connect, la transmisión de Steam, el [monitor web](#monitorweb)). El NAS montado por su IP no necesita `samba-client`.

```sh
sudo firewall-cmd --state                                                     # failed = le pasa esto
sudo firewall-offline-cmd --zone=FedoraWorkstation --remove-service-from-zone=samba-client
sudo systemctl restart firewalld && sudo firewall-cmd --state                 # running
# más cerrado, en vez de lo anterior: sudo firewall-offline-cmd --set-default-zone=public
```

`firewall-offline-cmd` cambia los ficheros sin pasar por firewalld, por eso funciona con él fallido; su
`--remove-service` es otra cosa (compatibilidad con `lokkit`).
**Deshacer:** `sudo rm /etc/firewalld/zones/FedoraWorkstation.xml; sudo systemctl restart firewalld`.

#### `browsers`

<a id="navegadores"></a>

**Qué cambia:** los navegadores Flatpak que tengas instalados (Brave, Microsoft Edge) guardan sus contraseñas sin la
Cartera de KDE (`--password-store=basic` en su fichero de opciones). Pregunta por cada uno; si no hay ninguno
instalado, no aplica. No se recomienda (por defecto, no). Los nombres antiguos `brave` y `edge` siguen valiendo en
`--only`, y un «no» a los dos bloques antiguos se conserva.
**Por qué:** con inicio automático, el navegador pide la contraseña de la Cartera cada vez. **Ojo:** las sesiones y
contraseñas que ya tenía guardadas dejan de leerse; por eso no se recomienda.

```sh
mkdir -p ~/.var/app/com.brave.Browser/config
echo '--password-store=basic' >> ~/.var/app/com.brave.Browser/config/brave-flags.conf
flatpak kill com.brave.Browser
# Edge: lo mismo con com.microsoft.Edge y config/edge-flags.conf
mkdir -p ~/.var/app/com.microsoft.Edge/config
echo '--password-store=basic' >> ~/.var/app/com.microsoft.Edge/config/edge-flags.conf
flatpak kill com.microsoft.Edge
```

**Deshacer:** borra esa línea de `brave-flags.conf` o de `edge-flags.conf`.

#### `space`

**Qué cambia:** el botón derecho de Dolphin sobre una carpeta ofrece «Ver lo que ocupa cada carpeta»
(`~/.local/share/kio/servicemenus/ps5-bazzite-toolbox-space.desktop`), y el comando `espacio [carpeta]`
(`/usr/local/bin/espacio`) hace lo mismo en cualquier terminal (también la opción 33 y `--space`).
**Por qué:** saber qué se come el disco sin instalar nada más.
Llama a la toolbox en su sitio actual: si la mueves, repite esta parte. No aplica si la caja se ejecuta desde una
tubería (`curl … | bash`).

**Deshacer:** `rm ~/.local/share/kio/servicemenus/ps5-bazzite-toolbox-space.desktop; sudo rm /usr/local/bin/espacio`.

#### `monitorweb`

<p align="center"><img src="docs/monitor-web.png" alt="El monitor web en el navegador de un móvil" width="320"></p>

**Qué cambia:** el monitor en directo de la [opción 41](#diagnóstico) pasa a estar siempre disponible en el navegador
del móvil, en `http://<IP de la consola>:8765` (la caja te dice la dirección; guárdala en la pantalla de inicio).
«Empezar» mide cada 2 s CPU (media y el hilo más cargado), GPU, VRAM, GTT, RAM, swap y temperatura, con su gráfica,
los programas que más VRAM usan, los errores de memoria de la GPU, los picos y el mismo veredicto que la opción 41
(si falta VRAM o RAM, si te limita la GPU o un hilo de la CPU). Mirar otras pestañas no la para: en segundo plano la página sigue
preguntando cada 15 s. Si no hay ninguna abierta durante 10 minutos (móvil bloqueado, pestaña o navegador cerrados),
deja de medir sola. Al parar, la página **pregunta si guardar las medidas en la PS5**, en la
carpeta de la caja, `~/.local/share/ps5-bazzite-toolbox/monitor/ps5-mem-<fecha>.csv` (el mismo formato que la
opción 41; `MONWEB_CSV_DIR` en la configuración cambia la carpeta); si
dices que no, o no vuelves a abrirla antes de empezar otra, no queda nada.
**Por qué:** ver cómo va un juego mientras juegas, sin SSH ni abrir nada en la consola.
**Cómo:** un servidor en Python (el de la consola, sin instalar nada) como servicio de tu usuario, sin root: arranca
con la sesión, también en el modo juego. Esperando no hace nada (unos 25 MB de RAM); midiendo, un 1 % de un hilo.
Solo enseña datos y solo contesta a direcciones de redes privadas; el cortafuegos abre el puerto solo para tu red.
**No tiene clave**: cualquiera conectado a tu red que sepa la dirección lo puede ver. No se recomienda por defecto.
La CPU y la GPU de la PS5 son el mismo chip, con un solo sensor: enseña una sola temperatura. Cada recuadro explica
qué es al pulsarlo o al pasar el ratón por encima (GTT, swap…), y abajo, «¿Qué es cada cosa?», todos juntos.

```sh
# el script es el que lleva dentro la caja (búscalo entre __MONWEB__): ~/.local/share/ps5-bazzite-toolbox/monitor-web.py
mkdir -p ~/.config/systemd/user
printf '[Unit]\nDescription=Monitor PS5\n[Service]\nExecStart=/usr/bin/python3 %%h/.local/share/ps5-bazzite-toolbox/monitor-web.py --port 8765 --csv-dir %%h/.local/share/ps5-bazzite-toolbox/monitor\nRestart=on-failure\nNice=10\n[Install]\nWantedBy=default.target\n' \
  > ~/.config/systemd/user/ps5-monitor-web.service
systemctl --user daemon-reload && systemctl --user enable --now ps5-monitor-web
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.1.0/24" port port="8765" protocol="tcp" accept'
sudo firewall-cmd --reload                     # cambia 192.168.1.0/24 por tu red: ip -4 route
```

**Deshacer:** `systemctl --user disable --now ps5-monitor-web; rm ~/.config/systemd/user/ps5-monitor-web.service
~/.local/share/ps5-bazzite-toolbox/monitor-web.py`, y la misma orden `firewall-cmd` con `--remove-rich-rule` y
`--reload`.

## PortProton y Steam

En Dolphin (tras la parte `exeactions` del bloque `portproton`), botón derecho sobre un `.exe`: **«Instalar en PortProton y Steam»**,
**«Cambiar aislamiento»** y **«Desinstalar»**. En el menú, lo mismo con las opciones 11 y 12 («Mis juegos»).

**Instalar un juego de Windows** (opción 11, `--add-game`). Primero pregunta **cómo se ejecuta**:

- **1) Normal** (lo que se elige con Intro): con acceso a todo, como siempre. Para juegos de tiendas fiables.
- **2) Aislado con red:** sin tu carpeta personal, el NAS ni tus otros juegos. Con red,
  para juegos online o con launcher.
- **3) Aislado sin red:** lo mismo, sin red. Para juegos de origen dudoso.

Luego lo abre con PortProton en el escritorio, con ese aislamiento, para que lo configures y lo pruebes, y pregunta si
ha ido bien: si sí, sigue (accesos, Steam, colección); si no, para y deja todo como estaba (borra lo que creó la
prueba y, si quieres, la carpeta del juego). Con `r` lo vuelve a abrir: PortProton se cierra tras preparar un prefijo
nuevo (las bibliotecas recomendadas, que copia de su prefijo base, sin red), y hay que darle a iniciar otra vez.

Por qué: el Flatpak de PortProton puede ver **todo el sistema** (permiso `host`), así que un programa de Windows
lanzado con él podría borrar o cifrar tu carpeta personal, el NAS o las partidas de otros juegos. Un juego aislado se
lanza con menos permisos, quitados por el propio Flatpak:

- sin tu carpeta personal, el NAS ni otros discos, sin poder montar discos, y en el nivel 3 sin red;
- tu PortProton de verdad queda en **solo lectura**: corre en una copia para juegos aislados (sin tus prefijos, en
  `~/.local/share/ps5-bazzite-toolbox/aislado`, sincronizada en cada arranque), con un prefijo propio para el juego;
- solo puede ver y escribir la carpeta del juego, que tiene que ser una carpeta local propia (no la carpeta
  personal, el NAS ni un disco externo). Al instalarlo te la enseña y puedes cambiarla: si el `.exe` está en una
  subcarpeta (`sp26/`, `bin/`…) y los datos más arriba, pon la de arriba. Se guarda para cuando lo lanza Steam.

**No es una máquina virtual:** comparte pantalla, sonido y mandos (un programa de X11 puede leer lo que se teclea en
otras ventanas X11; cierra Steam y el navegador al probarlo). Antes de probarlo da el enlace de VirusTotal con la
huella del `.exe` (sin subir nada), y después avisa si ha aparecido algo nuevo en tu PortProton real. Sin red (nivel 3)
Wine no ve los mandos que se conectan con el juego ya abierto: conéctalos antes de lanzarlo.

Un juego aislado no va en la lista de juegos de PortProton (desde ahí se abriría sin aislar): solo en el escritorio y
en Steam, que lo lanzan con `ps5-bazzite-toolbox --run` sin preguntar nada: en Steam (también en el modo juego) es
un juego más.

**Cambiar aislamiento** (en «Mis juegos», `--change-level` o en Dolphin): eliges el nivel nuevo, su prefijo (con las
partidas) se mueve entre tu PortProton y la copia aislada (preguntando), lo abre para que compruebes que va y, si
dices que sí, rehace sus accesos y su script de Steam. La entrada de Steam no cambia: conserva el tiempo jugado, las
carátulas y la colección. Si estaba en el prefijo compartido `DEFAULT`, empieza con uno nuevo y sus partidas se
quedan en `DEFAULT`. Si mueves o borras la toolbox, los juegos aislados no arrancan desde Steam: instálala
(opción 63).

Después, pregunta en cada paso:

1. Abre el juego con PortProton para probarlo; PortProton guarda sus ajustes en `<exe>.ppdb`.
   - **Idioma:** si el juego lleva un emulador de Steam (`steam_emu.ini`, `steam_settings/…`, `SteamConfig.ini`,
     `cream_api.ini`) con otro idioma que el del sistema, ofrece cambiarlo: muchos juegos solo muestran el idioma que
     les dice "Steam" y no tienen selector propio. Si trae una carpeta de paquetes de idioma, ofrece copiar el tuyo.
2. Crea el acceso directo como lo hace PortProton: en su lista de juegos y en el escritorio (aislado: solo en el
   escritorio).
3. Lo añade a Steam como juego no-Steam (con Steam cerrado: si no, Steam borra la entrada al cerrarse). Hace copia
   de `shortcuts.vdf` y lo reescribe idéntico salvo la entrada nueva.
4. Lo mete en la colección «PortProton» de Steam.

**Mis juegos** (opción 12, `--games`): una sola lista, por nombre, de tus juegos de PortProton con su nivel (normal,
aislado con red o sin red), también los que instalaste antes de esta versión; elige uno para cambiar su aislamiento,
su generación de fotogramas, sus librerías de Windows, sus carátulas de Steam o desinstalarlo.

**Carátulas de Steam** (al añadir un juego a Steam, en «Mis juegos» —un juego, o `c` para todos los no-Steam sin
portada— o `--art [--name "Nombre"]`): busca el juego en la **tienda de Steam** (sin cuenta; casi todos los juegos de
PC están) y descarga su portada, imagen horizontal, fondo y logo en la carpeta `grid/` de Steam. Lo que la tienda no
tiene (juegos retirados o que no son de Steam) y el icono pequeño salen de **SteamGridDB** con tu propia clave de su
API, gratis (steamgriddb.com → Preferencias → API), que se pide una vez y se guarda en
`~/.config/ps5-bazzite-toolbox.conf` (`--art --key` la vuelve a pedir). Enseña lo que encuentra y pregunta cuál es;
las carátulas que ya haya solo se sustituyen si dices que sí, y el icono solo se pone con Steam cerrado. Se ven al
reiniciar Steam; el plugin SteamGridDB de Decky las puede cambiar después. **Deshacer:** borra
`~/.local/share/Steam/userdata/*/config/grid/<id>*`.

**Juegos .NET** (C#, XNA, FNA; se reconocen por la cabecera CLR de su `.exe`): al instalar uno, el toolbox propone el
**prefijo `DOTNET`** de PortProton, que trae .NET 2.0-4.8 y 6-9 ya instalados (PortProton lo descarga la primera vez,
unos 3 GB) y lo comparten todos tus juegos .NET. Con Wine Mono, el sustituto que tienen los demás prefijos, muchos
fallan al arrancar; instalar `dotnet48` con winetricks en un prefijo nuevo no arregló River City Ransom: Underground,
el prefijo `DOTNET` sí. Elegir .NET en `--libs` para un juego propone lo mismo.

**Librerías de Windows** (opción 14 o `--libs`, por prefijo; también desde un juego: en «Mis juegos», con
`--libs Juego.exe`, o al probar uno nuevo con la opción 11, respuesta `l`): las librerías van en el prefijo y valen
para todos sus juegos, así que la lista de prefijos dice qué juegos usa cada uno. Muchos juegos piden librerías que Windows trae y un prefijo nuevo no,
sobre todo el aviso «necesita Microsoft Visual C++ 2015-2022 Redistributable». Con un juego, usa su prefijo y su versión de Proton (de su `.ppdb`;
los aislados, el suyo de la copia aislada) y dice qué otros juegos lo comparten; sin él, el Proton que más usan los
juegos de ese prefijo. Enseña cuáles tiene ya y ofrece las habituales: `vcrun2022` (Visual C++ 2015-2022, la que más piden), `vcrun2013`, `vcrun2012`, `vcrun2010`, `vcrun2008`,
`vcrun2005`, `d3dcompiler_47`, `xact` + `xact_x64`, `physx`, `openal` y `dotnet48` (tarda y ocupa ~1 GB). DirectX no:
Proton trae el suyo. También acepta **cualquier otra** por su nombre de winetricks (`xna40`, `d3dx9_43`…) o por la
DLL que dice el error (`MSVCR120.dll`): la busca en el catálogo del propio winetricks y, si hay varias que la
traen, te deja elegir. `vcrun2015`, `vcrun2017` y `vcrun2019` ya no existen en winetricks: pasa a `vcrun2022`. Las instala con el `winetricks` de PortProton dentro de su Flatpak y con una pantalla (por SSH
toma la del escritorio o el modo juego): el menú de PortProton para esto, y el instalador oficial de Visual C++ sin
pantalla, fallan. Antes copia el registro del prefijo en `bak-libs-FECHA` dentro de él (winetricks no desinstala).
Con PortProton abierto no hace nada. `DEFAULT` lo comparten casi todos los juegos normales: lo que se instale ahí les
vale a todos.

**Generación de fotogramas** (en «Mis juegos» o `--framegen Juego.exe`): la de Lossless Scaling que trae PortProton
(lsfg-vk, que descarga la primera vez). Inventa un fotograma entre cada dos reales: el juego se ve al doble de fps
(×2) o al triple (×3). Activarla escribe en el `.ppdb` del juego:

| Línea | Valor | Por qué |
|---|---|---|
| `PW_USE_LS_FRAME_GEN` | `1` | La activa |
| `LSFG_MULTIPLIER` | `2` | ×3 solo si el juego da unos 40 fps reales y la pantalla va a 120 Hz |
| `LSFG_FLOW_SCALE` | `0.5` | Resolución a la que calcula el movimiento. PortProton pone 0.1 (más fantasmas); con 1.0 la PS5 se queda sin GPU en juegos pesados y da tirones |
| `LSFG_PERF_MODE` | `0` | Modelo de calidad (1 = rápido) |

Desde ahí se cambia el multiplicador, la calidad (0.5, 0.75, 1.0) y el modelo, o se quita (borra esas líneas).
Probado en un juego de PC pesado: de unos 25 fps reales a ~100 en pantalla, estables. El precio es que **el mando
responde algo más tarde**, y se nota más cuantos menos fps reales dé el juego: no para juegos de reflejos, 2D o con
mucho texto. Para verlo bien: pantalla a 120 Hz y sin límite de fps (menú rápido → Rendimiento). Un juego aislado
sin red no puede descargar lsfg-vk la primera vez.

**Desinstalar** (en «Mis juegos», `--remove-game` o en Dolphin). Pregunta por separado: quitarlo de Steam (con copia de `shortcuts.vdf`
y sus carátulas), borrar sus accesos directos y su script, y borrar su carpeta del disco, que muestra con su tamaño y
pide escribir `BORRAR` para confirmar. Las partidas guardadas en el prefijo de PortProton se conservan; el prefijo
propio de un juego aislado lo ofrece borrar al final («no» por defecto).

**Ajustes para todos los juegos** (bloque `portproton`, parte `portproton`):

- **Sincronización rápida (FSYNC/ESYNC):** PortProton la trae apagada; el Proton de Steam la lleva encendida. Menos
  tirones en juegos que cargan la CPU.
- **Trazado de rayos:** el driver de la PS5 en Linux (RADV) lo soporta, pero PortProton lo desactiva en AMD y los
  juegos que lo exigen no arrancan. Si un juego lo enciende solo y va lento, bájalo en sus opciones gráficas o
  desactívalo solo para él con `export PW_USE_RAY_TRACING="0"` en su `.ppdb`.

PortProton lee sus ajustes globales (`data/user.conf`) después de los de cada juego, así que el bloque solo pone el
valor cuando el `.ppdb` del juego no dice nada.


## Cambiar de versión de la imagen y volver atrás

> **En una instalación bootc** (desde la v2.5, grabando la imagen bootc; **en pruebas**: aún no se ha probado en una
> consola bootc de verdad) todo esto lo hace `bootc` y la opción 62
> solo lo explica y pregunta: **actualizar** (`sudo bootc upgrade`, la siguiente del canal que sigues), **volver a la
> anterior** (`sudo bootc rollback`) o **cambiar de canal o fijar una versión** (`sudo bootc switch
> ghcr.io/vivalavent/ps5-bazzite-bootc:stable` o `:v2.5.1`; lista las versiones bootc de GitHub). Lo nuevo entra al
> reiniciar, y bootc guarda siempre la anterior. En la v2.5 (y en las v2.5.1, v2.6.1 o v2.6.2 que lo necesiten) ofrece antes el arreglo del autor sin el que no se puede
> actualizar (`ostree-finalize-staged`). La caja sabe que es bootc por `/run/ostree-booted`, y su versión por
> `/usr/share/ps5-bazzite-bootc/VERSION`. Lo de abajo es para Legacy.

**Opción 62** (`--update [versión]`, `--rollback`). En una instalación **Legacy** (la de antes de la v2.5, que se
actualiza en el sitio) primero pregunta qué quieres hacer:

1. **Instalar una versión de GitHub.** Lista las publicadas (estables, preliminares y «rápidas» que solo cambian el
   kernel), enseña sus novedades y avisa si es preliminar o anterior a la tuya. Comprueba el espacio, descarga,
   verifica el SHA-256, **guarda una copia de la imagen actual** y ejecuta el `update.sh` del autor. Al terminar
   ofrece guardar su salida (con el comando para deshacer del autor), enseña el estado de tus ajustes y recuerda
   **apagar** y arrancar con el cargador, no reiniciar.
2. **Volver a como estaba antes de una actualización** (**en pruebas**, ver abajo).
3. **Guardar ahora una copia** de la imagen tal como está, sin actualizar nada.

Se puede instalar cualquier versión que siga en GitHub y tenga paquete de actualización, también una anterior, **o
que tengas descargada** en una carpeta tuya (ver abajo). El autor retira versiones de GitHub (el 4 de noviembre de
2026 solo quedaban la v2.5 y la v1.8.9): las que guardes siguen instalándose desde tu carpeta. El `update.sh` del autor hasta la v2.4
solo instala un paquete con el mismo kernel que el que funciona: para bajar, por ejemplo, de la v2.4.1 (kernel
7.3.1) a la v2.1.1 (7.3.0), primero se vuelve a una copia con el kernel 7.3.0 y desde ahí se instala. La caja lo
detecta y lo explica antes de tocar nada.

**Versiones descargadas.** En la lista de versiones, `l` añade una carpeta con versiones descargadas (puede estar
en el NAS, montado con el bloque `nas`); se guarda y la próxima vez ya sale. La caja busca en ella, hasta 3 niveles
por debajo, los paquetes tal como vienen en la release (`ps5-bazzite-deck-<versión>-update.tar.xz` con su `.sha256`,
o `ps5-quick-<versión>.tar.gz`), por ejemplo `<carpeta>/v1.8.4/…`, y los junta con los de GitHub en una sola lista:
`[descargada]` si la tienes, `[descargada, ya no está en GitHub]` si solo está en tu carpeta. Si una versión está en
los dos sitios, la copia de tu carpeta (sin descargar nada; su SHA-256 se comprueba igual). Las notas salen de GitHub o,
si ya no está, del `NOTAS.md` de su carpeta. Sin red, la lista enseña solo las tuyas. Y cada vez que instalas una
versión de GitHub, ofrece guardar su paquete (con su `.sha256` y sus notas) en `<tu primera carpeta>/<versión>/`, para
que siga ahí si la retiran.

A mano, lo mismo que hace la opción 43 (sin la copia):

```sh
bash <(curl -fsSL https://raw.githubusercontent.com/VivaLaVent/ps5-bazzite-deck/main/tools/update-latest.sh) v2.1.1
# o paso a paso: descargar ps5-bazzite-deck-<versión>-update.tar.xz y su .sha256 de la release,
# sha256sum -c …sha256; tar xJf …tar.xz; bash ps5-bazzite-deck-<versión>-update/update.sh
sudo poweroff                                   # y arrancar con el cargador
```

### Volver atrás (en pruebas)

> **En pruebas.** Ya está probado que la copia guarda todo lo que debe (en una PS5 con la imagen v1.8.4). Falta
> probar la vuelta y una actualización real con su copia. Si lo usas, cuenta cómo te ha ido en un
> [issue](https://github.com/fitamix/ps5-bazzite-toolbox/issues).

**La copia** (antes de cada actualización, o con la opción 44) guarda en
`/var/lib/ps5-bazzite-toolbox/imagen/<fecha>-v<versión>/` todo lo que cambia una actualización:

| Dentro | Qué guarda |
|---|---|
| `efi/` (lista en `efi.list`) | los ficheros de la partición de arranque: kernel (`bzImage`), `initrd.img`, `cmdline.txt` y sus copias, `vram.txt` |
| `modules/` | los módulos del kernel (`/usr/lib/modules/<kernel>`, unos 200 MB) |
| `root/` (lista en `paths`) | con su ruta original: los scripts `ps5-*` de `/usr/local`, los servicios `ps5-*`, reglas udev, `modprobe.d`, NetworkManager, `/etc/bluetooth/main.conf`, `/etc/ps5-bazzite-deck/` (reinicio en caliente, Bluetooth, `perf.conf`), el fichero de versión… También lo que montó la caja (`ps5-hdmi-kick`, `ps5-bt-guard`…) |
| `units` | qué servicios `ps5-*` estaban activos |
| `absent` | lo que no existía al hacer la copia: al volver se borra |
| `info` | versión, kernel, fecha y nota |

Cada copia ocupa unos 300 MB; se guardan las 3 últimas (pregunta antes de borrar las más antiguas). La copia del
autor (`/var/lib/ps5-update-backup/`) solo guarda el kernel y los módulos: su «undo» deja los scripts, servicios y
el fichero de versión de la versión nueva.

**Volver** (opción 62 → 2, `--rollback`): eliges una copia y la restaura tal cual, sin red y aunque el kernel sea
otro. Borra lo que había añadido la versión nueva y ofrece borrar los módulos del kernel que ya no arranca. Antes
guarda cómo está todo (copia «antes de volver a …»), así que la vuelta también se deshace. Lo que hayas cambiado en
esas partes después de la copia (por ejemplo con los bloques `gpu40` o `fans`) vuelve a como estaba: revísalo con la
opción 51. Bazzite, Steam, los juegos y tus ficheros no van en la copia, porque las actualizaciones de la imagen no
los tocan. Después hay que **apagar** y arrancar con el cargador.

**Si la versión nueva ni arranca**, la caja no puede ayudar desde la consola. Por eso, al actualizar y si cabe,
también deja el kernel actual en la partición de arranque, en `anterior-toolbox/`. Esa partición es FAT, así que
cualquier ordenador la lee: conecta la memoria USB al ordenador, copia los ficheros de `anterior-toolbox/` a la raíz
de la partición, arranca la PS5 con el cargador y termina la vuelta con la opción 62 → 2. Lo explica su `LEEME.txt`.

## Copia de seguridad de tu carpeta personal

La opción 31 guarda tu carpeta personal (`/var/home/<usuario>`) en otro disco, el NAS o cualquier carpeta, y la
recupera aquí o en otra instalación: un disco nuevo, la imagen bootc… Ahí está casi todo lo tuyo: juegos de Steam y
sus partidas, PortProton y sus prefijos, EmuDeck, ES-DE, los plugins de Decky, los Flatpaks instalados para tu
usuario y la configuración de cada programa y de esta caja.

**Guardar** (21 → 1, `--backup`):

1. Eliges dónde: te ofrece los discos montados y el NAS (con su espacio libre) o escribes una carpeta. La copia va
   en `ps5-copia-<usuario>/` dentro de ella.
2. Eliges qué. Mide tu carpeta y lista las carpetas de más de 100 MB y, dentro de ellas, los sitios que conviene
   decidir aparte: juegos de Steam, prefijos de Proton y de PortProton, juegos instalados dentro de cada prefijo,
   juegos de PS3 de RPCS3, `~/Games`, descargas… Marcas o desmarcas con su número, y con `a N` entras en la carpeta
   N para elegir dentro. Vienen desmarcadas las que se rehacen solas: cachés, papelera, sombreadores de Steam y la
   caché de RPCS3. Las carpetas pequeñas y los ficheros sueltos van siempre.
3. Avisa de lo que quedaría cojo: los juegos de PortProton cuyo `.exe` queda fuera, y los enlaces a otros discos o
   al NAS (las ROMs de EmuDeck), que se guardan **como enlace**, sin copiar lo que hay al otro lado.
4. Comprueba que cabe, copia y verifica.

| Destino | Formato | Por qué |
|---|---|---|
| Disco Linux (ext4, btrfs, xfs) | carpeta normal con `rsync`; repetir la copia solo pasa lo que ha cambiado | se puede abrir y recuperar fichero a fichero |
| NAS (SMB), exFAT, NTFS | un `.tar.zst` por carpeta, comprobado al terminar | SMB y exFAT no guardan enlaces ni permisos de Linux |
| FAT32 | no se puede | no admite ficheros de más de 4 GB |

Además de tu carpeta guarda, en `sistema/`, lo que una instalación nueva no tiene: el servicio que arranca Decky
(`plugin_loader.service`) y la lista de Flatpaks del sistema (Brave, Heroic…). No necesita `sudo`.

**De dónde recuperar** (montar otro disco: **en pruebas**). Sin carpeta, lista las copias que encuentra en los discos montados y el NAS, y **los discos
Linux enchufados** que no son el del sistema, montados o no. Si eliges un disco, lo monta **solo lectura** (y lo
desmonta al terminar) y encuentra dentro tu carpeta, también en una instalación bootc. Si es un disco USB que su
sistema usaba sin UAS (`usb-storage.quirks=…:u…`, como el Lexar ES3), te lo dice y lo pone igual ahora, hasta que
reinicies, para que la copia larga no dé errores: lo desenchufas, lo enchufas y sigue. A mano:
`echo 21c4:0003:u | sudo tee /sys/module/usb_storage/parameters/quirks` antes de enchufarlo.

**Recuperar** (21 → 2, `--restore [carpeta]`): le das la carpeta de la copia, o **la de otra instalación**: el disco
de tu instalación anterior enchufado, su carpeta personal o la raíz del disco (`/run/media/<usuario>/<disco>`; la
encuentra también dentro de una instalación bootc). Eliges qué traer, comprueba el espacio, cierra Steam si está
abierto y copia. Sobrescribe los ficheros que se llamen igual y no borra nada más. Después:

- reinstala el servicio de Decky y los Flatpaks del sistema que falten (desde Flathub; con `sudo` y preguntando);
- lista los enlaces que apuntan a sitios que ahora no están: los del NAS vuelven a funcionar al montarlo con el
  bloque [`nas`](#nas), que usa tus datos guardados;
- ofrece aplicar tus ajustes guardados (opción 51), que vienen en `~/.config/ps5-bazzite-toolbox.conf`.

Para que los juegos salgan en Steam directamente, recupera con el **mismo nombre de usuario** (las rutas de Steam,
PortProton y los enlaces la llevan dentro) y con Steam cerrado. Mejor hazlo por SSH o en una consola de texto
(Ctrl+Alt+F3): desde el escritorio, KDE puede volver a escribir algunos de sus ajustes al cerrar la sesión.

A mano, lo mismo (con Steam cerrado; `--exclude` por cada carpeta que no quieras):

```sh
rsync -aHAX --one-file-system --info=progress2 --exclude=/.cache ~/ /run/media/$USER/DISCO/ps5-copia/      # guardar
flatpak list --system --app --columns=application > /run/media/$USER/DISCO/flatpak-sistema.txt
rsync -aHAX --info=progress2 /run/media/$USER/DISCO/ps5-copia/ ~/                                          # recuperar
```

## Utilidades fuera de la toolbox

En `utils/` hay herramientas sueltas, relacionadas con Linux en la PS5 pero aparte de la toolbox, para usar en el
ordenador. Cada release las incluye con su
`.sha256`.

### Imágenes bootc en el firmware 4.x (`ps5-fw4-gpt-fix.py`)

**`ps5-fw4-gpt-fix.py`** hace que una imagen bootc de VivaLaVent, o un disco ya grabado con ella, monte en una PS5 con el
firmware 4.03 o 4.50
([issue #47](https://github.com/VivaLaVent/ps5-bazzite-deck/issues/47)). Sin el arreglo, la PS5 dice «el sistema de
archivos no es compatible» y el cargador no encuentra el kernel. Con algunos lectores USB 3 rápidos, la consola llega
a apagarse al pinchar el disco.

La causa: la tabla de particiones de la imagen dice que el primer sector utilizable es el 2048. Con ese valor, el
kernel del firmware 4.x lee fuera de la tabla y no crea las particiones. La utilidad pone 34, el valor habitual, en las
dos cabeceras de la tabla. No toca ni las particiones ni los datos. Necesita solo Python 3, en Linux, macOS o WSL.

```sh
curl -LO https://github.com/fitamix/ps5-bazzite-toolbox/releases/latest/download/ps5-fw4-gpt-fix.py
python3 ps5-fw4-gpt-fix.py ps5-bazzite-deck-bootc-vX.img             # enseña lo que cambiaría
python3 ps5-fw4-gpt-fix.py ps5-bazzite-deck-bootc-vX.img --apply     # arregla la imagen; luego se graba como siempre
sudo python3 ps5-fw4-gpt-fix.py /dev/sdX --apply                    # o un disco ya grabado (Linux)
```

- Comprueba el `.sha256` de la imagen antes de arreglarla, porque después cambia.
- Para deshacerlo: `--first-lba 2048 --apply`.
- El primer arranque amplía la partición raíz y conserva el arreglo.

Probado con la v2.10 en una PS5 original con el firmware 4.50: monta y arranca, también después del primer arranque.
Los detalles, en inglés, están en [utils/ps5-fw4-gpt-fix.md](utils/ps5-fw4-gpt-fix.md).

### Icono propio del YouTube que arranca Linux (`y2jb-icon.py`)

**`y2jb-icon.py`** es para el sistema de la PS5, no para Linux: hace que el icono propio de un YouTube que arranca Linux
(por ejemplo, el mismo icono con una franja «LINUX») **no desaparezca** en cada uso. El autoloader de Y2JB de itsPLK
compara en cada lanzamiento `/user/appmeta/<TITLEID>/icon0.png` con el icono que lleva dentro de su `download0.dat` y,
si no es igual, pone el suyo. La utilidad cambia el icono de dentro del `download0.dat` por el tuyo, del mismo tamaño
exacto, así que el autoloader «actualiza»… al tuyo. Genera el icono a partir del de tu propia copia (franja «LINUX» por
defecto, o la imagen que quieras) y lo hace todo por FTP (`ftpsrv`), guardando antes una copia para deshacerlo. Solo
necesita Python 3; para generar el icono, además, Pillow y etcpak. Probado en una PS5 original con el firmware 4.50.

```sh
curl -LO https://github.com/fitamix/ps5-bazzite-toolbox/releases/latest/download/y2jb-icon.py
python3 y2jb-icon.py install --host 192.168.1.x --tid PPSA01651 --dry-run   # enseña lo que haría
uv run --no-project --with pillow==11.3.0 --with etcpak python y2jb-icon.py install --host 192.168.1.x --tid PPSA01651
```

Con el YouTube cerrado. Para deshacer: `y2jb-icon.py undo --host … --backup <la copia que guardó>`. Los detalles, en
[utils/y2jb-icon.md](utils/y2jb-icon.md).

## Ficheros: qué usa y dónde guarda cada cosa

La toolbox no deja nada fuera de estos sitios. «Desinstalar» (opción 63) solo quita el comando, su
acceso en el menú y su copia anterior; lo demás se queda, y aquí está cómo quitarlo.

### Sus propios ficheros

| Fichero | Qué es | Lo crea | Se quita con |
|---|---|---|---|
| `~/.local/bin/ps5-bazzite-toolbox` | la caja instalada como comando | opción 63, `--install` (y la oferta del menú la primera vez) | opción 63 |
| `~/.local/bin/ps5-bazzite-toolbox.v<versión>` | la versión anterior, tras actualizarla (solo la última) | opción 61, `--self-update` | opción 63 |
| `~/.local/share/applications/ps5-bazzite-toolbox.desktop` | «Toolbox PS5» en el menú de aplicaciones | opción 63 | opción 63 |
| `~/.config/ps5-bazzite-toolbox.conf` | tus respuestas a los ajustes (idioma, VRAM, NAS sin contraseña, temperatura del ventilador, bloques que no quieres…) y tus carpetas con versiones descargadas de la imagen (`IMG_LOCAL`) | opciones 51, 51 y 52, `--setup` | `rm` (vuelve a preguntar todo) |
| `~/.config/ps5-bazzite-toolbox-juegos.conf` | tus juegos de PortProton instalados con la caja: aislamiento, `.exe`, nombre y carpeta que ve | opciones 11 y 12 | se actualiza al desinstalar cada juego |
| `~/.local/share/ps5-bazzite-toolbox/aislado/` | la copia de PortProton para juegos aislados, con un prefijo por juego | opción 11 o 12 con un juego aislado | `rm -rf` (con los juegos aislados desinstalados: ahí están sus partidas) |
| `~/.cache/ps5-bazzite-toolbox-run.log` | lo que dice un juego aislado al lanzarlo desde Steam o el modo juego | `--run` | `rm` |
| `/var/lib/ps5-bazzite-toolbox/imagen/` | las copias de la imagen ([arriba](#volver-atrás-en-pruebas)) | opción 62 | opción 62 al hacer otra copia, o `sudo rm -rf` |
| `/efi/anterior-toolbox/` | el kernel de antes de la última actualización, con su `LEEME.txt` | opción 62 → 1 | `sudo rm -rf /efi/anterior-toolbox` |
| `<tu carpeta de versiones>/<versión>/` | el paquete de una versión instalada desde GitHub, con su `.sha256` y `NOTAS.md`, si aceptas guardarlo | opción 62 → 1 | `rm -rf` |
| `<destino>/ps5-copia-<usuario>/` | la copia de tu carpeta personal: `casa/` (la carpeta o los `.tar.zst`), `sistema/` (servicio de Decky, Flatpaks, lo que dejaste fuera, tamaños) y `ps5-copia.info` (fecha, usuario, imagen, formato; solo existe si la copia terminó) | opción 31 → 1, `--backup` | `rm -rf` |

### Informes que ofrece guardar

Se escriben primero en un temporal (`/tmp`) y, al terminar, pregunta: **Intro** lo guarda en la carpeta desde la
que abriste la caja (desde el menú de aplicaciones, tu carpeta personal), puedes escribir otra carpeta, o **n** para
no guardarlo. Sin terminal (lanzada desde otro script), lo guarda en la carpeta actual sin preguntar.

| Fichero | Qué tiene | Lo crea |
|---|---|---|
| `ps5-diag-<fecha>.txt` | el informe del diagnóstico, sin contraseñas | opciones 43 y 42, `--check` |
| `ps5-mem-<fecha>.csv` | una fila cada 2 s: carga de CPU y GPU, VRAM, GTT, RAM, swap, temperatura y quién gasta más (mismas columnas que el monitor web) | opción 41, `--mem` |
| `update-<versión>.log` | la salida del actualizador de la imagen, con su comando para deshacer | opción 62 → 1, `--update` |

La descarga de una actualización va a `~/ps5-update-<versión>/`; al terminar bien ofrece borrarla, y si falla se
queda ahí para repetir.

### Lo que cambia en el sistema cada ajuste

| Fichero o carpeta | Bloque (parte) | Copia de seguridad |
|---|---|---|
| `/efi/cmdline.txt` | `usbdisk` (`usbquirk`), `language` (`bootlang`), `vram`, `gpu40`, `splash`, `fans` (v2.8.1+) | `/efi/cmdline.txt.bak-<fecha>` antes de cada cambio, **solo de referencia**: para deshacer, quita la opción a mano (en bootc, después `sudo ps5-bootc-sync`); una copia antigua puede llevar un `ostree=` que ya no existe |
| `/efi/vram.txt` | `vram` | `/efi/vram.txt.orig` (la primera vez) |
| `~/.config/environment.d/90-ps5-bazzite-toolbox-keyboard.conf`, `~/.config/plasma-localerc` | `language` (`locale`) | `plasma-localerc.bak-<fecha>` |
| `~/.config/environment.d/91-ps5-bazzite-toolbox-mouse.conf` | `mouse` | — |
| `/etc/systemd/zram-generator.conf.d/90-ps5-bazzite-toolbox.conf` | `memory` (`zram`) | — |
| `/var/swapfile` y dos líneas en `/etc/fstab` | `memory` (`swapdisco`) | — |
| `/etc/sysctl.d/99-ps5-memoria-*.conf`, `/etc/systemd/system/user@.service.d/99-ps5-memoria-oomd.conf` | `memory` (`memoria`) | — |
| `/etc/ps5-bazzite-deck/perf.conf` (claves `FAN_TARGET`, `CPU_BOOST`) y `~/ps5-linux-tools/` | `fans` | — |
| `/usr/local/sbin/ps5-hdmi-kick`, `/etc/systemd/system/ps5-hdmi-kick.service` | `warmreboot` | — |
| `/usr/local/sbin/ps5-bt-guard`, `/etc/systemd/system/ps5-bt-guard.service` | `controller` (`bt`) | — |
| `~/.local/share/ps5-bazzite-toolbox/steam-bt-on.sh`, `~/.config/systemd/user/ps5-steam-bt.service`; cambia `"Enabled"` de `"Bluetooth"` en `~/.local/share/Steam/config/config.vdf` | `controller` (`steambt`) | — |
| `/etc/polkit-1/rules.d/50-ps5-no-kde-smart.rules`, `~/.config/kded6rc` | `usbdisk` (`disk`) | — |
| `/etc/udev/rules.d/99-zz-ps5-bazzite-toolbox-usb-awake.rules` | `usbdisk` (`usbawake`) | — |
| `~/.config/ktrashrc` (`UseSizeLimit` de tu papelera) | `trash` | `ktrashrc.bak-<fecha>` |
| `/etc/sysctl.d/20-consola-silenciosa.conf` | `kernelmsg` | `sudo rm` |
| `/etc/firewalld/zones/<zona>.xml` (la zona sin los servicios cuyo módulo falta) | `firewall` | — |
| `~/.var/app/com.brave.Browser/config/brave-flags.conf`, `~/.var/app/com.microsoft.Edge/config/edge-flags.conf` | `browsers` | — |
| `/etc/fstab` (una línea), `/etc/samba/nas-<usuario>.cred` (contraseña del NAS, solo root), `/var/mnt/nas`, `~/.local/share/flatpak/overrides/global` | `nas` (`nas`) | — |
| `~/Emulation/roms`, `~/Emulation/bios`, carpeta de imágenes de ES-DE | `nas` (`nas`, `bios`, `media`) | la carpeta local, como `….local` |
| `/usr/local/bin/copiarNas`, `~/NAS`; registros en `~/.local/share/ps5-bazzite-toolbox/copias/` | `nas` (`copiar`) | — |
| `~/ES-DE/custom_systems/es_systems.xml` | `emulators` (`esde`) | `es_systems.xml.bak-<fecha>` |
| `~/.config/rpcs3/input_configs/global/Default.yml` (jugador 1) | `emulators` (`rpcs3`) | `Default.yml.bak-evdev-<fecha>` |
| `~/.var/app/ru.linux_gaming.PortProton/data/user.conf`, `cerrar-portproton.desktop` en el escritorio | `portproton` (`portproton`) | `user.conf.bak-<fecha>`; borra el icono |
| `~/homebrew/plugins/Unifideck/py_modules/unifideck/launcher/proton/infrastructure/selector.py` | `unifideck` | `selector.py.orig-<versión>` |
| `~/.local/share/kio/servicemenus/ps5-bazzite-toolbox-add-game.desktop`, `portproton-collection.desktop` en el escritorio | `portproton` (`exeactions`) | — |
| `~/.local/share/kio/servicemenus/ps5-bazzite-toolbox-space.desktop`, `/usr/local/bin/espacio` | `space` | — |
| `~/.local/share/ps5-bazzite-toolbox/monitor-web.py`, `~/.config/systemd/user/ps5-monitor-web.service`, una regla del cortafuegos (puerto 8765, solo tu red) | `monitorweb` | — |
| `~/.local/share/ps5-bazzite-toolbox/monitor/ps5-mem-<fecha>.csv` (o en `MONWEB_CSV_DIR`): las medidas de una sesión del monitor web, si dices que sí al parar | `monitorweb` | `rm` |
| `/etc/sddm.conf.d/zzz-ps5-session.conf` | opciones 22 y 21 | — |

### Lo que toca al instalar o quitar un juego (opciones 11 y 12)

| Fichero | Qué es | Copia de seguridad |
|---|---|---|
| `<carpeta del juego>/<Juego>.exe.ppdb` | los ajustes de PortProton para ese juego (los aislados añaden su prefijo) | — |
| `~/.var/app/ru.linux_gaming.PortProton/<Nombre>.desktop` | el acceso en la lista de PortProton (solo juegos normales) | — |
| `<Escritorio>/<Nombre>.desktop` | el acceso en el escritorio | — |
| `~/.var/app/ru.linux_gaming.PortProton/steam_scripts/<Nombre>.sh` | lo que lanza Steam (en un aislado, `ps5-bazzite-toolbox --run`) | — |
| `~/.local/share/Steam/userdata/<id>/config/shortcuts.vdf` | la entrada del juego no-Steam (con Steam cerrado) | `shortcuts.vdf.bak-<fecha>` |
| `…/config/grid/<appid>*` | las carátulas (al desinstalar se borran) | — |
| `…/config/cloudstorage/cloud-storage-namespace*.json` | la colección «PortProton» de Steam (opción 15) | `….bak-<fecha>` |
| `steam_emu.ini`, `steam_settings/…`, `SteamConfig.ini`, `cream_api.ini` en la carpeta del juego | el idioma del emulador de Steam del juego, si aceptas cambiarlo | `….bak-<fecha>` |

## Versiones de la toolbox

Cada versión publicada está en [Releases](https://github.com/fitamix/ps5-bazzite-toolbox/releases) con sus
novedades, y el historial completo en [CHANGELOG.md](CHANGELOG.md). La numeración sigue `MAYOR.MENOR.ARREGLO`:

- **MENOR** (1.**1**.0): bloques de ajustes, opciones o comprobaciones nuevas. Tras actualizar, la opción 51
  (`--setup`) ofrece solo lo nuevo que tengas pendiente.
- **ARREGLO** (1.0.**1**): correcciones, sin nada nuevo que aplicar.
- **MAYOR** (**2**.0.0): algo que cambia cómo se usaba (opciones renombradas, formato de las respuestas guardadas).
  Las notas dicen qué hacer.

Al abrir el menú, la caja mira (en 4 segundos como mucho, y sin decir nada si no hay red) si hay una versión más
nueva y lo avisa. La opción 61 (`--self-update`) muestra las novedades, pregunta, descarga, comprueba el SHA-256,
guarda la copia anterior como `….v<versión>` (solo la última) y sustituye la instalada (o, si no la instalaste, el
fichero que ejecutas). Tus respuestas guardadas no se tocan.

## Cosas que se hacen a mano

- Cambiar la contraseña (`passwd`): la de serie es `ps5` y SSH está abierto en la red.
- Steam: zona horaria e idioma propios, rango RGB **Full** en el modo juego y en el escritorio.
- EmuDeck: instalador **SteamOS**, dispositivo **Steam Machine**, ubicación **Internal**.
- DualSense: en una PS5 Pro (o en imágenes v2.x sin la dirección compartida), emparejarlo por Bluetooth en un perfil propio (PS + Cuadrado). En la original y la Slim con la imagen v3.0 o posterior, el emparejamiento con la PS5 es compartido.
- Para un informe de fallo al autor de la imagen: su `ps5-report`.

## Licencia

[MIT](LICENSE).
