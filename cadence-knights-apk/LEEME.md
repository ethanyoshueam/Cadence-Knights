# Cadence Knights: proyecto para generar el APK

## Primera vez
1. Crea una cuenta gratis en github.com y un repositorio nuevo (público).
2. En el repositorio pulsa Add file > Upload files y arrastra TODO el contenido de esta carpeta: la carpeta www, la carpeta .github, package.json, capacitor.config.json, debug.keystore, .gitignore y los demás archivos. Pulsa Commit changes.
   - En Mac las carpetas que empiezan con punto están ocultas: en el Finder pulsa Cmd + Shift + . para verlas.
   - Si no logras subir .github, usa Add file > Create new file, escribe como nombre .github/workflows/build.yml y pega dentro el contenido de build-workflow.yml.
3. Abre la pestaña Actions. Debería estar corriendo "Build APK" (tarda unos minutos). Si no arrancó, entra a "Build APK" y pulsa Run workflow.
4. Cuando termine con una marca verde, abre esa ejecución y baja hasta Artifacts: descarga cadence-knights-apk (un zip que contiene app-debug.apk).
5. Pasa el APK a tu celular e instálalo. Android te pedirá permitir instalar apps de fuentes desconocidas.

## Actualizar el juego
Cuando tengas un index.html nuevo: en el repositorio entra a la carpeta www, pulsa Add file > Upload files y sube el index.html (reemplaza al anterior). Se compila un APK nuevo solo. Como todos los APK se firman con el mismo debug.keystore, se instalan encima del anterior y conservas tu progreso.

## Notas
- Es un APK de prueba (debug): sirve para tu celular, no para publicar en Play Store.
- debug.keystore es una clave de prueba pública, suficiente para uso personal.
- Si algo falla, abre la ejecución en Actions, copia el error y pégamelo.
