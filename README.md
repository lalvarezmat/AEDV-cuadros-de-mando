# Cuadros de mandos AEDV

Cuadros de mandos de ejemplo de la asignatura **Análisis Exploratorio de Datos y Visualización** (Grado en Ciencia e Ingeniería de Datos, ULPGC) que se ejecutan en el navegador con [shinylive](https://posit-dev.github.io/r-shinylive/): R funciona dentro de la página (webR), sin servidor.

**Ábrelos aquí:** <https://lalvarezmat.github.io/AEDV-cuadros-de-mando/>

| Cuadro de mandos | Versión para RStudio |
|---|---|
| [Mapa coroplético del gasto público por sectores](https://lalvarezmat.github.io/AEDV-cuadros-de-mando/mapa_coropletico/) | [Dashboard_mapa_coropletico.Rmd](https://ctim.es/AEDV/Dashboard_mapa_coropletico.Rmd) |

La primera vez el navegador descarga R y los paquetes que usa el cuadro de mandos (unos 160 MB), así que tarda; las siguientes se abre en unos segundos.

Este repositorio contiene el sitio ya exportado con `shinylive::export()`; el código de cada cuadro de mandos está en su carpeta, en `app.json`.
