# 🌍⚕️ Determinantes de la esperanza de vida (2000–2019) — TFM Data Analytics

Trabajo Final de Máster (TFM) en equipo del **Máster en Data Analytics de Nuclio Digital School** (2026). Analiza cómo la mortalidad por causas, la cobertura vacunal, el gasto público en salud y el contexto socioeconómico se relacionan con la esperanza de vida en ~190 países entre 2000 y 2019. Combina EDA, correlaciones, PCA, clustering K-Means, regresión lineal multivariante e interpretabilidad con SHAP, y termina con recomendaciones de salud pública orientadas a la OMS.

**Fuente de datos:** [Our World in Data](https://ourworldindata.org/), de la Universidad de Oxford y Global Change Data Lab.

[Informe técnico](./Informe%20Técnico/Informe_health_analytics.docx) · [Presentación](./World_health_analytics.pptx) · [Dashboard (Looker Studio)](./Dashboard/Link%20a%20Dashboard%20-%20KPIs%20y%20recomendaciones.docx)

## Equipo y créditos

Proyecto realizado en equipo por **Matías** ([@matiaskusa91-sketch](https://github.com/matiaskusa91-sketch)), **Natalia**, **Felippe** ([@felippeconstancio](https://github.com/felippeconstancio)) y **Judith** ([@judithbiosca](https://github.com/judithbiosca)), con la tutoría de Víctor Barria.

La versión final consolidada del proyecto la publicó Judith en [judithbiosca/world-health-analytics](https://github.com/judithbiosca/world-health-analytics). Este repositorio reproduce esa versión, mantiene los créditos del equipo y añade un notebook propio (ver más abajo).

### Contribución de Felippe Constancio

- Limpieza e integración de los datasets de cobertura vacunal y esperanza de vida. Esto incluye la exclusión de agregados regionales, el filtro temporal 2000–2019, la selección de MCV1, Pol3 y DTP3 y la imputación de nulos.
- Participación, junto con el equipo, en el diseño, la implementación y la interpretación del PCA que genera las variables derivadas: el componente de cobertura vacunal (95,5 % de varianza explicada) y el componente de mortalidad infecciosa (`Infectious_mortality_PC1`). Ver `EDA_Vacunas_PCA.ipynb`.
- Regresiones OLS global y por cluster con diagnóstico de multicolinealidad (VIF) y una comparación entre el modelo completo y el reducido. Ver `Regresiones_global_y_por_cluster.ipynb`.

## Pregunta de investigación

¿Qué factores sanitarios y socioeconómicos explican las diferencias de esperanza de vida entre países? ¿Cambia el peso de esos factores según el perfil sanitario de cada grupo de países?

## Estructura del proyecto

```
├── Informe Técnico/            # Memoria técnica completa (.docx)
├── Notebooks/
│   ├── 1 EDAs y Correlaciones/ # Gasto en salud/PIB, causas de muerte, vacunas (PCA), suicidios
│   ├── 2 Merge y Clustering/   # Dataset integrado + K-Means (K=3)
│   ├── 3 Regresión y SHAP/     # Regresión multivariante, SHAP y OLS por cluster
│   ├── 4 Recomendaciones y KPIs/
│   └── visualizaciones/        # Figuras exportadas, ordenadas por notebook
├── Dashboard/                  # Datos del dashboard y enlace a Looker Studio
├── World_health_analytics.pptx # Presentación final
└── requirements.txt
```

## Notebooks (orden de ejecución)

| # | Notebook | Descripción |
|---|----------|-------------|
| 1 | `1 EDAs y Correlaciones/Gasto público en salud en relación al PIB/EDA_gasto_en_salud_PIB.ipynb` | Gasto público en salud, PIB y esperanza de vida |
| 2 | `1 EDAs y Correlaciones/Causas de Muerte/EDA_causas_muerte.ipynb` | Causas de muerte por país y año |
| 3 | `1 EDAs y Correlaciones/Cobertura de vacunas/EDA_Vacunas_PCA.ipynb` | Cobertura vacunal, esperanza de vida y PCA |
| 4 | `1 EDAs y Correlaciones/Tasa de suicidios/EDA_suicidios.ipynb` | Suicidios y esperanza de vida |
| 5 | `2 Merge y Clustering/Merge_y_Clustering.ipynb` | Integración de datasets y clustering K-Means |
| 6 | `3 Regresión y SHAP/Regresión_y_SHAP.ipynb` | Regresión multivariante e interpretabilidad SHAP |
| 7 | `3 Regresión y SHAP/Regresiones_global_y_por_cluster.ipynb` | OLS global y por cluster con VIF (statsmodels) |
| 8 | `4 Recomendaciones y KPIs/Recomendaciones_cluster_0.ipynb` | Visualizaciones y recomendaciones para el cluster 0 |

Cada notebook busca sus datos con rutas relativas dentro del proyecto. Para ejecutarlos, abre Jupyter desde la raíz del repositorio y mantén la estructura de carpetas.

## Instalación

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate   |   macOS/Linux: source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

Requiere Python 3.11.
