# Custom icon packs (.zth) for Tecno / HiOS — how icon files are named
# Paquetes de iconos (.zth) para Tecno / HiOS — cómo se nombran los iconos

> **Tested only on a Tecno Camon 30 4G, with the system launcher.** Other models or HiOS versions may behave differently.
> **Probado solo en un Tecno Camon 30 4G, con el launcher del sistema.** Otros modelos o versiones pueden comportarse distinto.

---

## English

Tecno's theme store ("Themes" app) reads icon themes in **`.zth`** format (a plain ZIP). `.eth` files did not work for me. This repo documents what I found by trial and error while making an all-black monochrome icon pack, because I could not find it written down anywhere.

### Structure of a `.zth`

A ZIP with an `icons/` folder and a `preview/` folder:

- `icons/*.png` — 162×162 PNG with transparency (a rounded black tile baked into each icon).
- `icons/icon_bg.png` and `icons/icon_mask.png` — background and mask files present in the themes I looked at (I did not verify exactly what the launcher does with them).
- `preview/preview_launcher_0.jpg` — preview image.

### How to apply it

1. Connect the phone to a PC and copy the `.zth` to `Android/data/com.transsion.theme/files/DIY`.
2. On the phone: home screen settings → configure icons → pick the file by name.
3. Applying a new theme **replaces** the previous one; icons are not merged.

### How an icon file is named

The file name decides which app gets the icon. Three cases:

1. **Third-party apps** — the *launch activity class* with dots replaced by underscores.
   `com.discord/.main.MainDefault` → `com_discord_main_MainDefault.png`.
   - If the activity is relative (starts with a dot), the package is prepended first.
   - If the activity is a full class name from another package, only the class is used: Brave's activity is `com.google.android.apps.chrome.Main` → `com_google_android_apps_chrome_Main.png`.
   - Find the activity with an app like *Package Names*.
2. **System apps** — short names such as `Phone`, `Settings`, `Calculator`, `Calendar`, `Camera`, `Clock`, `Notes`, `Recorder`, `PlayStore`, `Contacts`, `Messages`, `Gallery`, `Weather`, `FileManager`, `FMRadio`, `VideoPlayer`, `SIMToolkit`, `Browser`, `Music`.
   - Long class names for system apps (e.g. Contacts, Weather) stopped working at some point; the short names fixed it.
   - A theme I found on the phone also lists `Email`, `Downloads`, `Allapps`, `PowerManagement`, `Security`, `BackupandRestore`, `SystemUpdate`, `Feedback`, `MicroIntelligence`, `Fingerprint`, `PhoneManager`, `Theme`. **`PhoneManager` and `Theme` did not work for Phone Master and Themes on my phone** (see below).
3. **Preinstalled apps with their own names** — these ignored the class-based name:

| App | File name that worked |
|---|---|
| Chrome | `Chrome` |
| Facebook | `Facebook` |
| Gmail | `Gmail` |
| Instagram | `Instagram` |
| WhatsApp | `WhatsApp` |
| CamScanner | `camscanner` |
| Google Photos | `GooglePhotos` |
| Google (search) | `GoogleSearch` |
| Google Maps | `GoogleMaps` |
| Google Meet | `Duo` |
| YouTube | `Youtube` |
| Google Drive | `GoogleDrive` / `Drive` |
| Google Docs | `GoogleDocs` / `Docs` |
| Google Slides | `GoogleSlides` / `Slides` |
| Phone Master | `PhoneMaster` |
| Themes app | `com_transsion_theme_XThemeMain` |

Names are case-sensitive in my tests (e.g. `Youtube`, not `YouTube`).

### Limitation: apps that share an activity get the same icon

The launcher matches by class name only. Apps built from the same template share a class and therefore show the **same** icon, for example games using `com.unity3d.player.UnityPlayerActivity` or `com.google.firebase.MessagingUnityPlayerActivity`. I tried package-based names (`com_package`, `package_class`, label-based) and none worked, so I found no way to separate them. If you find one, please open an issue.

### Untested

