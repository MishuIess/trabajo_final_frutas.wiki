# Genera una aplicación de Inteligencia Artificial que use librerías de software libre a través de herramientas colaborativas.

## 1.- Introducción

En el presente trabajo final se utilizó la herramienta de ciencia de datos Python, enfocándose en realizar un análisis y visualización de datos. Para el desarrollo de las actividades se trabajó con dos fuentes de información: un dataset en formato CSV relacionado con frutas y una base de datos SQLite que contiene información de las frutas preferidas o favoritas.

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
Se creó dos dataset:
*  Dataset CSV

El primer dataset corresponde al archivo frutas_5000_datos.csv, el cual contiene información relacionada con frutas. Entre las variables presentes se encuentran ID, Fruta, Cantidad, Precio y Fecha.

* Dataset SQLite

El segundo dataset corresponde a la base de datos personas_frutas.sqlite, específicamente posee: SurveyID, Nombre, Edad, Ciudad, Fruta Favorita y Consumo Semanal. 

## 4.- Descripción de los pasos realizados en el proyecto 
Para el desarrollo del trabajo final se realizaron las siguientes actividades:

* Importación de librerías necesarias como Pandas, Matplotlib y SQLite.
* Se debe crear los archivos tanto .csv y .sqlite
* Carga del dataset CSV utilizando la función read_csv().
* Conexión a la base de datos SQLite mediante sqlite3.connect().
* Lectura de información utilizando consultas SQL.
* Integración de ambos datasets utilizando la función merge() de Pandas.
* Generación de visualizaciones estadísticas con Matplotlib.
* Exportación del dataset final procesado.
* Organización y subida de archivos al repositorio GitHub.

### 4.1.- Descripción de las visualizaciones generadas

* Gráfico de barras:
El gráfico de barras permite visualizar la cantidad de personas que prefieren cada tipo de fruta. Esta visualización facilita comparar rápidamente cuál es la fruta más consumida dentro del dataset.
<img width="500" height="500" alt="cant_frut" src="https://github.com/user-attachments/assets/d951c9ad-03f3-467f-bee5-3c021737b675" />

* Gráfico circular:
Representa el porcentaje de participación de cada fruta favorita respecto al total de personas registradas. Ayuda a identificar de manera visual la distribución del consumo de frutas.
<img width="500" height="500" alt="porcent_frut" src="https://github.com/user-attachments/assets/99afde8a-4868-4963-9a98-dce3507f314e" />

* Gráfico con Bokeh
<img width="607" height="378" alt="bokehF" src="https://github.com/user-attachments/assets/994ac900-80fd-4f3c-9160-6692b55fb84d" />

* Gráfico con Pygwalker
<img width="1005" height="643" alt="pygwalkerF" src="https://github.com/user-attachments/assets/293bee72-334a-4fd2-a33a-18686abed93d" />

## 5.- Conclusiones
El uso de la herramienta de Python permitió procesar información proveniente de diferentes fuentes de datos, incluyendo archivos CSV y bases de datos SQLite.

La librería Pandas facilitó la manipulación, limpieza e integración de los datasets, mientras que Matplotlib permitió representar visualmente la información obtenida mediante diferentes tipos de gráficos.

Además, el uso de Google Colab simplificó el desarrollo del proyecto al permitir trabajar en un entorno en la nube sin necesidad de instalaciones adicionales. 

## 6.- Bibliografía
* Matplotlib. (2025). Matplotlib Documentation. https://matplotlib.org/
* Pandas. (2025). Pandas Documentation. https://pandas.pydata.org/
* SQLite. (2025). SQLite Documentation. https://www.sqlite.org/
* Google. (s. f.). Google Colaboratory. https://colab.research.google.com/