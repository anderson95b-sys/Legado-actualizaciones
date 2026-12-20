# Legado · actualizaciones

Aquí el juego **Legado** (Android) busca sus actualizaciones por partes.

- `version.json`: qué parche hay para cada versión del APK.
- `parches/<versión>/parche-N.pck`: cada parche trae solo lo que cambió desde ese APK.
- `base/<versión>/`: el contenido del APK de esa versión, en pedazos. Se usa para armar los parches.

Los parches se arman con `herramientas/actualizaciones/armar_parche.sh` del proyecto.
