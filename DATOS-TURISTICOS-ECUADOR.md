# Proyecto de Análisis de Datos Turísticos en Ecuador
## 1. Introducción
El presente proyecto tuvo como finalidad desarrollar un entorno de análisis de datos turísticos utilizando herramientas de Python dentro de Google Colab.

Durante el desarrollo se trabajó con datos simulados relacionados con turistas, hospedajes y destinos turísticos en Ecuador, integrando información almacenada en una base de datos SQLite3 junto con datos generados artificialmente mediante la librería Faker.
Posteriormente, los datos fueron procesados y unificados en un único archivo CSV para facilitar el análisis exploratorio y la generación de visualizaciones interactivas.
El proyecto permitió aplicar distintas herramientas de manipulación, almacenamiento y visualización de datos, construyendo un flujo completo de trabajo desde la generación de información hasta su representación gráfica.
## 2. Marco Teórico de las Tecnologías y Librerías Utilizadas
* **2.1 Google Colab**
Es una plataforma basada en la nube que permite ejecutar notebooks de Python sin necesidad de instalar software localmente. Facilita el acceso a recursos computacionales y la integración con Google Drive.  
  `#Acceso a google drive`\
  `from google.colab import drive`\
  `drive.mount('/content/drive')`

* **2.2 Pandas**
Es una librería especializada en manipulación y análisis de datos estructurados. Proporciona estructuras como DataFrames que permiten organizar y procesar información eficientemente. Entre las principales funciones utilizadas se encuentran : a) Lectura de archivos CSV. b) Manipulación de tablas de datos. c) Unión de datasets. d)Limpieza y transformación de datos.
`import pandas as pd`

* **2.3 SQLite3**
Es un sistema gestor de bases de datos relacional ligero y embebido. Creación de bases de datos. Entre las principales funciones utilizadas se encuentran : a) Almacenamiento estructurado de información. b) Consultas SQL. c) Integración con Python.
`import sqlite3`

* **2.4 Bokeh**
Bokeh es una librería de visualización interactiva para Python orientada a gráficos dinámicos. Entre las principales funciones utilizadas se encuentran : 
a)Creación de gráficos interactivos. b) Visualización dinámica de datos turísticos. c) Representación estadística avanzada.

  `from bokeh.plotting import figure, show`\
  `from bokeh.io import output_notebook`\
  `from bokeh.models import ColumnDataSource`

* **2.5 PyGWalker** 
Es una herramienta que transforma DataFrames de Pandas en interfaces gráficas de exploración visual similar a una plataforma de inteligencia de negocios y análisis visual de datos. Entre las principales funciones utilizadas se encuentran : a) Exploración visual de datos. b)Creación automática de dashboards. c) Análisis interactivo.
`import pygwalker as pyg
pyg.walk(df)`

* **2.6 Matplotlib** 
Es una librería clásica de visualización de datos en Python. Entre las principales funciones utilizadas se encuentran : a)Creación de gráficos estadísticos. b) Histogramas. c) Gráficos de barras y líneas.
`import matplotlib.pyplot as plt`

* **2.7 Faker** 
Es una librería utilizada para generar datos ficticios automáticamente. Generación de registros simulados. Entre las principales funciones utilizadas se encuentran : a) Generación de registros simulados de cualquier tipo de datos requeridos. b) Producción de archivos CSV ficticios.\
`from faker import Faker`

* **2.8 Random** 
La librería permite generar valores aleatorios. Entre las principales funciones utilizadas se encuentran : a) Selección aleatoria de datos. b) Simulación de comportamientos turísticos. c) Variabilidad en registros generados.
`import random`
## 3. Descripción del dataset usado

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

