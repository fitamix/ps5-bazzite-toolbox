# Cambios

Formato: [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/). Numeración: `MAYOR.MENOR.ARREGLO`
(ver «Versiones de la toolbox» en el [README](README.md)).

## [Sin publicar]

## [1.20.1] - 2026-12-18

### Arreglado

- **Parte `memoria`: elegir «ninguno» no se guardaba.** Una lista vacía se cambiaba por la de por defecto al arrancar, así
  que el bloque `memory` seguía saliendo pendiente y la opción 51 volvía a proponer los cuatro ajustes.

## [1.20.0] - 2026-12-18

### Añadido

- **Monitor web, recuadro Memoria** (arriba, a lo ancho): una barra con los 16 GB de la consola repartidos en firmware,
  VRAM, programas, gráfica en RAM (GTT), zram y disponible, con la cifra de cada parte; debajo, cuánto guarda la zram,
  lo que ocupa de verdad y cuánto le cabe aún, y el swap en disco, en verde si está sin usar y en naranja si se usa
  («memoria agotada, tirones»). Deja claro que GTT y zram están dentro de la RAM y que «disponible» cerca de 0 es normal.
- **Monitor web, recuadro Swap**: separa la zram del swap en disco. Arriba, lo guardado en la zram y su límite (datos
  sin comprimir); debajo, lo que de verdad ocupa en la RAM («comprimida») y el swap en disco, que se pone en naranja
  con «(tirones)» en cuanto se usa. Antes mostraba la suma de las dos (p. ej. 6,6 / 22,6) y costaba de leer.

- **Bloque `usbdisk`, parte nueva `usbawake`**: mantiene siempre despierto el disco USB del que arranca la consola.
  Desde la imagen v3.5.11, `99-ps5-usb-power.rules` deja dormir los discos USB (`usb-storage`) tras 2 s sin uso y, con
  el sistema en ese disco, cada despertar puede dar un tirón (`xhci_pci.ps5_ariel_lpm=0` no lo evita). Una regla de
  udev (`/etc/udev/rules.d/99-zz-ps5-bazzite-toolbox-usb-awake.rules`), leída después de la de la imagen, pone
  `power/control=on` solo en ese dispositivo y su disco, y se aplica también en el momento. No aplica si no arrancas
  desde USB ni en imágenes anteriores a la v3.5.11.

### Arreglado

- **Detección del disco de arranque en imágenes v3.5 o posteriores**: ahí `/` es composefs (sin dispositivo de
  bloque) y la toolbox no encontraba el disco, así que `usbquirk`, `disk` y el diagnóstico daban el disco por no USB.
  Ahora lo busca en `/sysroot` o `/var` cuando `/` no es un disco.
- **Versión de la imagen en v3.5.12**: ya no existe `/etc/ps5-bazzite-deck-version`; la versión se lee siempre que
  falte del `deck=` de `/usr/share/ps5-bazzite-bootc/VERSION`, así que las comprobaciones por versión vuelven a funcionar.
- **Deshacer de `cmdline.txt` peligroso**: los bloques `language` (`bootlang`), `usbdisk` (`usbquirk`), `vram`, `gpu40`,
  `splash` y `fans` y los README decían «copia un `cmdline.txt.bak-*` encima». En las imágenes bootc `cmdline.txt`
  lleva `ostree=/ostree/boot.N/<suma>` y una copia antigua puede apuntar a un despliegue que ya no existe (la consola no
  arranca). Ahora dicen que se quite la opción a mano (en bootc, después `sudo ps5-bootc-sync`); las copias `.bak-*` se
  siguen haciendo, solo de referencia.
- **Bloque `vram` en imágenes v3.2 o posteriores**: ahí la imagen pone la VRAM (2 GB, una vez por instalación) y una GTT
  de 10 GB (`ttm.pages_limit=2621440`). El bloque ya no se recomienda por defecto, da por buena la GTT de la imagen en vez
  de exigir 12 GB (antes salía siempre pendiente), no avisa por debajo de 4 GB, y si pides 12 GB solo cambia
  `ttm.pages_limit` (nunca `ttm.page_pool_size`). Quitado lo que quedaba de `/etc/ps5-bazzite-deck/vram-floor`, que la
  imagen ya no usa. El diagnóstico ya no avisa de «VRAM menor de 2 GB» en esas imágenes. Las anteriores, como antes.
