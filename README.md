# App Padel

App web de torneos de pádel para el club: inscripción de parejas, zonas, playoffs, cuadros de eliminación directa, programación en 2 canchas y resultados. Los jugadores solo ven; el club inicia sesión con usuario y contraseña para cargar y modificar.

- **Base de datos y login:** Supabase (proyecto "App Padel"). Reglas: todos leen, solo la cuenta del club escribe.
- **Hosting:** página estática (sin build). Se publica con GitHub Pages.
- **Instalable** en Android y iPhone (PWA).

Archivos: `index.html` (la app), `config.js` (conexión a Supabase, la clave es pública por diseño), `sw.js`, `manifest.webmanifest`, `icons/`.

La guía de puesta en marcha está en `GUIA-INSTALACION.md`.
