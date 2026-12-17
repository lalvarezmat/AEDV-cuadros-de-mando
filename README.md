# Cuadros de mandos AEDV

Cuadros de mandos de ejemplo de la asignatura **Análisis Exploratorio de Datos y Visualización** (Grado en Ciencia e Ingeniería de Datos, ULPGC) que se ejecutan en el navegador con [shinylive](https://posit-dev.github.io/r-shinylive/): R funciona dentro de la página (webR), sin servidor.

**Ábrelos aquí:** <https://lalvarezmat.github.io/AEDV-cuadros-de-mando/>

| Cuadro de mandos | Versión para RStudio |
|---|---|
| [Gasto público por sectores (Eurostat)](https://lalvarezmat.github.io/AEDV-cuadros-de-mando/eurostat_gasto_publico/) | [Dashboard_eurostat_gasto_publico.Rmd](https://ctim.es/AEDV/Dashboard_eurostat_gasto_publico.Rmd) |
| [Ocupados de la EPA por comunidad autónoma (INE)](https://lalvarezmat.github.io/AEDV-cuadros-de-mando/epa_ocupados/) | [Dashboard_epa_ocupados.Rmd](https://ctim.es/AEDV/Dashboard_epa_ocupados.Rmd) |

La primera vez el navegador descarga R y los paquetes que usa el cuadro de mandos (unos 300 MB), así que tarda; las siguientes se abre mucho antes.

Cada cuadro de mandos se genera automáticamente a partir de su `.Rmd` (flexdashboard con `runtime: shiny`) y se exporta con `shinylive::export()`. El código está en `app.json` de su carpeta.
