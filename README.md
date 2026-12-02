# Sistematización de Métodos Estadísticos - Grupo 02
## Tamizaje de Trastorno del Espectro Autista (TEA) en Población Infantil

## Descripción del proyecto
Repositorio del Grupo 02 destinado a la documentación reproducible del proceso de limpieza, análisis estadístico y visualización de datos sobre el tamizaje de Trastorno del Espectro Autista (TEA) en niños de 4 a 11 años (`n = 292`), desarrollado en RStudio y Quarto para el curso de Métodos Estadísticos (UPSJB).

## Objetivo general
Sistematizar los procedimientos de análisis estadístico mediante documentos reproducibles para evaluar los factores sociodemográficos, clínicos y puntajes asociados al tamizaje positivo de TEA infantil.

## Objetivos específicos
- Organizar y depurar la base de datos de tamizaje infantil (`autismo.csv` → `autismo_procesado_final.csv`).
- Aplicar métodos estadísticos descriptivos para caracterizar la muestra (`n = 292`).
- Aplicar pruebas de normalidad y métodos estadísticos inferenciales (asociación bivariada y modelos de regresión).
- Elaborar tablas y gráficos estadísticos reproducibles en R (`ggplot2`).
- Documentar e interpretar los resultados obtenidos en formato académico.

## Metodología
1. Recolección e importación de la base de datos original (`autismo.csv`).
2. Limpieza, tratamiento de valores faltantes (`?` → `NA`) y recodificación (`autismo_procesado_final.csv`).
3. Análisis estadístico descriptivo (frecuencias, proporciones, media, desviación estándar, mediana y rango intercuartílico).
4. Análisis estadístico inferencial (pruebas de normalidad, Chi-cuadrado, U de Mann-Whitney y regresión logística).
5. Visualización de resultados.
6. Interpretación y conclusiones en documento Quarto (`.qmd`).

## Estructura del repositorio
- `datos/`: Bases de datos original y procesada, y diccionario de variables.
- `scripts/`: Scripts en R y documento Quarto (`.qmd`) del análisis reproducible.
- `resultados/`: Tablas resumen y reporte compilado.
- `graficos/`: Visualizaciones estadísticas exportadas.
- `documentos/`: Planteamiento del problema, metodología, informe final y referencias.

## Integrantes — Grupo 02
-
-
-
-
-

## Estado del proyecto
En desarrollo.
