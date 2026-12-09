# Mis bots (app del móvil)

App web instalable que enseña el dashboard de la empresa de trading en el móvil.

- Solo contiene la página. No hay datos ni claves en este repositorio.
- Los datos los suben los bots cada 5 minutos a la rama `movil` del repositorio privado
  `empresa-trading` (`movil.json`). La app los lee con una clave de GitHub de solo lectura
  que se guarda únicamente en el móvil.
- Se publica con GitHub Pages (Settings → Pages → rama `main`, carpeta `/ (root)`).
