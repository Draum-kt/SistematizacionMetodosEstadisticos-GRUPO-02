# Sistematización de Métodos Estadísticos - Grupo 02
## Tamizaje de Trastorno del Espectro Autista (TEA) en Población Infantil

## Descripción del proyecto
Repositorio del Grupo 02 destinado a la documentación reproducible del proceso de limpieza, análisis estadístico, modelamiento y visualización de datos sobre el tamizaje de Trastorno del Espectro Autista (TEA) en niños de 4 a 11 años (`n = 292`), desarrollado en RStudio y Quarto para el curso de Métodos Estadísticos | UPSJB.

## Objetivo general
Sistematizar los procedimientos de análisis estadístico mediante documentos reproducibles para evaluar los factores sociodemográficos y clínicos asociados al tamizaje positivo de TEA infantil.

## Objetivos específicos
- Depurar, estandarizar y acondicionar la base de datos de tamizaje infantil (`autismo.csv` → `autismo_procesado_final.csv`).
- Describir el perfil sociodemográfico y clínico de la muestra (`n = 292`) mediante medidas de resumen y Tabla 1 (`gtsummary`).
- Visualizar distribuciones y relaciones entre variables con `ggplot2`, `gridExtra` y `GGally`.
- Estimar tamaño de muestra (`epiR`), evaluar supuestos de normalidad y bondad de ajuste (`shapiro.test`, `chisq.test`), y aplicar pruebas paramétricas (`t.test`, `aov`, `TukeyHSD`).
- Ajustar modelos de regresión lineal (`lm`), regresión logística univariada y multivariada (`glm`, `step`, `performance`) y regresión de Poisson.
- Aplicar técnicas de agrupamiento no supervisado (clustering jerárquico y K-means) e imputación múltiple de datos perdidos (`mice`, `ggmice`).

## Metodología
1. Importación e inspección de la base de datos original (`autismo.csv`).
2. Limpieza, eliminación de ítems redundantes y acondicionamiento de variables clínicas (`autismo_procesado_final.csv`).
3. Análisis descriptivo, Tabla 1 y visualización gráfica.
4. Cálculo de tamaño de muestra, pruebas de bondad de ajuste, t de Student, ANOVA y regresión lineal simple.
5. Regresión logística binaria (univariada y multivariada con evaluación de AIC y VIF) y regresión de Poisson.
6. Clustering (jerárquico y K-means) e imputación múltiple con MICE.
7. Interpretación clínica y redacción de conclusiones en documentos reproducibles.

## Estructura del repositorio
- `datos/`: Bases de datos original y procesada, y diccionario de variables.
- `scripts/`: Scripts en R y documentos Quarto (`.qmd`) del análisis reproducible.
- `resultados/`: Tablas exportadas (`.docx`) y reportes renderizados desde Quarto.
- `graficos/`: Visualizaciones estadísticas exportadas en `.png`.
- `documentos/`: Planteamiento del problema, metodología, informe final y referencias.

## Integrantes — Grupo 02
- Capellan Yaresi Jazmín Julieta
- Ochoa Fajardo Josmary
- Pariona Medina Yessenia
- Quispe Gameros Luana
- Santos Vásquez Mayra Elizeth
- Zevallos Pérez William Raúl

## Estado del proyecto
En desarrollo.
