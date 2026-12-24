# NEON LIFT — build 001

PWA local-first para Android. Incluye:
- Rutinas editables y registro de series (kg/repeticiones).
- Temporizador de descanso y registro de sesiones.
- Importación inicial de CSV/JSON de Hevy (ver limitaciones).
- Copia de seguridad/restauración JSON.
- Música opcional mediante archivo de audio seleccionado por el usuario.
- Service worker para funcionamiento offline tras la primera visita.

## Publicar en GitHub Pages
1. Descomprime `neon-lift-v0.1.zip`.
2. Sube el contenido de esta carpeta a la raíz de un repositorio GitHub.
3. En Settings → Pages, selecciona Deploy from a branch, rama `main`, carpeta `/ (root)`.
4. Abre la URL de GitHub Pages en Chrome Android → menú ⋮ → Añadir a pantalla de inicio / Instalar aplicación.

## Importación Hevy
En Hevy, exporta tus datos desde Ajustes / Exportar datos. Si recibes CSV separados, selecciona los archivos CSV. Para un JSON compatible, la app acepta objetos con `routines[]` y `workouts[]`.
La versión 0.1 no descomprime ZIP directamente; extrae su contenido y selecciona los CSV.
El esquema CSV de exportación puede variar entre versiones de Hevy. Tras recibir tu exportación real, se ajustará el mapeador para garantizar la importación de todos los campos y las rutinas.

## Privacidad
Los datos de entrenamiento se guardan en `localStorage` del navegador. No se envían a GitHub ni a un servidor. Si borras los datos del navegador, puedes perderlos: exporta backups periódicos. El audio elegido no se sube a ningún sitio.