- Class names containing `$` (e.g. YouTube's `Shell$HomeActivity`) — I included both a `$` and an `_` variant, but did not check which one is used.
- Other devices, other HiOS/XOS versions.

### Files

- `packages/negro-tonos-v7-public.zth` — the monochrome (black background, white/grey tones) pack.
- `icons.zip` — the individual 162×162 PNGs (one folder, `icons/`, inside the ZIP).

### Legal

The icons are grayscale derivatives of each app's own launcher icon. All logos and trademarks belong to their owners. Provided as-is, for personal use.

---

## Español

La tienda de temas de Tecno (app "Temas") lee temas de iconos en formato **`.zth`** (un ZIP normal). El formato `.eth` no me funcionó. Este repositorio documenta lo que descubrí por prueba y error al hacer un paquete de iconos en blanco y negro, porque no lo encontré escrito en ningún lado.

### Estructura de un `.zth`

Un ZIP con las carpetas `icons/` y `preview/`:

- `icons/*.png`: PNG de 162×162 con transparencia (cada icono lleva un cuadro negro con esquinas redondeadas).
- `icons/icon_bg.png` e `icons/icon_mask.png`: archivos de fondo y máscara presentes en los temas que revisé (no comprobé qué hace exactamente el launcher con ellos).
- `preview/preview_launcher_0.jpg`: imagen de vista previa.

### Cómo aplicarlo

1. Conecta el teléfono a la PC y copia el `.zth` a `Android/data/com.transsion.theme/files/DIY`.
2. En el teléfono: ajustes de la pantalla de inicio → configurar iconos → elige el archivo por su nombre.
3. Un tema nuevo **reemplaza** al anterior; los iconos no se combinan.

### Cómo se nombra cada icono

El nombre del archivo decide qué app recibe el icono. Hay tres casos:

1. **Apps de terceros:** la *clase de la actividad de lanzamiento* con los puntos cambiados por guiones bajos.
   `com.discord/.main.MainDefault` → `com_discord_main_MainDefault.png`.
   - Si la actividad es relativa (empieza con punto), primero se le antepone el paquete.
   - Si es una clase completa de otro paquete, se usa solo la clase: la actividad de Brave es `com.google.android.apps.chrome.Main` → `com_google_android_apps_chrome_Main.png`.
   - La actividad se ve con una app como *Package Names*.
2. **Apps del sistema:** nombres cortos como `Phone`, `Settings`, `Calculator`, `Calendar`, `Camera`, `Clock`, `Notes`, `Recorder`, `PlayStore`, `Contacts`, `Messages`, `Gallery`, `Weather`, `FileManager`, `FMRadio`, `VideoPlayer`, `SIMToolkit`, `Browser`, `Music`.
   - Los nombres largos de clase de apps del sistema (Contactos, Clima) dejaron de funcionar en algún momento; los nombres cortos lo arreglaron.
   - Un tema que encontré en el teléfono también lista `Email`, `Downloads`, `Allapps`, `PowerManagement`, `Security`, `BackupandRestore`, `SystemUpdate`, `Feedback`, `MicroIntelligence`, `Fingerprint`, `PhoneManager` y `Theme`. **`PhoneManager` y `Theme` no funcionaron para Phone Master y Temas en mi teléfono** (ver abajo).
3. **Apps preinstaladas con nombre propio:** ignoraron el nombre basado en la clase. Ver la tabla en la sección en inglés; los nombres son los mismos.

En mis pruebas importan las mayúsculas (`Youtube`, no `YouTube`).

### Limitación: apps con la misma actividad comparten icono

El launcher compara solo por el nombre de la clase. Las apps hechas con la misma plantilla comparten clase y muestran el **mismo** icono, por ejemplo los juegos con `com.unity3d.player.UnityPlayerActivity` o `com.google.firebase.MessagingUnityPlayerActivity`. Probé nombres con el paquete y ninguno funcionó, así que no encontré forma de separarlas. Si alguien la encuentra, que abra un issue.

### Sin probar

- Clases con `$` (por ejemplo `Shell$HomeActivity` de YouTube): incluí una variante con `$` y otra con `_`, pero no comprobé cuál se usa.
- Otros modelos y otras versiones de HiOS/XOS.

### Archivos

- `packages/negro-tonos-v7-public.zth`: el paquete monocromo (fondo negro, tonos de blanco y gris).
- `icons.zip`: los PNG sueltos de 162×162 (dentro del ZIP hay una carpeta `icons/`).

### Aviso legal

Los iconos son versiones en escala de grises del icono de cada app. Los logos y marcas pertenecen a sus dueños. Se ofrece tal cual, para uso personal.
