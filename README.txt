# Caddy Vision AI Mobile V1.2

Prototipo PWA para Android y navegador.

## Publicar gratis con GitHub Pages
1. Crea un repositorio público llamado `caddy-vision-ai`.
2. Sube `index.html`, `manifest.webmanifest` y `sw.js` a la raíz del repositorio.
3. Ve a Settings > Pages.
4. En Build and deployment selecciona Deploy from a branch, rama `main`, carpeta `/root`.
5. Guarda y espera a que GitHub publique el sitio.
6. Abre la URL HTTPS en Chrome en tu Pixel 7 Pro y concede permiso de cámara.

**Importante:** el navegador solo permite `getUserMedia` en HTTPS o localhost. Abrir `index.html` desde RAR, `content://` o `file://` no habilita la cámara.

## Funciones
- Vista previa de cámara trasera.
- Captura de imagen.
- Marcación manual de pelota y hoyo.
- Línea recta de referencia.
- Interfaz español/inglés.

Esta versión no mide automáticamente la pendiente ni predice la caída real del green.
