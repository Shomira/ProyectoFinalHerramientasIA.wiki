#Proyecto de Análisis de Datos Turísticos en Ecuador
## 1. Introducción
El presente proyecto tuvo como finalidad desarrollar un entorno de análisis de datos turísticos utilizando herramientas de Python dentro de Google Colab.

Durante el desarrollo se trabajó con datos simulados relacionados con turistas, hospedajes y destinos turísticos en Ecuador, integrando información almacenada en una base de datos SQLite3 junto con datos generados artificialmente mediante la librería Faker.
Posteriormente, los datos fueron procesados y unificados en un único archivo CSV para facilitar el análisis exploratorio y la generación de visualizaciones interactivas.
El proyecto permitió aplicar distintas herramientas de manipulación, almacenamiento y visualización de datos, construyendo un flujo completo de trabajo desde la generación de información hasta su representación gráfica.
## 2. Marco Teórico de las Tecnologías y Librerías Utilizadas
* **Google Colab**
Es una plataforma basada en la nube que permite ejecutar notebooks de Python sin necesidad de instalar software localmente. Facilita el acceso a recursos computacionales y la integración con Google Drive.\n
`#Acceso a google drive
from google.colab import drive
drive.mount('/content/drive')`

* **Pandas**
Es una librería especializada en manipulación y análisis de datos estructurados. Proporciona estructuras como DataFrames que permiten organizar y procesar información eficientemente. Entre las principales funciones utilizadas se encuentran : a) Lectura de archivos CSV. b) Manipulación de tablas de datos. c) Unión de datasets. d)Limpieza y transformación de datos.
`import pandas as pd`

* **SQLite3**
Es un sistema gestor de bases de datos relacional ligero y embebido. Creación de bases de datos. Entre las principales funciones utilizadas se encuentran : a) Almacenamiento estructurado de información. b) Consultas SQL. c) Integración con Python.
`import sqlite3`

* **Bokeh**
Bokeh es una librería de visualización interactiva para Python orientada a gráficos dinámicos. Entre las principales funciones utilizadas se encuentran : 
a)Creación de gráficos interactivos. b) Visualización dinámica de datos turísticos. c) Representación estadística avanzada.

`from bokeh.plotting import figure, show`\n 
`from bokeh.io import output_notebook`\n
`from bokeh.models import ColumnDataSource`\n

* **PyGWalker** 
Es una herramienta que transforma DataFrames de Pandas en interfaces gráficas de exploración visual similar a una plataforma de inteligencia de negocios y análisis visual de datos. Entre las principales funciones utilizadas se encuentran : a) Exploración visual de datos. b)Creación automática de dashboards. c) Análisis interactivo.
`import pygwalker as pyg
pyg.walk(df)`

| Columna | Tipo | Descripción |
|---|---|---|
| `edad` | Numérica | Edad del turista que facilitó los datos |
| `pais_origen` | Categórica | País de procedencia del turista |
| `ciudad_ecuador` | Categórica | Ciudad visitada en Ecuador (`Manta`, `Cuenca`, `Riobamba`, `Otavalo`, `Guayaquil`, `Quito`, `Pastaza`, `Loja`, `Zamora`, `Baños`) |
| `tipo_viaje` | Categórica | Motivo del viaje (`Aventura`, `Negocios`, `Vacaciones`, `Estudio`, `Visita Familia`) |
| `fecha_viaje` | Fecha | Fecha del viaje |
| `transporte` | Categórica | Medio de transporte utilizado |
| `hospedaje` | Categórica | Tipo de hospedaje (`Casa huéspedes`, `Hostal`, `Resort`, `Hotel`, `Airbnb`) |
| `personas_viaje` | Numérica | Número de personas que viajan |
| `dias_estancia` | Numérica | Cantidad de días de estancia |
| `pasajes` | Numérica | Costo de pasajes |
| `costo_comida` | Numérica | Gasto total en comida |
| `gastos_extras` | Numérica | Otros gastos adicionales |
| `satisfaccion` | Numérica | Nivel de satisfacción del viajero (escala 1–10) |
| `id_ciudad` | Numérica | Identificador de ciudad |
| `provincia` | Categórica | Provincia de Ecuador (`Manabí`, `Azuay`, `Chimborazo`, `Imbabura`, `Guayas`, `Pichincha`, `Pastaza`, `Loja`, `Zamora Chinchipe`, `Tungurahua`) |
| `region` | Categórica | Región geográfica (`Costa`, `Sierra`, `Amazonía`) |
| `clima` | Categórica | Tipo de clima predominante (`Cálido`, `Templado`, `Frío`, `Húmedo`, `Tropical`) |
| `altitud` | Numérica | Altitud de la ciudad en metros sobre el nivel del mar (msnm) |
| `atractivo_principal` | Categórica | Principal atractivo turístico |
| `id_hospedaje` | Numérica | Identificador del hospedaje |
| `categoria` | Categórica | Categoría del hospedaje (`Familiar`, `Económico`, `Lujo`, `4 estrellas`, `Privado`) |
| `precio_noche_promedio` | Numérica | Precio promedio por noche |
| `incluye_desay` | Categórica | Indica si el hospedaje incluye desayuno (`No`, `Sí`, `Depende`) |