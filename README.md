# Minería de datos sobre anime: exploración y predicción de puntajes

## Qué es

Proyecto grupal de minería de datos con un dataset de animes y calificaciones de usuarios. El informe del Hito 1 incluye:

- Exploración y visualización de los datos.
- Preguntas de investigación sobre predicción de géneros, clustering y predicción del puntaje (*score*), con su propuesta metodológica.
- Un experimento preliminar de regresión para predecir el puntaje, con modelos evaluados por validación cruzada (MAE, RMSE y R²) y comparados con una línea base que predice la media.

## Contenido

- `Hito_1_informe.ipynb`: informe principal (versión exportada en `Hito_1_informe.html`).
- `anime.ipynb`: cuaderno de trabajo, con código en borrador que no se ejecuta completo de principio a fin.
- `WST/main.py`: prueba inicial de *web scraping* sobre books.toscrape.com.

## Tecnologías

Python, Jupyter, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, Requests y Beautiful Soup.

## Cómo ejecutar

Los datasets **no están incluidos** en el repositorio.

1. Descarga el [User AnimeList Dataset de Kaggle](https://www.kaggle.com/datasets/ramazanturann/user-animelist-dataset).
2. Deja `animes.csv` y `ratings.csv` en la raíz del repositorio.
`ratings.csv` es muy grande: cargarlo requiere bastante memoria RAM.

3. Instala las dependencias y abre el informe:

```bash
pip install notebook pandas numpy matplotlib seaborn scikit-learn
jupyter notebook Hito_1_informe.ipynb
```

Para la prueba de *scraping* (requiere conexión a internet):

```bash
pip install requests beautifulsoup4 pandas
python WST/main.py
```

## Mi aporte

Fue un trabajo en equipo: hice la propuesta metodológica de la primera pregunta de investigación y participé en las sesiones grupales, incluido el análisis de resultados.
