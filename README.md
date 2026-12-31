# Mi Canal Studio

Estudio base para cargar archivos de proyecto (como `CLAUDE.md`, `SKILL.md`, `guion.md` o `tomas.js`), aplicar parches incrementales y compilar un APK de prueba en Android mediante GitHub Actions.

## Estructura
- `package.json` — Dependencias de Capacitor.
- `capacitor.config.json` — Configuración de la app (`webDir: "www"`).
- `www/index.html` — Interfaz de carga y edición de parches.
- `.github/workflows/build-apk.yml` — Compila `app-debug.apk` y lo publica como Artifact.

## Cómo obtener el APK
1. Sube los archivos a la rama `main`.
2. Ve a **Acciones** → **Build Android APK** → **Run workflow**.
3. Cuando termine en verde, descarga el `.zip` de **Artifacts** (no el ZIP del código fuente).
