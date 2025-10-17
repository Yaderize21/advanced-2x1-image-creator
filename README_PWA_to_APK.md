Advanced 2x1 Image Creator — PWA package
=========================================

Incluye:
- index.html (tu archivo original)  -> coloca tu index.html en la raíz del paquete
- manifest.json
- service-worker.js
- icons/icon-512.png, icons/icon-192.png, icons/icon-144.png

Pasos rápidos para convertir a APK (2 métodos):

A) Usando PWABuilder (rápido, genera APK/Android App Bundle en la nube)
-----------------------------------------------------------------------
1. Sube los archivos a un hosting (GitHub Pages, Netlify o tu hosting preferido).
2. Entra a https://www.pwabuilder.com/ y pon la URL pública de tu sitio.
3. PWABuilder detectará tu manifest y te dará opciones para generar APK/AAB. 
4. Sigue las instrucciones (puedes elegir opciones como splash screen, nombre, package id).
5. Descarga el .apk o .aab generado y pruébalo en un dispositivo Android.

B) Empaquetar localmente con TWA (Trusted Web Activity) — recomendado para control total
--------------------------------------------------------------------------------------
1. Necesitas Node.js y Bubblewrap o Android Studio.
2. Instala Bubblewrap: `npm install -g @bubblewrap/cli`
3. Ejecuta: `bubblewrap init --manifest https://tu-sitio/manifest.json`
   (sigue los prompts: package id, app name, directorios)
4. `bubblewrap build` -> generará un proyecto Android listo para abrir en Android Studio.
5. Abre el proyecto en Android Studio, firma la app con tu keystore y genera APK/AAB.
6. Sube a Google Play o instala el APK en tu dispositivo.

Notas importantes:
- Asegúrate de que tu sitio (start_url) esté servido por HTTPS; Android requiere HTTPS para TWA.
- Ajusta el `manifest.json` (name, short_name, theme_color, background_color) según tus preferencias.
- Si la app necesita acceder a la cámara/archivo local avanzado deberás agregar permisos y modificar el WebView/TWA.
- Recomendación: prueba la versión PWA primero (instalar desde Chrome -> Add to home screen) para verificar comportamiento offline.

Archivos incluidos en este paquete:
- manifest.json
- service-worker.js
- icons/icon-512.png
- icons/icon-192.png
- icons/icon-144.png

¡Listo! Con estos archivos puedes crear la PWA e iniciar el empaquetado a APK. Si quieres, puedo guiarte paso a paso usando Bubblewrap o PWABuilder.