- **Bloque `memory` en imágenes v3.2 o posteriores**: `swapdisco` no aplica (la imagen trae su propio fichero de swap
  de 10 GB, `/var/swap/swapfile`; se apaga con `sudo touch /etc/ps5-bazzite-deck/swap-off`), salvo que ya lo tuvieras
  puesto, y entonces se sigue mostrando para poder quitarlo. `zram` se sigue recomendando también ahí: con la zram de la
  imagen (la mitad de la RAM, `zstd`) un emulador pesado la llenó a los 20-25 min y desbordó al disco USB con tirones;
  con toda la RAM y `lz4`, 84 min sin tocar el disco (VivaLaVent #214). `memoria` explica que es una alternativa no
  comparada con el diseño de la imagen.
- **`swapdisco` con SELinux**: el fichero creado con `dd` no llevaba la etiqueta `swapfile_t` y, con SELinux activo,
  podía no activarse al arrancar. Ahora se la pone (`chcon -t swapfile_t`, como la imagen con el suyo), también a uno ya
  creado, y solo lo da por aplicado con la etiqueta.
- **Bloque `fans` con Oberon**: `ps5-perf status` nunca dice «: on», así que el bloque salía siempre pendiente y con «sí»
  por defecto. Con Oberon ya no se recomienda, no ofrece el modo tools (`ps5boost` al máximo pelea con Oberon y con el
  ahorro de reloj de la GPU; si estaba activado, lo desactiva) y solo queda el objetivo del ventilador
  (`ps5_fan.target=`).
- **`kernelmsg` en imágenes v3.5 o posteriores**: no aplica (el mensaje «Salina poller» ya es de depuración y `quiet`
  deja la consola en 4), salvo que ya estuviera aplicado; el diagnóstico solo cuenta esos mensajes en imágenes anteriores.
- **`splash` en imágenes v3.4 o posteriores**: ya no se recomienda por defecto (la imagen arregló su pantalla de carga);
  sigue disponible.
- **`controller` (`bt`)**: no aplica cuando el `ps5-bt-revive` de la imagen ya recarga `btusb` si falta `hci0`, salvo
  que ya tuvieras `ps5-bt-guard`.
- **Temperatura en el diagnóstico**: leía `sensors`, que lee todos los sensores; ahora solo `k10temp`/`amdgpu`, como el
  monitor (leer otros sensores de la PS5 en imágenes antiguas podía apagar la consola).

## [1.19.0] - 2026-12-15

### Añadido

- **Bloque `mouse`** (grupo `basic`): ratón más rápido en el modo juego. El modo juego no usa la velocidad ni la
  aceleración del ratón del escritorio y, con un ratón o el touchpad de un teclado, el cursor apenas avanza en una tele
  4K. El bloque pide un multiplicador (1 = normal) y lo pasa a gamescope (`--mouse-sensitivity`) desde
  `~/.config/environment.d/91-ps5-bazzite-toolbox-mouse.conf`. Cuenta la próxima vez que entras en el modo juego. No
  se aplica por defecto: es a tu gusto.
- **`copiarNas --apagar`**: apaga la consola cuando terminan todas las copias (bien o mal; el resultado queda en
  `copiarNas -e`). Con rutas, copia y programa el apagado; sin rutas, lo programa para las copias que ya están en
  marcha. `copiarNas --no-apagar` lo anula y `copiarNas -e` avisa si está previsto. El apagado lo hace una unidad de
  usuario de systemd, así que sigue aunque cierres la terminal y no pide contraseña.

## [1.18.1] - 2026-11-25

### Arreglado

- **Opción 51**: si todos los ajustes están aplicados, ya no pregunta «¿Aplico ahora los que faltan?»; dice que no falta
  nada y recuerda la opción 52 para cambiar uno concreto.
- **Bloque `monitorweb`**: si la regla del cortafuegos para el puerto del monitor ya existe, no la vuelve a añadir (antes
  salía el aviso `Warning: ALREADY_ENABLED` de `firewall-cmd`, inofensivo pero confuso).
- Los bloques `vram` y `usbdisk` solo piden apagar o reiniciar si de verdad cambia algo (VRAM, GTT o las letras del
  disco USB); si lo elegido ya es lo que usa la consola, lo dicen.

## [1.18.0] - 2026-11-24

### Añadido

- **Los ajustes de la consola van en 19 bloques y 5 grupos**, con nombres en inglés, en el orden en que se aplican:
  `basic` (language usbdisk controller splash kernelmsg warmreboot), `performance` (vram gpu40 memory fans), `nas` (nas),
  `games` (emulators portproton unifideck) y `desktop` (trash firewall browsers space monitorweb). El nombre de un grupo
  vale donde vale el de un bloque: `--setup --only performance`, `--setup --only vram,nas`; la opción 52 lista los
  grupos con sus bloques, y la lista de ajustes pone el título de cada grupo. El README agrupa igual la tabla y las
  secciones.
- **Bloques con varias partes.** Un bloque que reúne varios ajustes enseña primero sus partes (✔ hecha, · pendiente,
  – no aplica aquí) y luego pregunta por cada parte pendiente, con su propia explicación; un bloque de una sola parte
  pregunta una vez. Si lo pides por su nombre (`--only X`, opción 52), las partes ya hechas se ofrecen otra vez (por
  defecto, no) para cambiar sus valores. Cada parte guarda su propia respuesta (`SKIP_<parte>`) con el nombre que tenía
  como bloque, así que las respuestas anteriores y lo que ya estaba aplicado siguen contando. Decir que no a un bloque
  entero es decir que no a cada una de sus partes pendientes; el estado enseña «no aplicado (lo decidiste)» cuando has
  rechazado todas.
  - `language`: `locale` (idioma, teclado y zona horaria) y `bootlang` (idioma y teclado ya desde el arranque).
  - `usbdisk`: `usbquirk` (`usb-storage.quirks` sin UAS para el disco USB de arranque) y `disk` (sin consultas SMART de KDE).
  - `controller`: `bt` (`ps5-bt-guard`) y `steambt` (Bluetooth de Steam siempre activado).
  - `memory`: `zram`, `swapdisco` y `memoria` (en pruebas, sin aplicarse por defecto).
  - `nas`: `nas` (monta el NAS y enlaza las ROMs de EmuDeck/ES-DE), `copiar` (comando `copiarNas` y enlace `~/NAS`), `bios`
    y `media`. Si tienes un NAS, te pregunta todo lo que se puede hacer con él.
  - `emulators`: `esde` (arregla el `es_systems.xml` de EmuDeck y añade Citra) y `rpcs3` (mando de la PS5 en modo juego).
  - `portproton`: `portproton` (ajustes por defecto) y `exeactions` (acciones de Dolphin sobre un `.exe`).
  - Bloques de una parte con nombre nuevo: `splash` (`arranque`), `kernelmsg` (`consola`), `trash` (`papelera`),
    `browsers` (`navegadores`) y `space` (`spacetool`).
- **Partes `bootlang`, `usbquirk`, `exeactions` y `spacetool`**: son lo que antes hacían `cmdline` y `atajos`, ahora por
  separado. `bootlang` pone `locale.LANG` y `vconsole.keymap` en `cmdline.txt`; `usbquirk`, el `usb-storage.quirks` del
  disco USB de arranque; `exeactions`, el botón derecho de Dolphin sobre un `.exe` (instalar, cambiar aislamiento,
  desinstalar); `spacetool`, «Ver lo que ocupa cada carpeta» y el comando `espacio`. Deshacer: `sudo cp
  /efi/cmdline.txt.bak-<fecha> /efi/cmdline.txt` (las dos primeras) y `rm ~/.local/share/kio/servicemenus/ps5-bazzite-toolbox-*.desktop;
  sudo rm /usr/local/bin/espacio` (las otras).
- **El bloque `vram` incluye la GTT**: tras elegir la VRAM pregunta (sí por defecto) si añadir
  `ttm.pages_limit=3145728 ttm.page_pool_size=3145728` a `cmdline.txt` (GTT de 12 GB: la gráfica puede tomar RAM
  prestada hasta 12 GB; sin ello el límite del kernel es la mitad de la RAM; no reserva nada), con copia previa
  `cmdline.txt.bak-<fecha>`. La respuesta se guarda como `VRAM_GTT=on|off`, y el bloque cuenta como aplicado solo con
  los parámetros `ttm`, salvo que hayas dicho que no. Con menos de 4 GB de VRAM pide confirmación (la imagen aconseja 4
  GB o más). Desde la imagen v3.0.2 el modo juego se guarda 512 MiB de VRAM para su propia imagen
  (`/etc/ps5-bazzite-deck/vram-floor`), así que llenar la VRAM ya no saca a los juegos del modo juego («Failed to pin
  framebuffer»): 4 GB de VRAM + 12 GB de GTT bastan para juegos de PC pesados y dejan mucha más RAM a los emuladores que
  6 GB. Medido: un juego de PC pesado de Unreal Engine, 40 min con la VRAM llena y hasta 1,4 GB desbordados a la GTT, sin
  cierres; un emulador de Switch 2, más de 2 h antes de los tirones de memoria, frente a ~35 min con 6 GB.
  Deshacer: `sudo cp /efi/vram.txt.orig /efi/vram.txt` y quitar los parámetros `ttm` de `cmdline.txt` (o copiar encima
  un `cmdline.txt.bak-*`).
- **Bloque `browsers`** (parte `navegadores`; sustituye a `brave` y `edge`): trata los navegadores Flatpak que haya
  instalados (Brave, Microsoft Edge) sin la Cartera de KDE y pregunta por cada uno; no aplica si no hay ninguno; por
  defecto, no. Deshacer: borrar la línea de `brave-flags.conf` o `edge-flags.conf`.

### Cambiado

- **Bloques renombrados o reunidos** (el nombre antiguo sigue valiendo con `--only` y en la opción 52):

  | Antes | Ahora |
  |---|---|
  | `locale`, `cmdline` | `language` (`locale`, `bootlang`) y `usbdisk` (`usbquirk`) |
  | `disk` | `usbdisk` (`disk`) |
  | `bt`, `steambt` | `controller` (`bt`, `steambt`) |
  | `arranque` | `splash` |
  | `consola` | `kernelmsg` |
  | `hdmi` | parte de `warmreboot` (ofrece `ps5-hdmi-kick`, respuesta `HDMI_KICK`) |
  | `zram`, `swapdisco`, `memoria` | `memory` (con esos tres nombres como partes) |
  | `nas`, `copiar`, `bios`, `media` | `nas` (con esos cuatro nombres como partes) |
  | `esde`, `rpcs3` | `emulators` (`esde`, `rpcs3`) |
  | `portproton`, `atajos` | `portproton` (`portproton`, `exeactions`) y `space` (`spacetool`) |
  | `papelera` | `trash` |
  | `brave`, `edge` | `browsers` (`navegadores`) |

- **Nombres antiguos con `--only` y la opción 52:** los de una parte ejecutan solo esa parte (`--only zram`, `--only bt`,
  `--only locale`, `--only hdmi`…); `cmdline` ejecuta `bootlang` y `usbquirk`; `atajos`, `exeactions` y `spacetool`;
  `brave` y `edge`, `navegadores`. `updates`, `wifi` y `cpufreq` dicen que ya no existen.
- **Migración:** tus respuestas a los bloques antiguos se conservan. Un «no» a `cmdline` pasa a `bootlang` y `usbquirk`;
  un «no» a `atajos`, a `exeactions` y `spacetool`; un «no» a `brave` y a `edge` a la vez, a `navegadores`; un «no» a
  `hdmi`, a `HDMI_KICK=off`. Tras actualizar, `vram` aparecerá como pendiente hasta que respondas la pregunta de la GTT
  (`--setup --only vram`).
- **`memoria`** (sigue en pruebas y sin aplicarse por defecto): las medidas ahora son con 4 GB de VRAM y los cuatro
  ajustes puestos: un emulador de Switch 2 aguantó más de 2 h sin tirones de memoria y la presión no pasó del 7 %
  (antes, con 6 GB de VRAM y ~8,7 GB de RAM, la presión llegó al 3,5 %).
- **La opción de VRAM**: la lista ofrece 2, 4, 5, 6 y 8 GB (0,5 GB sigue pudiéndose escribir).
- El README ya no dice que el «mando compartido» de la imagen v2.x desactiva el reinicio en caliente en el IW620
  (`ps5-bt-address off`): desde la imagen v3.0 la dirección Bluetooth solo de Linux existe solo en la PS5 Pro; en la
  original y la Slim el emparejamiento con la PS5 es siempre compartido.
- El aviso final «empareja el DualSense en un perfil propio» solo sale en una PS5 Pro o en imágenes v2.x sin la
  dirección compartida.
- El README y el CHANGELOG ya no nombran ningún juego concreto.

### Quitado

- **Bloque `updates`**: solo servía a imágenes que no son bootc (bloqueaba las actualizaciones automáticas y el kernel,
  Mesa, el firmware y gamescope en `dnf`). Una instalación antigua se deshace con
  `sudo systemctl unmask uupd.timer rpm-ostreed-automatic.timer; sudo rm /etc/dnf/libdnf5.conf.d/90-ps5-hold.conf`.
- **Bloque `wifi`**: solo servía a imágenes anteriores a la v1.5.0. La parte de `cmdline` que quitaba
  `module_blacklist=moal` de `cmdline.txt` tampoco existe ya. Para deshacer lo que dejó: `sudo rm -f
  /etc/NetworkManager/conf.d/99-ps5-no-wifi.conf; sudo systemctl unmask wpa_supplicant.service; sudo systemctl restart
  NetworkManager`.
- **Bloque `cpufreq`**: las imágenes v2.11 o posteriores ya ponen el `rate_limit_us` de `schedutil` a 10 ms ellas mismas
  (VivaLaVent, incidencia #53). Una instalación antigua no estorba; para quitarla:
  `sudo systemctl disable ps5-cpufreq-calm; sudo rm /usr/local/sbin/ps5-cpufreq-calm /etc/systemd/system/ps5-cpufreq-calm.service`.
- Los bloques `hdmi`, `brave`, `edge`, `atajos`, `cmdline` y los demás nombres antiguos como bloques propios de la lista
  (sus nombres siguen valiendo en `--only`).

## [1.17.0] - 2026-11-22

### Añadido

- **Bloque de ajustes `memoria`** (en pruebas, no se aplica por defecto): ajustes de memoria de Linux para emuladores
  que llenan la RAM, de la guía de [lichii-bc250](https://github.com/lethevimlet/lichii-bc250) (medidos en una AMD
  BC-250, el mismo chip que la PS5). Pregunta cada uno: `vm.swappiness = 10`, `vm.compaction_proactiveness = 100`,
  `vm.watermark_scale_factor = 300` (en `/etc/sysctl.d/99-ps5-memoria-*.conf`) y una red de seguridad de systemd-oomd
  para la sesión (cierra lo que llena la memoria tras 20 s al 80 % en vez de dejar la consola colgada). Probado en una
  PS5 original con lichii-bc250: la carga de zona más grande tuvo la presión de memoria al 3,5 % como mucho.
  Deshacer: borrar esos ficheros, `sudo systemctl daemon-reload` y reiniciar.

### Cambiado

- Las explicaciones de los bloques `zram` y `swapdisco`, el README y el CHANGELOG ya no nombran juegos concretos:
  las medidas se describen de forma genérica.

## [1.16.1] - 2026-11-16

### Cambiado

- **«toolbox» en vez de «caja de herramientas»** en los mensajes, el README y la entrada del menú de aplicaciones
  («Toolbox PS5»). La entrada del menú de KDE ya instalada conserva su nombre antiguo hasta reinstalarla (opción 63).

## [1.16.0] - 2026-11-16

### Añadido

- **Bloque de ajustes `consola`** (recomendado): baja el nivel de mensajes del kernel en la pantalla de texto
  (`kernel.printk = 4 4 1 7` en `/etc/sysctl.d/20-consola-silenciosa.conf`, y `sysctl -w` para que cuente ya). El kernel
  de la PS5 escribe «Salina poller: lock busy, rescheduling» unas 390 veces por minuto con un DualSense por Bluetooth, y
  con el nivel 7 llenaban la consola de texto que sale cuando gamescope pierde la pantalla. Los mensajes siguen en
  `journalctl -k`. Deshacer: `sudo rm` del fichero y reiniciar.
- **Icono «Cerrar PortProton» en el escritorio** (bloque `portproton`): `cerrar-portproton.desktop` ejecuta
  `flatpak kill ru.linux_gaming.PortProton` y cierra a la fuerza todo lo que PortProton tenga en marcha (un juego
  colgado, Wine, el icono de la bandeja). Ojo: cierra todos sus juegos a la vez. Borrar el icono lo deshace; el bloque
  queda pendiente hasta que exista.

### Cambiado

- **Lexar ES3 (`21c4:0003`): `u` en vez de `um`** en `usb-storage.quirks`. Sin UAS basta: en la práctica va estable
  desde hace días sin limitar las transferencias a 32 KB. El bloque `cmdline` propone ahora `u`; la letra `m` sigue
  disponible para otros discos que la necesiten.

## [1.15.0] - 2026-11-15

### Añadido

- **El mando de la PS5 en RPCS3 en modo juego** (bloque de ajustes `rpcs3`, recomendado si usas RPCS3): el jugador 1
  pasa del gestor Evdev al gestor DualSense propio de RPCS3, con la misma distribución. En modo juego Steam se queda el
  DualSense para su mando virtual y Evdev no podía abrirlo: ni los juegos ni el modo Big Picture de RPCS3 respondían.
  El nombre del mando va entre comillas (`"DualSense Pad #1"`): sin ellas el `#` se lee como comentario.
- **Utilidad `utils/y2jb-icon.py`** (fuera de la toolbox, como `ps5-fw4-gpt-fix.py`; sale en cada release): el icono
  propio de un YouTube que arranca Linux ya no desaparece en cada uso. El autoloader de Y2JB (itsPLK) volvía a poner el
  suyo porque lo compara con el que lleva dentro de su `download0.dat`; la utilidad cambia ese, del mismo tamaño, y lo
  hace todo por FTP con copia para deshacer. Probado en la consola (FW 4.50). Los README tienen ahora la sección
  «Utilidades fuera de la toolbox».

## [1.14.0] - 2026-11-14

### Cambiado

- **Menú nuevo, por áreas y con números que ya no se mueven**: lo más usado primero (juegos de Windows 11-15,
  pantalla y sesión 21-25, ficheros 31-33, diagnóstico 41-44, ajustes 51-52, sistema y toolbox 61-63). Cada área tiene
  su decena y las opciones nuevas van al final de la suya, así que ninguna otra cambia de número. Cada opción tiene
  además una palabra que se puede escribir en vez del número (`instalar`, `art`, `copias`, `espacio`…; sale en gris).
  Nuevas en el menú: carátulas de Steam (13) y copias con el NAS (32). «Ver ajustes» y «aplicar los pendientes» pasan a
  ser una sola (51: enseña cómo están y pregunta si aplicar los que faltan). La primera vez avisa del cambio.

## [1.13.0] - 2026-11-13

### Añadido

- **Copias con el NAS sin trabar el sistema** (bloque de ajustes `copiar`, recomendado si tienes el bloque `nas`):
  el comando `copiarNas ORIGEN... DESTINO` (y el enlace `~/NAS`). La dirección la da dónde está cada ruta; las del
  NAS se escriben con `~/NAS/…` o `nas:RUTA`. Mide lo que hay que copiar, mira el espacio libre y pregunta; `rsync`
  corre en segundo plano como unidad de usuario de systemd con la prioridad de disco más baja, así que el sistema no
  se queda pillado con un disco USB (con FileZilla, la presión de disco llegaba al 53 %) y la copia sigue aunque
  cierres la terminal o pases al modo juego (que cierra las ventanas del escritorio). Repetirla sigue donde iba.
  `copiarNas -e` enseña y sigue las copias; `--parar` las para. Ayuda: `copiarNas -h`. También como `--copy`.
- **Carátulas de Steam para los juegos no-Steam** (al añadir un juego a Steam, también desde Dolphin; en «Mis juegos»,
  opción 5 de cada juego o `c` para todos los que no tienen portada; o `--art`): busca el juego en la tienda de Steam
  (sin cuenta) y pone portada, horizontal, fondo y logo; lo que falte y el icono pequeño, de SteamGridDB con tu propia
  clave (se pide una vez). Enseña lo que encuentra y pregunta cuál es; no sustituye carátulas sin preguntar. Antes los
  juegos llegaban a Steam sin carátulas y había que ponerlas a mano con el plugin de Decky.
- **Juegos .NET al prefijo DOTNET**: al instalar un juego, si su `.exe` es un programa .NET (C#, XNA, FNA; se ve en su
  cabecera) propone usar el prefijo `DOTNET` de PortProton, que ya trae .NET 2.0-4.8 y 6-9 (lo descarga la primera
  vez). En `--libs`, elegir .NET para un juego ofrece lo mismo en vez de instalarlo con winetricks. Visto con River City
  Ransom: Underground: con Wine Mono se caía al arrancar, y `dotnet48` de winetricks en un prefijo nuevo no bastó
  (Wine Mono seguía registrado y faltaba `mscoree.dll`); en `DOTNET` funciona.
- **Papelera sin límite** (bloque de ajustes `papelera`): KDE la limita al 10 % del disco y, llena, Dolphin no deja
  borrar una carpeta grande («la papelera está llena»). El bloque quita el límite (con copia de `ktrashrc`).
- **Unifideck con Python 3.15** (bloque de ajustes `unifideck`, solo si lo tienes): esta imagen trae Python 3.15 y
  Unifideck 0.8.0 solo acepta hasta la 3.14, así que no lanzaba ningún juego de Windows (Epic, GOG; «No Python 3.10+
  interpreter found», su incidencia #518). El bloque añade la versión del sistema a su lista, con copia, y comprueba que
  funciona. Al actualizar el plugin se pierde: repite el bloque. Cuando lo arreglen, el bloque ya no toca nada.

### Arreglado

- **Carátulas (`--art`)**: las preguntas no esperaban la respuesta (leían del propio script) y se cerraba con un error.

## [1.12.1] - 2026-11-12

### Cambiado

- **Menú: las librerías son la opción 13**, junto a las demás de PortProton, así que las siguientes suben un número:
  «Ver lo que ocupa cada carpeta» pasa a la 14, los ajustes a la 15, 16 y 17, la imagen a la 18, actualizar la caja a la
  19, instalarla a la 20 y la copia de seguridad a la 21. Los avisos y el README ya citan los números nuevos.

## [1.12.0] - 2026-11-12

### Añadido

- **Librerías de Windows en un prefijo de PortProton** (opción 21 o `--libs`, que enseña cada prefijo con los juegos
  que lo usan; también desde un juego: en «Mis juegos», `--libs Juego.exe` o al probar uno nuevo, respuesta `l`). Para
  los juegos que dicen que necesitan «Microsoft Visual C++ 2015-2022 Redistributable» u otras librerías que Windows
  trae y un prefijo nuevo no. Ofrece las habituales (Visual C++ de 2005 a 2022, `d3dcompiler_47`, XACT, PhysX, OpenAL
  y .NET 4.8) y cualquier otra por su nombre de winetricks o por la DLL que dice el error (`MSVCR120.dll` →
  `vcrun2013`, buscada en el catálogo de winetricks), dice cuáles tiene ya el prefijo y las instala con el
  `winetricks` de PortProton dentro de su Flatpak, con la versión de Proton del juego y una pantalla (por SSH, la de
  la sesión). El menú de PortProton para esto nunca funcionó aquí, y el instalador de Visual C++ falla sin pantalla
  (estado 203). Visto con Dead as Disco. Antes copia el registro del prefijo en `bak-libs-FECHA`. Enseña cada paso
  (descarga, instalador) mientras trabaja, y con Ctrl+C para y dice cuál quedó a medias.

## [1.11.2] - 2026-11-12

### Arreglado

- **Idioma de los juegos instalados desde el escritorio.** El escritorio KDE guarda su propio idioma en
  `~/.config/plasma-localerc`, que en estas imágenes se queda en `C.UTF-8` (inglés) desde el primer arranque aunque el
  sistema pase a español. Lo que se abre desde él lo hereda: al instalar un juego con «Instalar en PortProton y Steam»
  de Dolphin, la caja creía que el sistema estaba en inglés y dejaba el emulador de Steam del juego en `english`
  (visto con BLACKWOOD). Ahora, si el idioma recibido es `C` o `POSIX`, usa el del sistema (`/etc/locale.conf`).
- **Bloque `locale`: también el idioma del escritorio.** Escribe el idioma en `plasma-localerc` (`LANG` y la lista de
  traducciones, p. ej. `es_ES:es`), con copia `.bak-*`. Donde ya estaba aplicado, sale como pendiente si el escritorio
  sigue en otro idioma. Cuenta la próxima vez que se entra en el escritorio.

## [1.11.1] - 2026-11-12

### Añadido

- **Teclado del modo juego en el bloque `locale`.** El modo juego (gamescope) no lee el teclado del sistema: con un
  teclado físico escribía como uno US aunque el sistema estuviera en español (por ejemplo, no salía la @ al iniciar
  sesión en el navegador de un plugin de Decky). El bloque escribe ahora la distribución del sistema en
  `~/.config/environment.d/90-ps5-bazzite-toolbox-keyboard.conf` (`XKB_DEFAULT_LAYOUT`), que el modo juego lee al
  arrancar. En una consola con `locale` ya aplicado, sale como pendiente hasta repetirlo.

### Arreglado

- **`--only` sin lista de bloques:** fallaba con `line 71: 2: unbound variable`; ahora explica cómo se usa
  (`--only vram,nas`) y sale.
- **Bloque `esde`:** el recuento de líneas de Windows salía como «(ahora hay 0» y «0)» en dos líneas cuando no quedaba
  ninguna; ahora sale un solo número.

## [1.11.0] - 2026-11-11

### Añadido

- **Interfaz en inglés.** La caja de herramientas habla español o inglés: elige sola según el idioma del sistema
  (`LANG`, `LC_ALL` o `LC_MESSAGES`; si empieza por `es`, español; si no, inglés). Se fuerza con `--lang es|en`, que
  además lo guarda en `TOOLBOX_LANG` del fichero de ajustes. En español, los textos son los de siempre. En inglés se
  aceptan `y`/`yes` en las preguntas (`[Y/n]`), y para borrar un juego se puede escribir `DELETE` además de `BORRAR`.
- **README en inglés y en español.** `README.md` pasa a estar en inglés (es lo que GitHub enseña) y el español sigue
  en `README.es.md`; cada uno enlaza al otro arriba del todo.
- **Aviso del arreglo para el firmware 4.x arriba del README.** Un recuadro destacado explica que las imágenes bootc
  no montan en la PS5 con el firmware 4.03 o 4.50 y cómo arreglarlas con `utils/ps5-fw4-gpt-fix.py`.

### Cambiado

- **Bloque `cpufreq` en la v2.11 y posteriores:** sale como «no aplica». Desde la v2.11, el kernel de VivaLaVent ya hace
  que el regulador revise la frecuencia cada 10 ms
  ([#53](https://github.com/VivaLaVent/ps5-bazzite-deck/issues/53)). Si ya estaba instalado, se queda, y se puede quitar
  con `sudo systemctl disable ps5-cpufreq-calm`.
- **Resumen de `--setup`:** el aviso de emparejar el DualSense a mano solo sale si Linux usa su propia dirección
  Bluetooth. Con `ps5-bt-address off`, los emparejamientos de la PS5 se importan al arrancar y no hay nada que emparejar.

## [1.10.4] - 2026-11-10

### Añadido

- **Bloque `cpufreq`: menos calor y menos ventilador en reposo.** El driver de frecuencia de la imagen deja que el
  regulador `schedutil` revise la frecuencia cada 0,075 ms. En reposo eso son unos 275 cambios por segundo; el propio
  regulador gasta un 20 % de un núcleo y los núcleos no bajan de 2,3–2,6 GHz. El servicio `ps5-cpufreq-calm` lo
  pone a 10 ms en cada arranque. Medido en la v2.10: unos 90 cambios por segundo, un 8 % de un núcleo y 1,25 GHz de
  media. Jugando, la CPU sigue llegando a su máximo.

## [1.10.3] - 2026-11-10

### Añadido

- **`utils/ps5-fw4-gpt-fix.py`:** hace que una imagen bootc, o un disco grabado con ella, monte en una PS5 con el
  firmware 4.x (VivaLaVent/ps5-bazzite-deck#47). Pone el primer sector utilizable de la tabla GPT en 34 en lugar de
  2048. Va también como fichero de cada release. Ver «Utilidades» en el README.

### Arreglado

- **Instalaciones bootc:** los bloques que tocan `cmdline.txt` o `vram.txt` (ventiladores, arranque rápido, VRAM, GPU)
  los buscaban en `/efi`, que en bootc no existe: allí la partición de arranque está en `/boot/efi`. Las opciones
  añadidas a `cmdline.txt` se conservan en las actualizaciones de bootc.
- **Monitor (opción 4) y diagnóstico: VRAM y GTT a 0 con el kernel 7.3 (v2.10).** Ese kernel da también a cada salida
  de vídeo (`card0-DP-1`) un enlace `device`, y se tomaba el primero, sin los datos de memoria. Ahora se usa el de la GPU.

## [1.10.2] - 2026-11-10

### Añadido

- **Bloque `fans`: temperatura objetivo en las imágenes v2.8.1 y posteriores.** La v2.8 quitó `ps5-perf fan` y el
  objetivo quedaba en los 91 °C de Sony; la v2.8.1 lo devuelve como parámetro de arranque (`ps5_fan.target=`, 80 °C
  si no se pone). La caja lo detecta y escribe ese parámetro en `/efi/cmdline.txt` (con copia previa; 60–91 °C,
  cuenta desde el siguiente reinicio). En imágenes anteriores sigue como antes, con `ps5-perf`.

## [1.10.1] - 2026-11-09

### Arreglado

- **El monitor web ya no se para solo al mirar otra pestaña.** La página dejaba de preguntar en segundo plano y el
  monitor se paraba a los 30 s sin nadie mirando: al volver pedía guardar o descartar, como si hubieras pulsado
  «Parar». Ahora la página sigue preguntando cada 15 s aunque no esté visible, y el monitor solo se para tras
  10 minutos sin ninguna página abierta.

## [1.10.0] - 2026-11-09

### Añadido

- **Bloque `arranque`: sin la pantalla de carga** (*plymouth*: `plymouth.enable=0 rd.plymouth=0` en
  `/efi/cmdline.txt`). Solo pone el logo, y una vez dejó el arranque parado 3 minutos hasta pulsar `Ctrl+Alt+F3`.
  Recomendado; cuenta desde el siguiente reinicio. `cardwired` no se toca: el modo juego arranca Steam con
  `cardwire launch`.
- **Bloque `steambt`: el Bluetooth de Steam, siempre activado.** Con él desactivado, Steam apaga el adaptador al
  entrar al modo juego y el mando no conecta. Bazzite lo deja así cuando reinicia Steam tras varias caídas seguidas
  del modo juego. Un servicio de usuario lo vuelve a activar antes de cada sesión, con Steam cerrado; si ya está
  activado no toca nada. Recomendado; para cualquier PS5.

## [1.9.6] - 2026-11-09

### Cambiado

- **`--setup --all` respeta los «sí» que ya diste.** Antes aplicaba solo la respuesta por defecto de cada bloque, así
  que los opcionales (`gpu40`, `monitorweb`, `swapdisco`, `bios`, `media`…) se saltaban aunque los hubieras aceptado
  antes. Ahora, si `~/.config/ps5-bazzite-toolbox.conf` recuerda que dijiste que sí, los aplica también: copiando ese
  fichero a una instalación nueva y ejecutando `--setup --all` queda como la anterior.

## [1.9.5] - 2026-11-08

### Añadido

- **Bloque `zram`: elegir el compresor** además del tamaño. Explica cada uno (`lz4`: muy rápido, guarda ~1,7–2 a 1,
  recomendado para jugar; `zstd`: el de Bazzite, guarda ~2,5–3 a 1 pero con la RAM llena se nota en tirones;
  `lzo-rle`: el del kernel) y comprueba que el kernel tenga el elegido. Propone `lz4`: con Lichii (Switch 2)
  quitó las caídas a 2–5 FPS cada ~25 s y la RAM libre media pasó de 54 a 458 MB. Muestra el compresor que se usa
  ahora. Quien ya tenía el bloque aplicado lo verá pendiente hasta elegir compresor. Si existe `91-lz4.conf` (la
  prueba a mano), lo borra porque lo cubre el bloque.

## [1.9.4] - 2026-11-08

### Quitado

- **El acceso «Colección PortProton» del escritorio** (bloque `atajos`): ya no se crea ni se revisa. Instalar,
  cambiar el aislamiento o desinstalar un juego ya actualizan la colección de Steam, y la opción 12 lo hace a mano. Al
  aplicar el bloque se borra el que hubiera.

## [1.9.3] - 2026-11-08

### Añadido

- **Bloque `swapdisco`: swap en el disco** detrás de la zram, para que los programas que se quedan sin memoria vayan
  más lentos en vez de cerrarse («escasez de memoria evitada»). Tamaño a elegir (8, 16, 24 o 32 GB; 0 = quitarla),
  prioridad 10 (solo se usa con la zram llena) y activa en cada arranque. No se aplica por defecto: en un disco USB,
  mucha escritura en la swap puede congelar el sistema unos segundos, y lo explica. Probado con Lichii (Switch 2):
  sin ella el kernel lo cerraba a los 9 minutos; con ella siguió.
- **Monitor (opción 4 y web): la swap en disco aparte.** Cuánto hay en el disco, el pico al parar, un aviso si se
  usó (el juego siguió, pero más lento) y la columna `swap_disco_mb` en el CSV de las dos vistas. El aviso de «la swap
  se llenó» propone también este bloque.

### Cambiado

- **Vigilar en directo (opción 4):** una sola temperatura, la del chip, leída del mismo sensor que el monitor web
  (antes CPU/GPU, que salían iguales). Su CSV tiene ahora **las mismas columnas que el del monitor web**
  (`hora,cpu_pct,cpu_hilo_max_pct,gpu_pct,vram_usada_mb,gtt_mb,ram_usada_mb,ram_disponible_mb,swap_usada_mb,`
  `zram_en_ram_mb,swap_disco_mb,temp_c,errores_gpu,top_vram,top_ram`), así que las sesiones de las dos vistas se comparan
  directamente. Ya no usa `sensors` cada 2 s.

## [1.9.2] - 2026-11-07

### Cambiado

- **Borrar la carpeta de un juego** (al desinstalarlo, o al descartar una instalación que no convence): para
  confirmar se escribe `BORRAR` (en mayúsculas o minúsculas) en vez del nombre de la carpeta, que podía ser largo. Antes
  sigue mostrando la carpeta completa y lo que ocupa.

## [1.9.1] - 2026-11-07

### Añadido

- **Generación de fotogramas por juego** (Lossless Scaling de PortProton), en «Mis juegos» (opción 11) y con
  `--framegen Juego.exe`: activarla (×2, calidad 0.5, modelo de calidad, probado en un juego de PC pesado), cambiar el
  multiplicador, la calidad o el modelo, o quitarla. Explica el retraso del mando que añade. Nunca activada por defecto.

### Cambiado

- **Instalar un juego (opción 10):** con Intro se elige **1) Normal**, no «aislado con red». Un juego ya instalado
  sigue proponiendo el nivel que tiene.
- **Monitor web:** una sola temperatura (CPU y GPU son el mismo chip y salían iguales; en el CSV, `temp_c` en vez de
  `temp_cpu_c` y `temp_gpu_c`), y cada recuadro explica qué es al pulsarlo o pasar el ratón por encima, además de
  «¿Qué es cada cosa?» al final de la página.
- **bootc [EN PRUEBAS]:** el arreglo de «Failed to start ostree-finalize-staged.service» se ofrece también en
  consolas instaladas con las imágenes v2.5.1, v2.6.1 y v2.6.2 que lo tengan (servicio de greenboot enmascarado), no
  solo en la v2.5, como dicen las notas de la v2.6.3.

## [1.9.0] - 2026-11-05

Lo marcado **EN PRUEBAS** aún no se ha probado en una consola de verdad: el modo bootc (no había ninguna instalación
bootc a mano) y montar otro disco al recuperar. En una instalación Legacy y sin otro disco no cambia nada. Si lo
pruebas, cuenta cómo te ha ido.

### Añadido
- Bloque de ajustes **`firewall`** (recomendado): el cortafuegos de la imagen arranca **fallido** porque la zona
  `FedoraWorkstation` usa `samba-client`, cuyo módulo (`nf_conntrack_netbios_ns`) no trae el kernel de la PS5: va con
  una zona mínima y no admite cambios. El bloque encuentra esos servicios por el módulo que les falta, los quita de
  la zona y reinicia firewalld. El diagnóstico lo avisa, y `monitorweb` lo pide antes de abrir su puerto.
- **Monitor en el móvil** (bloque de ajustes `monitorweb`, no recomendado por defecto): el monitor en directo de la
  opción 4 siempre disponible en `http://<consola>:8765`, sin SSH. «Empezar» mide cada 2 s, con gráficas, picos y
  veredicto; sin nadie mirando 30 s, para solo, y al parar pregunta si guardar las medidas en la PS5 (CSV, en
  `~/.local/share/ps5-bazzite-toolbox/monitor/`). Servicio de tu usuario (sin root), ~25 MB de RAM esperando; el cortafuegos abre el puerto solo para tu red. Sin clave. La opción 4 dice la dirección si está activo.
- **Instalaciones bootc** (**EN PRUEBAS**; la forma de la imagen desde la v2.5). La caja las reconoce y saca su versión de la imagen.
  La opción 17 (`--update`, `--rollback`) pasa a ser actualizar (`bootc upgrade`), volver a la anterior
  (`bootc rollback`) o cambiar de canal o versión (`bootc switch`), explicando y preguntando, y en la v2.5 ofrece
  antes el arreglo del autor sin el que no se puede actualizar. El bloque `updates` no aplica en bootc: bloquearía
  las actualizaciones buenas.
- **Recuperar desde otro disco, sin montarlo a mano** (opción 20 → 2; **EN PRUEBAS**): lista las copias y los discos Linux
  enchufados, monta el elegido solo lectura y lo desmonta al terminar. Si es un disco USB que su sistema usaba sin
  UAS (el Lexar ES3), pone ese ajuste ahora para que la copia no dé errores.

## [1.8.0] - 2026-11-05

### Añadido
- **Copia de seguridad de tu carpeta personal** (opción 20, `--backup`, `--restore [carpeta]`). Guarda en otro disco,
  el NAS o una carpeta lo que elijas: mide tu carpeta, lista lo grande y los sitios que conviene decidir aparte
  (juegos de Steam, prefijos de Proton y PortProton, juegos dentro de cada prefijo, juegos de PS3, `~/Games`…),
  deja fuera por defecto lo que se rehace solo y permite entrar en cualquier carpeta para elegir dentro. Avisa de
  los juegos de PortProton que quedarían sin sus ficheros. Los enlaces al NAS se guardan como enlace. En un disco
  Linux es una carpeta que se actualiza con `rsync`; en el NAS o exFAT, un `.tar.zst` por carpeta. Guarda también
  el servicio de Decky y la lista de Flatpaks del sistema. Al recuperar, desde una copia o desde la carpeta
  personal de otra instalación (otro disco enchufado, también bootc), reinstala Decky y los Flatpaks que falten y
  ofrece aplicar tus ajustes guardados.

## [1.7.0] - 2026-11-05

### Añadido
- Bloque de ajustes **`edge`**: Microsoft Edge (Flatpak) deja de pedir la contraseña de la Cartera de KDE en cada
  arranque, igual que el bloque `brave` (`--password-store=basic` en `edge-flags.conf`). No se recomienda por defecto:
  las sesiones y contraseñas ya guardadas en Edge dejan de leerse.

## [1.6.0] - 2026-11-04

### Añadido
- **Versiones de la imagen descargadas.** La opción 17 lista, junto a las de GitHub, las que tengas en tus carpetas
  (`l` añade una, p. ej. en el NAS; se guarda en `IMG_LOCAL`), marcadas `[descargada]` o `[descargada, ya no está en
  GitHub]`, y las instala desde ahí comprobando su SHA-256; sin red, solo las tuyas. Al instalar una de GitHub ofrece
  guardar su paquete en tu carpeta: el autor retira versiones (el 4 de noviembre solo quedaban la v2.5 y la v1.8.9).

### Arreglado
- El monitor en directo (opción 4) contaba como «errores de memoria de la GPU» las reservas que Linux niega a un
  programa que pide de golpe más memoria de la que hay (`__vm_enough_memory: … not enough memory for the
  allocation`), como RPCS3 al reservar 32 GB al arrancar un juego. No son de la GPU ni un fallo: ahora salen aparte,
  con el programa de verdad (un AppImage aparece como `AppRun.wrapped`), y no cuentan como errores.

## [1.5.0] - 2026-11-04

### Añadido
- **Volver atrás en la imagen (EN PRUEBAS).** Ya probado: la copia (17 → 3) guarda todo lo que debe en una PS5 con la
  imagen v1.8.4. Falta probar la vuelta (17 → 2) y una actualización real con su copia; úsalo sabiendo que puede
  fallar, y si lo pruebas, cuenta cómo te ha ido. Antes de cada actualización, la opción 17 guarda una copia completa de lo que cambia:
  kernel, initrd, `cmdline.txt`, módulos, scripts, servicios y reglas de la imagen, `/etc/ps5-bazzite-deck` y qué
  servicios estaban activos. La opción 17 → «Volver» (`--rollback`) la restaura sin red, aunque el kernel sea otro, y
  borra lo que añadió la versión nueva; antes guarda cómo está, así que también se deshace. Se guardan las 3 últimas.
- Si cabe, deja además el kernel anterior en la partición de arranque (`anterior-toolbox/`, con un `LEEME.txt`) para
  volver desde otro ordenador si la versión nueva no arranca.
- Opción 17 → «Guardar ahora una copia» de la imagen tal como está.

### Cambiado
- **README reescrito:** cada opción del menú con su equivalente sin menú y, si lo hay, el comando del sistema; cada
  bloque de ajustes en detalle (qué cambia, por qué, qué pregunta, los comandos para hacerlo a mano y cómo
  deshacerlo); y una sección nueva con todos los ficheros que usa o crea, dónde, qué opción los genera y cómo
  quitarlos.
- La opción 17 pregunta primero: instalar una versión de GitHub, volver a una copia o guardar una.
- Antes de instalar, avisa si el `update.sh` del autor no admite el cambio de kernel (hasta la v2.4) y dice cómo
  hacerlo.

## [1.4.0] - 2026-11-02

### Añadido
- Bloque **`gpu40`**: activar las 40 unidades de cálculo de la GPU (o volver a las 36 de fábrica) con
  `amdgpu.ps5_cu_unlock=3`, la opción que trae la imagen. Explica la «lotería del silicio» (en algunas consolas dan
  fallos gráficos o cuelgues), guarda copia de `cmdline.txt` y se cambia en cualquier momento con la opción 16 →
  `gpu40`. Solo PS5 original y Slim; la respuesta recomendada es «no».
- El diagnóstico avisa si hay fallos de la GPU con las 40 unidades activas.

## [1.3.0] - 2026-11-01

### Añadido
- **Juegos aislados.** Al instalar un juego (opción 10) pregunta cómo se ejecuta: normal, aislado con red (Intro) o
  aislado sin red. Aislado = el propio Flatpak de PortProton le quita la carpeta personal, el NAS, los otros discos
  (y la red en el nivel 3); tu PortProton queda en solo lectura y el juego corre en una copia aparte con su propio
  prefijo. Se prueba igual que siempre (abre, pruebas, «¿ha ido bien?») y Steam y el escritorio lo lanzan con `--run`,
  que no pregunta nada: en Steam es un juego más. Antes de probarlo da el enlace de VirusTotal con su huella.
- Al aislarlo enseña la carpeta del juego que podrá ver y deja cambiarla (para un `.exe` en una subcarpeta con los
  datos más arriba); se guarda y Steam la usa.
- Tras la prueba, «¿Ha arrancado bien?» admite `r` para volver a abrirlo (PortProton se cierra después de preparar
  un prefijo nuevo).
- **Mis juegos** (opción 11, `--games`): una sola lista, por nombre, de tus juegos de PortProton con su nivel (también
  los de antes), para cambiar su aislamiento o desinstalarlos.
- **Cambiar aislamiento** (`--change-level`): mueve su prefijo, lo prueba y reescribe sus accesos y su script de
  Steam; la entrada de Steam no cambia (tiempo jugado, carátulas, colección).
- En Dolphin, botón derecho sobre un `.exe`: «Instalar en PortProton y Steam», «Cambiar aislamiento» y «Desinstalar»
  (vuelve a aplicar el bloque `atajos` para tenerlos).

### Cambiado
- La opción 11 «Quitar un juego» pasa a ser «Mis juegos» (desinstalar está dentro).
- Al actualizarla (opción 18) guarda solo la copia de la versión anterior (`….vX.Y.Z`), no todas.

## [1.1.0] - 2026-10-31

### Cambiado
- El informe del diagnóstico, las medidas del monitor (CSV) y la salida de las actualizaciones de la imagen ya no
  se guardan solos en la carpeta personal: al terminar pregunta si guardarlos y dónde (Intro = la carpeta actual,
  otra carpeta, o no). Sin terminal, los guarda en la carpeta actual.

## [1.0.2] - 2026-10-31

### Cambiado
- La contraseña de `sudo` se pide solo al elegir algo que la necesita (no al abrir el menú), una vez por sesión:
  después se mantiene hasta cerrar la caja de herramientas. Añadir/quitar juegos, la colección, ver lo que ocupa
  cada carpeta y actualizarla no la piden.

## [1.0.1] - 2026-10-31

### Corregido
- Al instalarla (`--install`, opción 19) y cambiar los atajos, decía que se podía borrar
  `~/.local/bin/ps5-bazzite-toolbox`, que es la copia instalada. **No la borres**; si lo hiciste, vuelve a instalarla.

### Cambiado
- Al instalarla pregunta si borra el fichero descargado (salvo que esté dentro de un repositorio git).
- Solo ofrece cambiar los atajos si de verdad apuntan a otra copia.

## [1.0.0] - 2026-10-31

Primera versión publicada.

### Diagnóstico
- Revisión completa de un arranque (este o el anterior) con informe sin contraseñas: disco USB, GPU, cuelgues,
  Wi-Fi, OOM, cierres, temperatura, NAS y sesión gráfica.
- Vigilancia del kernel en directo y monitor de CPU, GPU, VRAM, GTT, RAM, swap y temperaturas.

### Pantalla y sesión
- Recuperar la imagen cuando la pantalla se queda en negro, reiniciar la sesión y elegir escritorio o modo juego.

### Ajustes (bloques)
- `locale cmdline wifi updates vram zram fans warmreboot hdmi bt disk brave nas bios media esde portproton atajos`,
  cada uno explicando qué cambia, por qué y cómo deshacerlo, y preguntando antes.

### PortProton y Steam
- Añadir y quitar juegos de Windows (PortProton, accesos directos, Steam y colección «PortProton»), idioma del
  emulador de Steam y paquetes de idioma.

### Sistema
- Actualizar la imagen VivaLaVent/ps5-bazzite-deck desde GitHub con comprobación de SHA-256.
- Versión propia (`--version`), aviso de versión nueva en el menú y autoactualización (opción 18, `--self-update`).
- Instalación como comando `ps5-bazzite-toolbox` y en el menú de aplicaciones (opción 19, `--install`/`--uninstall`).
- Quien usaba la versión sin publicar (`ps5-toolbox.sh`): las respuestas de `~/.config/ps5-bazzite-postinstall.conf`
  pasan solas a `~/.config/ps5-bazzite-toolbox.conf`; los atajos se rehacen con el bloque `atajos`.

[Sin publicar]: https://github.com/fitamix/ps5-bazzite-toolbox/compare/v1.20.1...HEAD
[1.20.1]: https://github.com/fitamix/ps5-bazzite-toolbox/compare/v1.20.0...v1.20.1
[1.20.0]: https://github.com/fitamix/ps5-bazzite-toolbox/compare/v1.19.0...v1.20.0
[1.19.0]: https://github.com/fitamix/ps5-bazzite-toolbox/compare/v1.18.1...v1.19.0
[1.18.1]: https://github.com/fitamix/ps5-bazzite-toolbox/compare/v1.18.0...v1.18.1
[1.18.0]: https://github.com/fitamix/ps5-bazzite-toolbox/compare/v1.17.0...v1.18.0
[1.17.0]: https://github.com/fitamix/ps5-bazzite-toolbox/compare/v1.16.1...v1.17.0
[1.16.1]: https://github.com/fitamix/ps5-bazzite-toolbox/compare/v1.16.0...v1.16.1
[1.16.0]: https://github.com/fitamix/ps5-bazzite-toolbox/compare/v1.15.0...v1.16.0
[1.15.0]: https://github.com/fitamix/ps5-bazzite-toolbox/compare/v1.14.0...v1.15.0
[1.14.0]: https://github.com/fitamix/ps5-bazzite-toolbox/compare/v1.13.0...v1.14.0
[1.13.0]: https://github.com/fitamix/ps5-bazzite-toolbox/compare/v1.12.1...v1.13.0
[1.12.1]: https://github.com/fitamix/ps5-bazzite-toolbox/compare/v1.12.0...v1.12.1
[1.12.0]: https://github.com/fitamix/ps5-bazzite-toolbox/compare/v1.11.2...v1.12.0
[1.11.2]: https://github.com/fitamix/ps5-bazzite-toolbox/compare/v1.11.1...v1.11.2
[1.11.1]: https://github.com/fitamix/ps5-bazzite-toolbox/compare/v1.11.0...v1.11.1
[1.11.0]: https://github.com/fitamix/ps5-bazzite-toolbox/compare/v1.10.4...v1.11.0
[1.10.4]: https://github.com/fitamix/ps5-bazzite-toolbox/compare/v1.10.3...v1.10.4
[1.10.3]: https://github.com/fitamix/ps5-bazzite-toolbox/compare/v1.10.2...v1.10.3
[1.10.2]: https://github.com/fitamix/ps5-bazzite-toolbox/compare/v1.10.1...v1.10.2
[1.10.1]: https://github.com/fitamix/ps5-bazzite-toolbox/compare/v1.10.0...v1.10.1
[1.10.0]: https://github.com/fitamix/ps5-bazzite-toolbox/compare/v1.9.6...v1.10.0
[1.9.6]: https://github.com/fitamix/ps5-bazzite-toolbox/compare/v1.9.5...v1.9.6
[1.9.5]: https://github.com/fitamix/ps5-bazzite-toolbox/compare/v1.9.4...v1.9.5
[1.9.4]: https://github.com/fitamix/ps5-bazzite-toolbox/compare/v1.9.3...v1.9.4
[1.9.3]: https://github.com/fitamix/ps5-bazzite-toolbox/compare/v1.9.2...v1.9.3
[1.9.2]: https://github.com/fitamix/ps5-bazzite-toolbox/compare/v1.9.1...v1.9.2
[1.9.1]: https://github.com/fitamix/ps5-bazzite-toolbox/compare/v1.9.0...v1.9.1
[1.9.0]: https://github.com/fitamix/ps5-bazzite-toolbox/compare/v1.8.0...v1.9.0
[1.8.0]: https://github.com/fitamix/ps5-bazzite-toolbox/compare/v1.7.0...v1.8.0
[1.7.0]: https://github.com/fitamix/ps5-bazzite-toolbox/compare/v1.6.0...v1.7.0
[1.6.0]: https://github.com/fitamix/ps5-bazzite-toolbox/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/fitamix/ps5-bazzite-toolbox/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/fitamix/ps5-bazzite-toolbox/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/fitamix/ps5-bazzite-toolbox/compare/v1.1.0...v1.3.0
[1.1.0]: https://github.com/fitamix/ps5-bazzite-toolbox/compare/v1.0.2...v1.1.0
[1.0.2]: https://github.com/fitamix/ps5-bazzite-toolbox/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/fitamix/ps5-bazzite-toolbox/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/fitamix/ps5-bazzite-toolbox/releases/tag/v1.0.0
