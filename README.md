# Análisis de emisiones globales y cambio climático (R)

## Descripción del proyecto
Este proyecto realiza un análisis exhaustivo y de transformación estadística sobre las series históricas de emisiones de gases contaminantes y su relación con el cambio de temperatura superficial. El objetivo es consolidar, reestructurar y limpiar datos complejos para extraer patrones de contaminación por países y sectores industriales.

**Dataset:** el análisis se basa en los datos del Banco Mundial (Portal de Conocimiento Climático), previamente filtrados y publicados en Kaggle como *"Factors of Global Yearly Temperature Change"*.

## Tecnologías y librerías
* **R**: lenguaje base para el análisis estadístico.
* **R Markdown (`.Rmd`)**: para la creación de reportes e informes dinámicos y reproducibles.
* **Ecosistema Tidyverse (`tidyr` y `dplyr`)**: unión, filtrado avanzado y reestructuración de datasets.
* **Plotly / Ggplot2**: generación de series temporales dinámicas y visualizaciones interactivas.

## Puntos clave del análisis

### 1. Reestructuración y pivotado de datos
* **Normalización de Fuentes**: transformación del dataset original desde un formato ancho (múltiples columnas anuales de `F1970` a `F2021`) a un formato largo con variables explícitas utilizando `pivot_longer()`.
* **Limpieza de Tipos**: eliminación de prefijos innecesarios en las variables temporales y conversión de la columna de años a tipo numérico entero.

### 2. Control de calidad y filtrado sectorial
* **Tratamiento de Nulos**: evaluación y gestión del impacto de los valores faltantes (`NA`) tras la reestructuración de las variables.
* **Remoción de Duplicidades**: identificación y exclusión estratégica de categorías industriales agregadas (como *Energy* o *Other*) para aislar las fuentes específicas de contaminación sin duplicar los totales.

### 3. Ingeniería de características (feature engineering)
* **Análisis Geográfico (España)**: filtrado y cálculo de las emisiones medias anuales agregadas por tipo de gas en el marco nacional.
* **Segmentación de Niveles**: creación de la variable discreta `LEVEL_EMISSIONS` segmentada en tres tramos estratégicos (LOW, MED y HIGH) para clasificar el volumen histórico de la lesividad ambiental.

## ¿Cómo ejecutarlo?
1. Asegúrate de tener instalado **R** y **RStudio** en tu equipo.
2. Descarga el dataset original y colócalo en el directorio de trabajo. (La fuente original en la que se publican los datos filtrados en Kaggle es la
siguiente: https://www.kaggle.com/datasets/rafsunahmad/global-yearly-temperature-
change-in-the-surface)
3. Instala las dependencias ejecutando en tu consola de R:
   ```R
   install.packages(c("tidyverse", "plotly"))
