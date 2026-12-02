# Gráficos estadísticos

Esta carpeta contiene las representaciones visuales generadas en R (`ggplot2`, `gridExtra`, `GGally`, `factoextra` y `ggmice`) a partir de `autismo_procesado_final.csv` y exportadas con `ggsave()`.

## Tipos de gráficos incluidos
- Gráficos de barras (frecuencias simples, proporciones y barras agrupadas por `diagnostico_tea`).
- Histogramas simples, de densidad y en paneles (`facet_wrap`, `grid.arrange`).
- Diagramas de caja / boxplots por sexo, diagnóstico TEA y grupo etario.
- Gráficos de dispersión con recta de regresión lineal (`lm`) y matriz de correlaciones (`ggpairs`).
- Dendrograma jerárquico (`fviz_dend`), gráfico de codo (`fviz_nbclust`) y clústeres K-means con PCA (`fviz_cluster`).
- Patrón de datos perdidos (`plot_pattern`) y validación de imputaciones (`ggmice`).