## 4. Descripción de los pasos realizados en el proyecto
* **4.1 Creación de la Base de Datos** 
Se creó una base de datos utilizando SQLite3 dentro de Google Colab. En esta base se almacenó información relacionada con:
a) Detalle de ciudades del Ecuador.
b) Detalle de hospedajes.
* **4.2 Generación de Datos Ficticios** 
Con ayuda de la librería Faker se generó un archivo CSV con datos simulados de turistas y el viaje realizado.

 * **Información generada**
     * Edad.
     * País de origen.
     * Ciudad visitada.
     * Tipo de viaje.
     * Transporte utilizado.
     * Gastos turísticos.
     * Nivel de satisfacción.
* **4.3 Integración de Datos** 
Posteriormente se realizó la unión de:
Los datos almacenados en SQLite3.
Los datos generados mediante Faker en el archivo CSV.
El resultado fue un dataset unificado con las siguientes columnas:

| Columna               | Tipo   |
|-----------------------|--------|
| edad                  | int64  |
| pais_origen           | object |
| ciudad_ecuador        | object |
| tipo_viaje            | object |
| fecha_viaje           | object |
| transporte            | object |
| hospedaje             | object |
| personas_viaje        | int64  |
| dias_estancia         | int64  |
| pasajes               | int64  |
| costot_comida         | int64  |
| gastos_extras         | int64  |
| satisfaccion          | int64  |
| id_ciudad             | int64  |
| provincia             | object |
| region                | object |
| clima                 | object |
| altitud               | int64  |
| atractivo_principal   | object |
| id_hospedaje          | int64  |
| categoria             | object |
| precio_noche_promedio | int64  |
| incluye_desayuno      | object |

* **4.4 Limpieza y Procesamiento de Datos** 
Se realizó un proceso de validación y limpieza de datos para asegurar consistencia en el dataset final.

* Actividades realizadas
  * Verificación de tipos de datos.
  * Revisión de valores nulos.
  * Corrección de inconsistencias.
  * Compatibilidad entre tablas y registros.


* **4.5 Generación de Visualizaciones**

Finalmente se desarrollaron visualizaciones utilizando distintas librerías de Python. Herramientas utilizadas
a) Matplotlib. b) Bokeh. c) PyGWalker.
* **Visualizaciones realizadas**
  * Análisis de gastos turísticos.
  * Comparación de satisfacción de turistas.
  * Ciudades más visitadas.
  * Distribución de hospedajes.
  * Medios de transporte más utilizados.
