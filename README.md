#  Análisis de Datos: Actividad de vuelos y fidelización de Clientes de Aerolínea

Este proyecto corresponde a la **Evaluación Final del Módulo 3**. El objetivo es analizar el comportamiento de los clientes de una aerolínea utilizando técnicas de limpieza, unión de datos y análisis estadístico descriptivo.

## Objetivos del Proyecto
1.  **Exploración y Unión de Datos:** Consolidar información de vuelos y actividad de clientes en un único conjunto de datos coherente.
2.  **Limpieza de Datos:** Identificar y tratar valores nulos, duplicados y errores de consistencia.
3.  **Análisis Comparativo:** Evaluar cómo influyen variables demográficas (como el nivel educativo) en la reserva de vuelos.

Librerías y tecnologías utilizadas
* **Pandas:** Manipulación de DataFrames y agregaciones complejas.
* **Seaborn / Matplotlib:** Visualización de distribuciones y patrones.
* **Jupyter Notebooks:** Entorno de análisis interactivo.

## Fases del Análisis

### 1. Preparación y Carga
* Carga de archivos `Customer Flight Activity.csv` y `Customer Loyalty History.csv`.
* Unión de tablas

### 2. Limpieza de Datos
* Gestión de nulos en la columna `Salary` (identificando patrones por nivel educativo).
* Tratamiento de duplicados y optimización de tipos de datos.

### 3. Análisis Descriptivo (Enfoque: Educación)
Uno de los puntos clave fue analizar si la educación afectaba la frecuencia de viajes. 


## Visualizaciones Destacadas
El análisis incluye:
* **Histogramas** para observar la alta concentración de ceros en reservas mensuales.
* **Boxplots** para identificar valores atípicos (clientes de alta frecuencia).
* **Gráficos de Barras** para comparar la suma total de vuelos frente al promedio individual.

## Estructura del Repositorio
* `MOD.3_Evaluacion.SHF.ipynb`
* `README
