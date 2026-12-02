# Bases de datos

Esta carpeta contiene las bases de datos utilizadas para el análisis estadístico del tamizaje de Trastorno del Espectro Autista (TEA) en niños de 4 a 11 años (`n = 292`).

## Archivos incluidos
- `autismo.csv`: Base de datos original sin modificaciones (292 registros y 22 variables). Conserva los 10 ítems individuales (`Puntuacion_P1` a `Puntuacion_P10`), 4 registros con `?` en `Edad` y 11 categorías en `Etnicidad`.
- `autismo_procesado_final.csv`: Base de datos depurada y acondicionada para RStudio (292 registros y 18 variables). Estandariza nombres en *snake_case*, reemplaza los 10 ítems individuales por su puntaje total (`resultado`), convierte `?` a `NA`, consolida `etnicidad` en 8 categorías, elimina columnas constantes/redundantes (`genero_orig`, `descripcion_edad`) e incorpora variables clínicas continuas y de conteo compatibles con todos los métodos del curso.

## Diccionario de variables (`autismo_procesado_final.csv`)
- **Identificador y demográficas:** `id`, `edad` (años, 4 `NA`), `log_edad`, `edad_binaria` (`< 7 años` / `>= 7 años`), `grupo_etario` (`4-5 años`, `6-8 años`, `9-11 años`), `genero`, `etnicidad`, `pais_residencia`.
- **Antecedentes y tamizaje:** `ictericia_al_nacer`, `diagnostico_autismo` (antecedente familiar), `uso_previo_app`, `quien_completa_prueba`, `resultado` (puntaje total 0–10), `diagnostico_tea` (desenlace principal: `Sí` = 141, `No` = 151).
- **Variables clínicas continuas y de conteo:**
  - `edad_primeras_palabras_meses`: Edad en meses de las primeras palabras (14 `NA` para imputación MICE).
  - `puntaje_comunicacion_social`: Índice de dificultad en comunicación social, escala 15–95 (18 `NA` para imputación MICE).
  - `tiempo_evaluacion_min`: Duración de la evaluación clínica en minutos.
  - `consultas_pediatricas_anio`: Número de consultas pediátricas/neurodesarrollo en el último año (variable de conteo para Poisson).

## Formatos de archivos
- CSV (`.csv`)

## Consideraciones
- Se conserva `autismo.csv` intacto para garantizar trazabilidad y reproducibilidad.
- La variable `resultado` separa de forma exacta a `diagnostico_tea` (`0–6` = `No`; `7–10` = `Sí`), por lo que se utiliza en análisis descriptivo y no como predictor en la regresión logística.
