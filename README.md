# 🎸 Revival of the Beast

![Revival of the Beast](rotb.png)

<p align="center">
  <b>Community preservation project for <i>Iron Maiden: Legacy of the Beast</i>.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Alpha-orange?style=flat-square" alt="Status: Alpha">
  <img src="https://img.shields.io/badge/Project-Community%20Preservation-blue?style=flat-square" alt="Community Preservation">
  <img src="https://img.shields.io/badge/Platform-Android-green?style=flat-square" alt="Android">
</p>

---

## 🇪🇸 Español

### ⚡ Descripción

**Revival of the Beast** es un proyecto comunitario de preservación dedicado a mantener vivo *Iron Maiden: Legacy of the Beast* tras el cierre de sus servidores oficiales.

El objetivo es restaurar la posibilidad de jugar utilizando un cliente Android compatible mientras se documentan y preservan los sistemas del juego para futuros aficionados e investigadores.

Actualmente el proyecto se encuentra en fase **Alpha** y muchas funciones continúan en desarrollo, validación y pruebas.

### 🌍 Versión online · Beta cerrada y futuro del proyecto

**La modalidad online de Revival of the Beast ya está funcionando**, pero actualmente se ofrece en **pruebas cerradas a un pequeño grupo de testers**. Esta fase nos ha permitido detectar y corregir numerosos errores. El servidor de pruebas actual, sin embargo, no dispone de los recursos necesarios para admitir a muchos más jugadores.

Nuestro objetivo es abrir el proyecto a **jugadores de todo el mundo**. Además de ampliar el acceso, queremos desarrollar:

- **Eventos rotativos** que mantengan el juego activo y cambiante.
- **Calendarios de recompensas por fecha**, con incentivos y actividades especiales.
- **Mecánicas más competitivas y comunitarias**, mediante integraciones con Discord.
- Una infraestructura estable que permita pasar de la beta cerrada a una **beta abierta** y, posteriormente, a una versión pública.

Estas son **metas de desarrollo**, no funciones garantizadas ni disponibles ya en la beta cerrada.

### 🔥 Ayúdanos a llevar Revival of the Beast a la beta abierta

Estamos intentando reunir **60 USD para financiar un servidor VPS durante un año**. Esto nos ayudaría a ampliar las pruebas, admitir a más jugadores y avanzar hacia una beta abierta. Las aportaciones son **voluntarias** y se destinan a apoyar la infraestructura del proyecto.

