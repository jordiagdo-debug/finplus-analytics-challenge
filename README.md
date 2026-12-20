# FinPlus Analytics Challenge

## Equipo grupo5

- Jordi Aguado - Tech Lead
- Lucas Bravo - Data Engineer
- Javier Garrido - Data Analyst
- Pablo Prost - Data Scientist

## Descripción

Proyecto de análisis de datos financieros mediante
PySpark y Machine Learning, con visualización
de resultados en Tableau.

## Requisitos

- Docker Desktop
- Visual Studio Code
- GitHub Desktop
- Extensión de Jupyter

## Ejecución

1. Clonar el repositorio.
2. Abrir el proyecto en VS Code.
3. Iniciar Docker Desktop.
4. Ejecutar docker-compose up --build.
5. Conectar VS Code con el servidor de Jupyter.
6. Seleccionar el kernel de Python 3.

## Orden de ejecución y reproducibilidad

Los ficheros `CLIENTS.csv`, `BEHAVIOURAL.csv`, `Data_Dictionary.xlsx` y los datasets en `data/processed/` (Parquet) no se versionan en GitHub. Coloca los datos de entrada en el volumen montado en `/home/jovyan/data/` antes de ejecutar el pipeline:

1. **`notebooks/01_ETL.ipynb`** (Lucas): ingesta en PySpark, controles de calidad, corrección de `CREDIT_CARD_BALANCE`, integración por `CLIENT_ID` y escritura de Parquet en `/home/jovyan/data/processed/`.
2. **`notebooks/02_EDA.ipynb`** (Javier): lectura de `processed/clientes_integrados`, contraste de hipótesis y cálculo de KPIs iniciales.
3. **`notebooks/03_Machine_Learning.ipynb`** (Pablo): análisis del desbalanceo de `NON_COMPLIANT_CONTRACT`, revisión temporal de `DATE` y formulación inicial del problema.

## Organización

- notebooks: código del proyecto.
- docker: configuración del entorno.
- dashboard: visualización de resultados.
- results: archivos de resultados.
- docs: documentación.

## Datos del proyecto

Los datos originales han sido proporcionados por FinPlus.

Cada integrante debe crear una carpeta data en la raíz
del proyecto y copiar los siguientes archivos:

- CLIENTS.csv
- BEHAVIOURAL.csv
- Data_Dictionary.xlsx

Docker monta esta carpeta en /home/jovyan/data.

Los datos originales no se subirán al repositorio.
La carpeta data está excluida mediante .gitignore.

## Versiones del entorno

- Imagen base: jupyter/pyspark-notebook fijada por digest
  (sha256:58377aaa152b741e244f201679f96d909a024ea337088cc276b0ee32ab3f076f)
- Python: 3.11.6
- Apache Spark / PySpark: 3.5.0
- Scala: 2.12.18
- Java: OpenJDK 17.0.8.1
- pandas: 2.0.3
- matplotlib: 3.8.0
- JupyterLab: 4.0.7

Nota: PySpark viene incluido con Spark en la imagen base
(no se instala con pip).

## Machine Learning

Hemos desarrollado un problema de clasificación
utilizando NON_COMPLIANT_CONTRACT como variable objetivo.

Las variables seleccionadas inicialmente son
TOTAL_INCOME y AMOUNT_PRODUCT.

Los datos se han dividido aproximadamente en un 80 %
para entrenamiento y un 20 % para evaluación,
manteniendo la proporción de las clases.

Hemos comparado tres enfoques:

- Baseline de la clase mayoritaria.
- Regresión logística.
- Árbol de decisión.

Los resultados se han evaluado mediante accuracy,
precision, recall y F1.

Los tres enfoques han obtenido una accuracy del 91,95 %,
pero ninguno detecta los casos de la clase minoritaria.

El código se encuentra en 03_Machine_Learning.ipynb.

Las métricas se encuentran en results/ml_metricas.csv
y su interpretación en docs/resultados_ml.md.

Los modelos corresponden a un experimento de
clasificación retrospectiva y no están validados
para predecir incumplimientos futuros.

## Dashboard

Se ha desarrollado un dashboard interactivo en Tableau Public para visualizar los principales indicadores y distribuciones de los clientes.

- **Archivo:** `dashboard/FinPlus_Public.twbx`
- **Responsable:** Jordi
- **Contenido principal:** KPIs (Total de clientes, Cobertura, Ingresos e Importe), distribución de clientes, ingresos y cuotas por clase, clase 1 por producto y pagos por clase, con filtros interactivos.

