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