❤️ **[Apoya el proyecto en Ko-fi](https://ko-fi.com/revivalofthebeast)**

🤘 **[¡Únete a nuestra comunidad creciente en Discord!](https://discord.gg/48CHupVNFG)** Allí compartimos novedades, conversamos sobre el proyecto y recibimos reportes y sugerencias. ¡No te quedes fuera!

### 📚 Explora nuestra Wiki

¡El universo de *Iron Maiden: Legacy of the Beast* tiene muchísimo por descubrir!

Te invitamos a visitar nuestra **[Wiki de Revival of the Beast](https://dhaniarellano.github.io/Revival-of-the-Beast-Wiki/)**, un proyecto creado con mucho cariño, esfuerzo y dedicación por colaboradores de nuestra comunidad. ❤️

La Wiki reúne y organiza información sobre los objetos y elementos del juego, ayudando a preservar su contenido y facilitando su consulta tanto a jugadores veteranos como a nuevos aficionados.

**¡Un enorme agradecimiento a todos los colaboradores que han hecho posible este trabajo!**

📖 **[Visitar la Wiki de Revival of the Beast](https://dhaniarellano.github.io/Revival-of-the-Beast-Wiki/)**

🤘 UP THE IRONS!

**UP THE IRONS!**

### 📲 ROTB Offline · Guía rápida

**Requisitos:** un dispositivo Android compatible, la APK de ROTB Offline y el paquete de recursos descargado **antes de empezar**.

**Descarga obligatoria de recursos:** [Assets.zip en MEGA](https://mega.nz/file/551TWbJZ#0yqeNkC2WAg6sgF7IRxfshpJuYe1oCxnfzHUbidLdpM). Si el paquete que utiliza tu versión se llama `Rotb_Offline_Assets_CDN.zip`, usa ese archivo en el selector del lanzador. Comprueba el nombre del ZIP suministrado con tu versión; no es necesario descomprimirlo.

1. **Instala la APK** de ROTB Offline en tu dispositivo Android.
2. **Copia el ZIP de recursos** al teléfono, por ejemplo, a `Download/`. Desde el lanzador, pulsa **Choose Resource ZIP**, selecciona el archivo ZIP **sin descomprimir** y después pulsa **Play**.
3. **Configura tu nombre.** Al entrar por primera vez al **primer reino**, el juego solicitará el nombre de tu cuenta local.
4. **Recupera una partida (opcional).** Pulsa **Import Save or Original Cache** para seleccionar un archivo `.rotb` o un ZIP con la caché original. Conserva los nombres de las carpetas `blCache_…`, `blQuest_…` y, si existe, `blTeamDecks_…`. Revisa el resumen antes de confirmar. Para trasladar tu partida offline a otro dispositivo, utiliza **Export Save**.
5. **Edita el inventario (opcional).** Abre **Noticias → Mi partida**, introduce el ID de un objeto o búscalo por nombre, indica la cantidad y selecciona **Agregar al inventario** o **Generar código de canje**. Utiliza los códigos generados en el menú de canje del juego.

### 💾 Recuperar la caché original con ADB (sin root, si es accesible)

**Importante:** estos pasos solo sirven si la caché sigue existiendo y Android permite acceder a su ubicación. Activa la **depuración USB** para utilizar ADB, pero recuerda que **activar la depuración no elimina las restricciones de acceso a los datos privados**. No desinstales Legacy of the Beast ni borres sus datos antes de intentar recuperar una copia.

**1. Prepara ADB y el teléfono.** Instala las [Android SDK Platform Tools](https://developer.android.com/tools/releases/platform-tools) en el ordenador. En el dispositivo, abre **Ajustes → Acerca del teléfono**, pulsa varias veces **Número de compilación** para activar **Opciones de desarrollador**, entra en ellas y activa **Depuración USB**. Conecta el teléfono por USB y autoriza la huella RSA del ordenador cuando aparezca el aviso.

**2. Comprueba que ADB reconoce el dispositivo.** Ejecuta en una terminal:

```bash
adb devices
```

Debe aparecer el número de serie con el estado `device`. Si aparece `unauthorized`, desbloquea el teléfono y acepta la autorización de depuración USB.

**3. Localiza los archivos de caché accesibles.** Comprueba qué carpetas de aplicaciones están visibles:

```bash
adb shell ls /sdcard/Android/data/
```

Si conoces la ruta en la que se guardaron las carpetas `blCache_…`, `blQuest_…` o `blTeamDecks_…`, examínala con `adb shell ls`. La ruta exacta **depende de dónde haya guardado los archivos la instalación original**. Algunas versiones de Android pueden denegar el listado o el acceso.

**4. Copia las carpetas accesibles al ordenador.** Sustituye `RUTA_REAL` por la ruta que hayas comprobado en el paso anterior. Ejecuta el comando por cada carpeta que encuentres:

```bash
mkdir -p lotb-cache-backup
adb pull "/sdcard/RUTA_REAL/blCache_NOMBRE" "./lotb-cache-backup/"
adb pull "/sdcard/RUTA_REAL/blQuest_NOMBRE" "./lotb-cache-backup/"
adb pull "/sdcard/RUTA_REAL/blTeamDecks_NOMBRE" "./lotb-cache-backup/"
```

**Atención:** `RUTA_REAL` y los nombres terminados en `_NOMBRE` son ejemplos, **no rutas literales**. Ejecuta únicamente los comandos correspondientes a carpetas que realmente existan; `blTeamDecks_…` es opcional. `adb pull` copia los datos al ordenador, no los elimina del teléfono.

**5. Prepara la importación.** Comprime las carpetas recuperadas en un archivo `.zip`, sin cambiar sus nombres, y transfiérelo al Android donde ejecutarás ROTB Offline. En el lanzador selecciona **Import Save or Original Cache**, escoge ese ZIP y comprueba el resumen antes de importar.

**Si no puedes acceder a la caché:**

- En Android 11 y versiones posteriores, las restricciones de almacenamiento pueden impedir acceder a archivos de otras aplicaciones, incluso con depuración USB activada.
- Si los datos solo están en el almacenamiento **privado interno** de la aplicación, no existe un método general para extraerlos con ADB sin root. La APK original `7.16.399736` tiene las copias de seguridad de Android deshabilitadas, según la información de esta guía.
- Si ya tienes un respaldo anterior que contiene esas carpetas, utilízalo. **Conserva la instalación y no borres datos** mientras compruebas tus opciones.
- **Alternativa para investigar: Shizuku.** Si ADB no permite acceder a las carpetas, puedes explorar [Shizuku](https://shizuku.rikka.app/) junto con un gestor de archivos compatible. **El procedimiento varía según la versión de Android, el dispositivo y la aplicación utilizada**, por lo que recomendamos investigar una guía actualizada y específica para tu equipo antes de intentarlo. Shizuku **no garantiza** acceso a la caché privada ni elimina todas las restricciones de Android.

Documentación de referencia: [ADB](https://developer.android.com/tools/adb) · [Restricciones de almacenamiento de Android 11](https://developer.android.com/about/versions/11/privacy/storage).

### 📊 Estado del Proyecto

| Área | Estado |
|------|--------|
| ✅ Campaña | Progresión, tutorial, recompensas de combate y objetivos funcionales. |
| ✅ Cuentas e Inventario | Gestión de cuentas, personajes, talismanes, evolución y despertar. |
| ✅ Economía | Libro de Almas, sacrificios, vórtice, recompensas y canjes. |
| ✅ Modos de Juego | Arena, Gauntlet, Clanes, Raids y Troopers disponibles para pruebas. |
| ✅ Administración | Herramientas de gestión y mantenimiento del proyecto. |

### ⚠️ Problemas Conocidos

- **Troopers:** La búsqueda de Troopers y algunas restricciones de préstamo siguen en pruebas y validación.
- **Battlefield:** Existen reportes de congelación al ingresar a determinadas misiones. Aún se investiga la causa.
- **Key Dungeons:** Algunas recompensas especiales y tablas de botín continúan siendo revisadas.
- **Eventos:** Los eventos temporales y ciertos sistemas asociados todavía se encuentran en expansión.

### 🐞 Reportar Errores

**Esta versión necesita pruebas.** Si encuentras un problema, repórtalo en Discord o [abre una incidencia en GitHub](https://github.com/DhaniArellano/Revival-Of-The-Beast/issues). Incluye:

- Versión de la APK y dispositivo o emulador.
- Modo de juego afectado.
- Pasos para reproducir el fallo.
- Registros relevantes, sin datos personales o de cuenta. Si dispones de un `logcat`, puedes adjuntarlo tras revisarlo.

---

## 🇬🇧 English

### ⚡ About

**Revival of the Beast** is a community preservation project dedicated to keeping *Iron Maiden: Legacy of the Beast* playable after the shutdown of its official servers.

The project's goal is to restore gameplay using a compatible Android client while documenting and preserving the game's systems for future fans and researchers.

The project is currently in **Alpha** and many features are still under active development and testing.

### 🌍 Online version · Closed beta and what's next

**The online mode of Revival of the Beast is already working**, but access is currently limited to **a small group of closed-beta testers**. This testing has helped us identify and fix numerous bugs. However, our current test server does not have enough resources to support a much larger player base.

Our goal is to make the project available to **players around the world**. Beyond expanding access, we want to build:

- **Rotating events** to keep gameplay fresh and engaging.
- **Date-based reward calendars**, including special incentives and activities.
- **More competitive and community-focused mechanics**, powered by Discord integrations.
- Stable hosting to support a transition from closed beta to **open beta** and eventually a public release.

These are **development goals**, not features guaranteed or already available in the closed beta.

### 🔥 Help us bring Revival of the Beast to Open Beta!

We are raising **$60 to fund a VPS server for one full year**. This would help us expand testing, welcome more players, and move towards an open beta. Contributions are **voluntary** and support the project's infrastructure.

❤️ **[Support the project on Ko-fi](https://ko-fi.com/revivalofthebeast)**

🤘 **[Join our growing Discord community!](https://discord.gg/48CHupVNFG)** Follow development news, talk with other players, and share bug reports and suggestions. We'd love to see you there!

### 📚 Explore Our Wiki

There's so much to discover in the world of *Iron Maiden: Legacy of the Beast*!

We invite you to explore our **[Revival of the Beast Wiki](https://dhaniarellano.github.io/Revival-of-the-Beast-Wiki/)**, a project lovingly created with dedication, passion, and countless hours of work by our amazing community contributors. ❤️

The Wiki brings together and organizes information about the game's items and content, helping preserve its legacy while making it easier for both longtime players and newcomers to explore.

**A huge thank you to all the contributors who have made this incredible work possible!**

📖 **[Explore the Revival of the Beast Wiki](https://dhaniarellano.github.io/Revival-of-the-Beast-Wiki/)**

🤘 UP THE IRONS!

**UP THE IRONS!**

### 📲 ROTB Offline · Quick Start

**Requirements:** a compatible Android device, the ROTB Offline APK, and the resource archive downloaded **before you begin**.

**Required assets download:** [Assets.zip on MEGA](https://mega.nz/file/551TWbJZ#0yqeNkC2WAg6sgF7IRxfshpJuYe1oCxnfzHUbidLdpM). If the resource archive for your version is named `Rotb_Offline_Assets_CDN.zip`, select that file in the launcher. Check the ZIP filename supplied for your build; do not extract the archive.

1. **Install the APK** for ROTB Offline on your Android device.
2. **Copy the resource ZIP** to the phone, for example into `Download/`. In the launcher, tap **Choose Resource ZIP**, select the **unextracted** ZIP, and then tap **Play**.
3. **Set your name.** On your first visit to the **first kingdom**, the game prompts you to enter a name for your local account.
4. **Restore a save (optional).** Tap **Import Save or Original Cache** and choose a `.rotb` save or ZIP containing your original cache. Keep the directory names `blCache_…`, `blQuest_…`, and `blTeamDecks_…` (if available) unchanged. Review the import summary before confirming. To move an offline save to another device, use **Export Save**.
5. **Edit your inventory (optional).** Open **News → My Save**, enter an item ID or search by name, set the quantity, and select **Add to Inventory** or **Generate Redemption Code**. Redeem generated codes in the game's redemption menu. (The displayed labels may vary with the app's language.)

### 💾 Recovering the original cache with ADB (without root, where accessible)

**Important:** these steps only work if the cache still exists and Android permits access to its location. **USB debugging** is required for ADB, but enabling it **does not bypass private app data restrictions**. Do not uninstall Legacy of the Beast or clear its app data before attempting a backup.

**1. Prepare ADB and your phone.** Install [Android SDK Platform Tools](https://developer.android.com/tools/releases/platform-tools) on your computer. On your Android device, open **Settings → About phone** and tap **Build number** repeatedly to enable **Developer options**. Open **Developer options** and enable **USB debugging**. Connect via USB and accept the computer's RSA debugging authorization prompt.

**2. Check the device connection.** In a terminal, run:

```bash
adb devices
```

The device serial number should appear with the status `device`. If it shows `unauthorized`, unlock the phone and approve the USB debugging prompt.

**3. Locate accessible cache folders.** Inspect visible app storage directories:

```bash
adb shell ls /sdcard/Android/data/
```

If you know where the original installation saved the `blCache_…`, `blQuest_…`, or `blTeamDecks_…` directories, inspect that location using `adb shell ls`. The **actual location depends on the original installation**. Some Android versions restrict directory listing or access.

**4. Copy accessible directories to your computer.** Replace `ACTUAL_PATH` with the location you confirmed and the suffixes with the exact folder names. Run only the commands for directories that exist:

```bash
mkdir -p lotb-cache-backup
adb pull "/sdcard/ACTUAL_PATH/blCache_NAME" "./lotb-cache-backup/"
adb pull "/sdcard/ACTUAL_PATH/blQuest_NAME" "./lotb-cache-backup/"
adb pull "/sdcard/ACTUAL_PATH/blTeamDecks_NAME" "./lotb-cache-backup/"
```

**Note:** `ACTUAL_PATH` and `_NAME` are placeholders, **not literal filesystem paths**. `blTeamDecks_…` is optional. `adb pull` copies files from the phone and does not delete the originals.

**5. Prepare the import.** Compress the recovered folders into a `.zip` file without renaming the folders, then transfer that ZIP to the Android device running ROTB Offline. In the launcher, select **Import Save or Original Cache**, choose the ZIP, and review the summary before importing.

**If cache access is blocked:**

- Android 11 and later may restrict access to other apps' storage, even when USB debugging is enabled.
- If the files exist only inside the app's **private internal storage**, there is no general root-free ADB extraction method. According to this guide's source information, the original APK version `7.16.399736` has Android backup disabled.
- If you already have a previous backup containing these folders, import that instead. **Keep the original installation and its data intact** while exploring your options.
- **Alternative to investigate: Shizuku.** If ADB cannot access the folders, consider [Shizuku](https://shizuku.rikka.app/) together with a compatible file manager. **Setup and results vary by Android version, device, and file manager**, so we recommend researching an up-to-date guide for your particular device before trying it. Shizuku **does not guarantee** access to private app caches or bypass every Android storage restriction.

References: [ADB documentation](https://developer.android.com/tools/adb) · [Android 11 storage restrictions](https://developer.android.com/about/versions/11/privacy/storage).

### 📊 Project Status

| Area | Status |
|------|--------|
| ✅ Campaign | Progression, tutorial, battle rewards and objectives available. |
| ✅ Accounts & Inventory | Accounts, characters, talismans, evolution and awakening supported. |
| ✅ Economy | Book of Souls, sacrifices, vortex, rewards and redemption systems. |
| ✅ Game Modes | Arena, Gauntlet, Clans, Raids and Troopers available for testing. |
| ✅ Administration | Project management and maintenance tools available. |

### ⚠️ Known Issues

- **Troopers:** Search functionality and loan restrictions are still being validated.
- **Battlefield:** Some players have reported freezes when entering specific quests.
- **Key Dungeons:** Certain special rewards and loot tables remain under review.
- **Events:** Timed events and related systems are still being expanded.

### 🐞 Bug Reports

**This version needs testing.** If you encounter a problem, report it on Discord or [open a GitHub issue](https://github.com/DhaniArellano/Revival-Of-The-Beast/issues). Please include:

- APK version and device or emulator.
- Affected game mode.
- Steps to reproduce the bug.
- Relevant logs with personal or account information removed. If available, attach a reviewed `logcat`.

---

## ⚠️ Legal Notice

This is an independent fan-made preservation project.

It is not affiliated with, endorsed by, or associated with Iron Maiden, Roadhouse Interactive, Nodding Frog, Navigator Games, or any rights holders connected to the original game.

All trademarks, names, logos, artwork and game assets belong to their respective owners.
