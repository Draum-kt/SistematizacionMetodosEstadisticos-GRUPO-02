# Bases de datos

Esta carpeta contiene las bases de datos utilizadas para el desarrollo del análisis estadístico sobre tamizaje de Trastorno del Espectro Autista (TEA) en niños de 4 a 11 años (`n = 292`).

## Archivos incluidos
- `autismo.csv`: Base de datos original sin modificaciones (292 registros y 22 variables). Conserva 4 registros con `?` en `Edad` y 11 categorías originales en `Etnicidad`.
- `autismo_procesado_final.csv`: Base de datos depurada para RStudio (292 registros y 25 variables). Estandariza nombres en *snake_case*, convierte los 4 `?` de edad a `NA`, consolida `etnicidad` en 8 categorías y añade `log_edad` y `edad_binaria`.

## Formatos de archivos
- CSV (`.csv`)

## Consideraciones
- Se conserva la base original (`autismo.csv`) intacta para garantizar trazabilidad y reproducibilidad.
- La variable `resultado` (puntaje de 0 a 10) clasifica de forma exacta a `diagnostico_tea` (`0–6` = `No`; `7–10` = `Sí`), por lo que se analiza en la estadística descriptiva y se excluye como predictor en la regresión logística.
