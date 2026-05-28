# Genera una aplicación de Inteligencia Artificial que use librerías de software libre a través de herramientas colaborativas.

## 1.- Introducción

En el presente trabajo final se utilizó la herramienta de ciencia de datos Python, enfocándose en realizar un análisis y visualización de datos. Para el desarrollo de las actividades se trabajó con dos fuentes de información: un dataset en formato CSV relacionado con la salud mental adolescente y una base de datos SQLite que contiene información de encuestas sobre salud mental.

A lo largo del desarrollo se ejecutaron procesos de carga, exploración, depuración, integración y análisis de datos utilizando la librería Pandas, permitiendo organizar y procesar la información de manera eficiente. Asimismo, se elaboraron diversas visualizaciones estadísticas mediante Matplotlib, con el propósito de representar gráficamente los datos y facilitar su interpretación.

El proyecto fue desarrollado en el entorno Google Colab y posteriormente almacenado en un repositorio de GitHub, junto con los archivos utilizados y generados durante el proceso de análisis.

## 2.- Marco teórico de las tecnologías/librerías usadas/

### Google Colab
Su abreviatura es Colaboratory, es una plataforma gratuita creada por Google, permite escribir y ejecutar código Python en la nube desde el navegador, sin instalar absolutamente nada. Funciona como un bloc de notas interactivo, denominado notebook, donde puedes mezclar texto, código, imágenes, gráficos, resultados y enlaces en un mismo lugar (Mentores Tech, 2025).

### Librería Pandas
Es una librería de Python de código abierto muy valorada por sus capacidades de análisis y manipulación de datos. Simplifica los procesos de limpieza, modificación, modelado y organización de datos para mejorar su comprensión y obtener información valiosa, proporciona estructuras de datos adaptables con potentes herramientas para la indexación, selección y manipulación de datos, lo que evita la necesidad de métodos de programación complejos. Puedes convertir fácilmente archivos CSV, Excel, SPSS (Paquete Estadístico para las Ciencias Sociales) y bases de datos SQL en DataFrames. Pandas es muy fácil de usar gracias a su sintaxis clara y concisa. Con esta librería, puedes cargar, manipular y analizar datos tabulares en cuestión de minutos, lo que la hace ideal para el análisis de datos a gran escala (AltexSoft Editorial Team, 2024).

### Librería Matplotlib
Matplotib es una poderosa librería de visualización de Python. Esta librería nos provee funciones en Python para crear gráficas enriquecidas que se adaptan a todo tipo de datasets y permite una personalización muy profunda, dándote el completo control de las propiedades de tus gráficas.

Matplotlib ofrece una interfaz sencilla, especialmente a través de su módulo pyplot, que permite crear gráficos de forma similar a MATLAB, facilitando su aprendizaje para principiantes. Matplotlibes una completa biblioteca para crear visualizaciones estáticas, animadas e interactivas en
Python. Matplotlib simplifica lo sencillo y hace posible lo complejo.
* Crea gráficos con calidad de publicación.
* Crea figuras interactivas que puedan hacer zoom, desplazarse y actualizarse.
* Personaliza el estilo visual y el diseño.
 Exportar a muchos formatos de archivo.
 Integración en JupyterLab e interfaces gráficas de usuario.
 Utilice una amplia gama de paquetes de terceros basados en Matplotlib
(Wikipedia, s.f. c).

### SQLite
SQLite es una biblioteca escrita en C que implementa un motor de base de datos SQL pequeño, rápido, autónomo de alta fiabilidad y con todas las funciones . SQLite es el motor de base de datos más utilizado en el mundo. Está integrado en todos los teléfonos móviles y la mayoría de los ordenadores, y viene incluido en innumerables aplicaciones de uso diario.

### GitHub
GitHub es una plataforma utilizada para almacenar y versionar proyectos de software. En este proyecto se utilizó para alojar el notebook, datasets, base de datos y documentación.

## 3.- Descripción del dataset usado
Se utilizo dos dataset:
*  Dataset CSV

El primer dataset corresponde al archivo Teen_Mental_Health_Dataset.csv, el cual contiene información relacionada con la salud mental de adolescentes. Entre las variables presentes se encuentran edad, género, nivel de estrés y otros indicadores asociados al bienestar emocional.

* Dataset SQLite

El segundo dataset corresponde a la base de datos mental_health.sqlite, específicamente a la tabla Answer, la cual contiene información de respuestas de encuestas sobre salud mental. Las columnas utilizadas fueron:

## 4.- Descripción de los pasos realizados en el proyecto 
Para el desarrollo del trabajo final se realizaron las siguientes actividades:

* Importación de librerías necesarias como Pandas, Matplotlib y SQLite.
* Se debe crear los archivos tanto .csv y .sqlite
* Carga del dataset CSV utilizando la función read_csv().
* Conexión a la base de datos SQLite mediante sqlite.connect().
* Lectura de información desde la tabla Answer utilizando consultas SQL.
* Exploración de los datos mediante funciones como head(), info() y describe().
* Limpieza de datos eliminando registros nulos.
* Integración de ambos datasets utilizando la función merge() de Pandas.
* Generación de visualizaciones estadísticas con Matplotlib.
* Exportación del dataset final procesado.
* Organización y subida de archivos al repositorio GitHub.

### 4.1.- Descripción de las visualizaciones generadas
* Gráfico de barras:
Las visualizaciones generadas permitieron representar gráficamente información relevante obtenida tanto del dataset CSV como de la base de datos SQLite. Se elaboró un gráfico de barras para representar la cantidad de respuestas registradas por encuesta dentro de la base de datos SQLite y otro gráfico de barras para mostrar la cantidad de estudiantes según su nivel de estrés, facilitando así la interpretación de los datos obtenidos.

* Gráfico circular:
Se elaboró dos gráficos circulares para mostrar el porcentaje de respuestas registradas por encuesta (SurveyID) dentro de la base de datos SQLite y el otro gráfico circular relacionado con la distribución de los niveles de estrés de los estudiantes, permitiendo observar de forma clara la proporción de cada categoría presente en el dataset analizado.

## 5.- Conclusiones
El uso de la herramienta de Python permitió procesar información proveniente de diferentes fuentes de datos, incluyendo archivos CSV y bases de datos SQLite.

La librería Pandas facilitó la manipulación, limpieza e integración de los datasets, mientras que Matplotlib permitió representar visualmente la información obtenida mediante diferentes tipos de gráficos.

Además, el uso de Google Colab simplificó el desarrollo del proyecto al permitir trabajar en un entorno en la nube sin necesidad de instalaciones adicionales. 

## 6.- Bibliografía
* Matplotlib. (2025). Matplotlib Documentation. https://matplotlib.org/
* Pandas. (2025). Pandas Documentation. https://pandas.pydata.org/
* SQLite. (2025). SQLite Documentation. https://www.sqlite.org/
* Google. (s. f.). Google Colaboratory. https://colab.research.google.com/