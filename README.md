# Análisis y limpieza de datos — Checkpoint 6

**Alumno:** Ian Zaid (PanTostado09)
**Materia:** Ciencia de datos — Hybridge Education
**Checkpoint 6:** Análisis y limpieza de datos

Repositorio de trabajo a partir de la plantilla de la materia
(`mendiolaleonel2002-debug/analisis_exploratorio`), con los tres notebooks
ejecutados y verificados celda por celda.

## Contenido

- `1_limpieza_de_datos.ipynb` — Limpieza del dataset de delitos de México:
  detección de encoding (ISO-8859-1, verificado con `chardet`), normalización
  de nombres de columnas, selección de variables, conversión a formato largo
  con `melt` (de 31,360 filas anchas a 376,320 observaciones), agrupación por
  tipo de delito y construcción de una columna de fecha. El resultado se
  guarda como `data/delitos.csv`.
- `2_eda_imdb.ipynb` — Análisis exploratorio del dataset de IMDB: inspección,
  renombrado de columnas, valores nulos y `dropna`, estadísticos descriptivos,
  histogramas de Metascore y Rating, frecuencias de calificaciones y matriz
  de correlación con `matshow`.
- `3_ejercicios_pandas_delitos.ipynb` — Ejercicios de incidencia delictiva:
  serie de tiempo de homicidios en tres estados, preguntas con filtros y
  agregaciones (por ejemplo, 726 homicidios en Colima en 2018), gráficas de
  pastel por año con `subplots` y tasa de homicidios por cada 100,000
  habitantes uniendo delitos con población.
- `data/imdb.csv` — Dataset de películas incluido en el repo. Los datasets de
  delitos y población se descargan automáticamente desde el repositorio
  plantilla al ejecutar los notebooks, para mantener este repo ligero.

## Cómo ejecutarlos

```bash
pip install -r requirements.txt
jupyter notebook
```

Ejecuta los notebooks en orden (1, 2 y 3) y las celdas de arriba hacia
abajo. Todas las salidas y gráficas ya están incrustadas como evidencia.