### Grafica 1 : Tipos de viaje
#### La gráfica muestra la distribución de los diferentes tipos de viaje realizados por los turistas. Se observa la preferencia por tema de vacaciones y visitar a la familia 
![TIPOS DE VIAJE](https://github.com/Shomira/ProyectoFinalHerramientasIA/blob/main/images/bokeh_plo_Tipos%20de%20viaje.png "Tipos de viaje")

### Grafica 2 : Distribución por edades
#### La mayor concentración de turistas se encuentra alrededor de los 50 años, mientras que los grupos de 30 y 40 años muestran menor frecuencia. Esto indica que el turismo en la muestra está más asociado a adultos.

![TIPOS DE VIAJE](https://github.com/Shomira/ProyectoFinalHerramientasIA/blob/main/images/matplotlib_distribucionedades.png "Distribución por edades")

### Grafica 3 : Gasto comida por región
### El gasto promedio en comida es más alto en la Sierra, seguido por la Amazonía y la Costa. Esto refleja diferencias en hábitos de consumo y posiblemente en costos de vida entre regiones.

![TIPOS DE VIAJE](https://github.com/Shomira/ProyectoFinalHerramientasIA/blob/main/images/matplotlib_gastocomidaporregion.png "Gasto comida por región")

### Grafica 4 : Número de turistas por mes
#### La serie temporal muestra un aumento fuerte en junio 2025, con picos en octubre 2025 y enero 2026, seguido de una caída hacia mayo 2026.

![TIPOS DE VIAJE](https://github.com/Shomira/ProyectoFinalHerramientasIA/blob/main/images/matplotlib_numturistas%20por%20mes.png "Turistas por mes")

### Grafica 5 : Porcentaje gasto comida por ciudad
#### Las ciudades con mayor proporción de gasto en comida son Otavalo y Loja, mientras que Cuenca y Baños tienen menor participación. Esto sugiere que el consumo alimenticio varía significativamente según la localidad.
![TIPOS DE VIAJE](https://github.com/Shomira/ProyectoFinalHerramientasIA/blob/main/images/matplotlib_pie_promediogastocomidaciudad.png "Porcentaje gasto comida por ciudad")

### Grafica 6 : Satisfacción vs precio por noche
#### La dispersión indica que la satisfacción no depende linealmente del precio: hay niveles altos tanto en precios bajos como en intermedios, mientras que los precios más altos no garantizan mayor satisfacción. Esto refleja que la relación calidad-precio es clave en la experiencia turística.
![TIPOS DE VIAJE](https://github.com/Shomira/ProyectoFinalHerramientasIA/blob/main/images/matplotlib_satisfaccion_bs_precio%20noche.png "Satisfacción vs precio")

### Grafica 7 : Tabla gastos por provincia
#### El gráfico muestra que Chimborazo y Imbabura lideran en gasto total, mientras que Zamora Chinchipe registra el menor nivel. Esto evidencia una concentración económica en provincias con mayor actividad turística y comercial.
![TIPOS DE VIAJE](https://github.com/Shomira/ProyectoFinalHerramientasIA/blob/main/images/pywalker_gastos%20por%20provincia.png "Gastos por provincia")

### Grafica 8 : Personas por tipo de transporte
#### El gráfico muestra que el avión es el medio más utilizado, seguido por el bus, auto y motociclistas, mientras que ciclistas tiene menor participación.

![TIPOS DE VIAJE](https://github.com/Shomira/ProyectoFinalHerramientasIA/blob/main/images/pywalker_numperson_tipotransporte.png "Personas por tipo de transporte")

### Grafica 9 : Satisfacción por ciudad
#### La tabla evidencia que Baños, Riobamba y Guayaquil concentran los mayores niveles de satisfacción, mientras que Pastaza y Zamora presentan los más bajos. 
![TIPOS DE VIAJE](https://github.com/Shomira/ProyectoFinalHerramientasIA/blob/main/images/pywalker_satisfaccion_ciudad.png "Satisfacción por ciudad")


## 5. Conclusiones 
* Google Colab facilitó el desarrollo del proyecto gracias a su integración con herramientas de análisis de datos y almacenamiento en la nube.
* SQLite3 permitió gestionar información estructurada de manera eficiente y sencilla.
* Faker fue útil para generar grandes volúmenes de datos simulados necesarios para el análisis.
* La integración entre bases de datos y archivos CSV permitió construir un dataset completo y organizado.
* Las herramientas de visualización ayudaron a interpretar los datos de forma clara e interactiva.
* El proyecto demostró cómo distintas librerías de Python pueden integrarse para desarrollar soluciones de análisis de datos turísticos.
## 6. Bibliografía

* Bokeh Development Team. (2024). Bokeh documentation. Recuperado de <https://docs.bokeh.org/>
* Faker Developers. (2024). Faker documentation. Recuperado de https://faker.readthedocs.io/
* Google. (2024). Google Colaboratory. Recuperado de https://colab.research.google.com/
* Hunter, J. D. (2007). Matplotlib: A 2D graphics environment. Computing in Science & Engineering, 9(3), 90–95. https://doi.org/10.1109/MCSE.2007.55
* Kanaries. (2024). PyGWalker Documentation. Recuperado de https://docs.kanaries.net/pygwalker/
* McKinney, W. (2022). Python for Data Analysis (3rd ed.). O’Reilly Media.
* Python Software Foundation. (2024). sqlite3 — DB-API 2.0 interface for SQLite databases. Recuperado de https://docs.python.org/3/library/sqlite3.html
* Reback, J., et al. (2024). Pandas documentation. Recuperado de https://pandas.pydata.org/docs/