# 📉 Telecom X - Análisis de Evasión de Clientes (Churn)

![Python](https://img.shields.io/badge/Python-3.x-blue?style=flat&logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data_Manipulation-150458?style=flat&logo=pandas)
![Seaborn](https://img.shields.io/badge/Seaborn-Data_Visualization-4C72B0?style=flat)
![Google Colab](https://img.shields.io/badge/Google_Colab-Notebook-F9AB00?style=flat&logo=googlecolab)

## 📖 Descripción del Proyecto
Este proyecto es un análisis de datos enfocado en comprender y reducir la alta tasa de cancelación de servicios (Churn) en "Telecom X". A través de un pipeline completo de datos, se procesó información de los clientes para extraer insights valiosos que permitan al equipo de Data Science avanzar en modelos predictivos y diseñar estrategias de retención efectivas.

## 🚀 Tecnologías Utilizadas
* **Lenguaje:** Python
* **Manipulación y Limpieza (ETL):** Pandas, NumPy
* **Visualización (EDA):** Matplotlib, Seaborn
* **Entorno de Desarrollo:** Google Colab / Jupyter Notebook

## ⚙️ Estructura del Análisis
El notebook está dividido en las siguientes etapas clave:
1. **Extracción:** Consumo de datos en formato JSON nativo desde una API externa.
2. **Transformación:** Desanidamiento de estructuras complejas, tratamiento de valores nulos y estandarización de texto (Feature Engineering).
3. **Análisis Exploratorio (EDA):** Visualizaciones estratégicas cruzando variables categóricas y numéricas contra la variable objetivo (`Churn`).
4. **Conclusiones:** Reporte final con hallazgos de negocio y recomendaciones accionables.

## 🛠️ Cómo ejecutar el proyecto
Dado que el proyecto fue desarrollado y optimizado para la nube, la forma más sencilla de visualizarlo y ejecutarlo es:
1. Clonar este repositorio
2. Subir el archivo `.ipynb` a [Google Colab](https://colab.research.google.com/).
3. Ejecutar las celdas secuencialmente. El notebook ya está configurado para consumir los datos directamente desde la API sin necesidad de descargas locales previas.

## 💡 Insights Principales
* La falta de contratos a largo plazo (*Month-to-month*) es el factor de riesgo número uno de abandono.
* El mayor volumen de evasión ocurre durante la fase temprana (primeros meses de servicio).
* Existe una alta fricción asociada con los métodos de pago manuales (cheques electrónicos).

## ✒️ Autor
* **Eduard Mauricio Atehortua** - *Estudiante ALura* 
