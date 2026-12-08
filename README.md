# SAMapStudio Releases

## English

Public download page of SAMapStudio, the standalone map editor for SA-MP and open.mp on Windows x64.

### Download

Get the editor from [Releases](https://github.com/Knife105/SAMapStudio-Releases/releases/latest): extract the ZIP into a folder of its own and run `SAMapStudio.exe`. The release also carries `update-manifest.txt`, with the signed version, size and SHA-256 of the ZIP.

### Sign in with Discord

From build 194 the editor needs a Discord account. The first time it opens it shows a sign-in screen: **Sign in with Discord** opens your browser, you approve it on Discord's own page, and the editor continues by itself.

- An account without a licence gets a **free 30 day trial**, one per account and one per computer. The Discord account must be at least 30 days old.
- [How to get a licence](https://samapstudio-license.samuel-luciano.workers.dev/licence).
- One account works on two computers, and the editor keeps working without a connection for up to 7 days.
- Your Discord password never reaches SAMapStudio. The licence service keeps only your Discord account ID, an anonymous identifier of your computer and dates.

### Updates

Build 194 is the last one published on this page. From it on, the editor downloads its updates from the licence service, so it must be signed in to receive them. It checks at startup and every 24 hours, verifies the digital signature of every update and installs it by itself; `About... > Updates...` checks by hand.

Builds 168 to 193 update to build 194 automatically. From build 167 or older, extract the ZIP over your current folder, keeping `SAMapStudioData`.

### Source code and your data

This repository is for distribution only. The application source is maintained separately and remains private. Source files, debug symbols, private signing keys, credentials, game files and personal projects are not included.

GitHub automatically offers "Source code" archives for release tags. Here they contain only this distribution repository, not the editor's source code.

Keep your existing `SAMapStudioData` folder when updating: it contains recovery sessions, bookmarks, collections, preview images and your licence.

## Español

Página pública de descarga de SAMapStudio, el editor de mapas independiente para SA-MP y open.mp en Windows x64.

### Descarga

Descarga el editor desde [Releases](https://github.com/Knife105/SAMapStudio-Releases/releases/latest): extrae el ZIP en una carpeta propia y ejecuta `SAMapStudio.exe`. La versión incluye también `update-manifest.txt`, con la versión, el tamaño y el SHA-256 del ZIP firmados.

### Inicio de sesión con Discord

Desde la build 194 el editor necesita una cuenta de Discord. La primera vez que se abre muestra una pantalla de inicio de sesión: **Iniciar sesión con Discord** abre tu navegador, lo apruebas en la página de Discord y el editor continúa solo.

- Una cuenta sin licencia tiene una **prueba gratuita de 30 días**, una por cuenta y una por equipo. La cuenta de Discord debe tener al menos 30 días de antigüedad.
- [Cómo conseguir una licencia](https://samapstudio-license.samuel-luciano.workers.dev/licencia#espanol).
- Una cuenta funciona en dos equipos, y el editor sigue funcionando sin conexión hasta 7 días.
- Tu contraseña de Discord nunca llega a SAMapStudio. El servicio de licencias solo guarda el ID de tu cuenta de Discord, un identificador anónimo de tu equipo y fechas.

### Actualizaciones

La build 194 es la última publicada en esta página. A partir de ella, el editor descarga sus actualizaciones del servicio de licencias, así que debe tener la sesión iniciada para recibirlas. Las busca al iniciar y cada 24 horas, verifica la firma digital de cada una y la instala solo; `Acerca de... > Actualizaciones...` permite buscarlas a mano.

Las builds 168 a 193 se actualizan solas a la build 194. Desde la build 167 o anteriores, extrae el ZIP sobre tu carpeta actual conservando `SAMapStudioData`.

### Código fuente y tus datos

Este repositorio solo distribuye el programa. Su código fuente se mantiene separado y privado. No incluye código, símbolos de depuración, claves privadas de firma, credenciales, archivos del juego ni proyectos personales.

GitHub ofrece automáticamente archivos «Source code» para cada tag. Aquí contienen únicamente los archivos de este repositorio de distribución, no el código del editor.

Conserva tu carpeta `SAMapStudioData` al actualizar: contiene la recuperación, las vistas de cámara, las colecciones, las imágenes de vista previa y tu licencia.
