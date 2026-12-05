# PulsePlay — Reproductor Moderno de Música y Video para Android

Aplicación nativa en **Kotlin + Jetpack Compose + Material 3 + Media3 (ExoPlayer) + Room**.

## Funciones incluidas
- **Reproducción de Música y Video local**: Escanea automáticamente tu celular (`MediaStore`) para listar canciones y videos.
- **Interfaz moderna oscura**: Material 3, reproductor flotante (Mini-Player), pantalla completa con carátula/video, controles de reproducción, aleatorio y repetición.
- **Playlists personalizadas**: Crea, elimina y agrega canciones o videos a tus listas.
- **Conteo de reproducciones y Favoritos**: Registra cuántas veces has reproducido cada canción/video y marca favoritos con un toque.
- **Playlists Automáticas (Smart Mix)**:
  - **Más Tocadas**: Top 25 ordenadas automáticamente por número de reproducciones.
  - **Mis Favoritas**: Todas tus canciones y videos marcados con corazón.
  - **Mix Inteligente**: Combina tus favoritas + más tocadas + recientes, con botón para guardarla como playlist fija.
  - **Recientes**: Historial de lo último que escuchaste o viste.

---

## Cómo generar tu archivo `.apk` para instalar en el celular

### Opción 1: Sin instalar nada en tu PC (usando GitHub Actions gratis)
1. Crea un repositorio nuevo en [GitHub](https://github.com/new) (puede ser privado).
2. Sube todos los archivos de esta carpeta al repositorio.
3. Ve a la pestaña **Actions** en GitHub y ejecuta el workflow **Build Debug APK** (o espera a que termine automáticamente tras subir los archivos).
4. Al terminar, entra al workflow y descarga el artefacto **`PulsePlay-debug-apk`**, descomprímelo e instala el `.apk` en tu Android.

### Opción 2: Con Android Studio (en Windows, Mac o Linux)
1. Abre [Android Studio](https://developer.android.com/studio) y selecciona **Open** sobre esta carpeta `PulsePlay`.
2. Espera a que Gradle sincronice las dependencias.
3. Conecta tu celular por USB (con Depuración USB activa) y presiona **Run**, o ve al menú **Build > Build Bundle(s) / APK(s) > Build APK(s)** para obtener el archivo `.apk`.
