# Bacatá: publicación de la PWA en Amplify Hosting

La PWA ya usa Vite, IndexedDB y Workbox. La rama de GitHub Pages conserva su base /bacata/; la configuración de Amplify construye con BASE_PATH=/ porque se sirve desde la raíz del dominio. Solo se publica dist/.

## Antes de publicar

```sh
npm ci
npm run validate:content
npm test
BASE_PATH=/ npm run build
npm run preview
```

Prueba instalación de la PWA, actualización del service worker, uso sin conexión, progreso tras recargar y borrado de datos. No uses datos personales de alumnos en las pruebas. El código de clase es una validación de formato local: no acredita identidad ni existe sincronización docente entre dispositivos.

Conecta esta rama de preparación a Amplify Hosting, selecciona Node 22 y conserva amplify.yml. Si se incorporan rutas SPA en el futuro, configura un fallback a index.html que excluya los assets. No añadas backend ni datos de menores sin definir consentimiento, controles de propiedad y una validación de privacidad.

No se ha desplegado en AWS ni modificado GitHub Pages. Antes de publicar, revisa los costes y la política de acceso al entorno.
