📊 Telecom X – Predicción de Cancelación de Clientes (Churn)
📌 Descripción del Proyecto

La cancelación de clientes (Churn) es uno de los principales desafíos para las empresas de telecomunicaciones, ya que la pérdida de clientes impacta directamente en los ingresos y en los costos de adquisición de nuevos usuarios.

El objetivo de este proyecto es analizar el comportamiento de los clientes y desarrollar modelos predictivos capaces de anticipar qué usuarios tienen mayor probabilidad de cancelar el servicio.

Para lograrlo se realizó un proceso completo de análisis de datos y machine learning, incluyendo:

limpieza y tratamiento de datos

análisis exploratorio

construcción de modelos predictivos

evaluación de desempeño

interpretación de variables relevantes

generación de insights estratégicos

🎯 Objetivos

Analizar los factores asociados con la cancelación de clientes.

Construir modelos de Machine Learning para predecir churn.

Identificar las variables más influyentes en la cancelación.

Proponer estrategias de retención basadas en los resultados obtenidos.

🗂 Estructura del Proyecto
Telecom-Churn-Analysis/
│
├── data/
│   └── telecom_churn_clean.csv
│
├── notebooks/
│   └── churn_analysis.ipynb
│
├── README.md
📊 Dataset

El dataset contiene información sobre clientes de una empresa de telecomunicaciones, incluyendo:

características demográficas

servicios contratados

tipo de contrato

método de pago

cargos mensuales y totales

variable objetivo: Churn (cancelación)

Número aproximado de registros:

7043 clientes

🔧 Tecnologías Utilizadas

El proyecto fue desarrollado utilizando Python y las siguientes librerías:

Pandas → manipulación de datos

NumPy → operaciones numéricas

Matplotlib / Seaborn → visualización de datos

Scikit-learn → modelos de Machine Learning

🧹 Limpieza y Preparación de Datos

Durante esta etapa se realizaron las siguientes tareas:

Identificación y tratamiento de valores faltantes

Conversión de variables categóricas a formato numérico mediante One-Hot Encoding

Eliminación de variables irrelevantes (como identificadores de cliente)

Creación de nuevas variables derivadas para mejorar el análisis

Además, se verificó la consistencia de los datos para asegurar su calidad antes del modelado.

📈 Análisis Exploratorio de Datos

El análisis exploratorio permitió identificar patrones relevantes en el comportamiento de los clientes.

Se analizaron variables como:

género

tipo de contrato

método de pago

tiempo de permanencia (Tenure)

cargos mensuales y totales

Algunos hallazgos importantes incluyen:

Los clientes con contratos mensuales (Month-to-month) presentan mayor probabilidad de cancelar.

Los clientes con menor tiempo de permanencia tienden a abandonar el servicio con mayor frecuencia.

Los cargos mensuales más altos se asocian con mayores tasas de churn.

🤖 Modelos de Machine Learning

Se desarrollaron dos modelos predictivos para estimar la probabilidad de cancelación.

1️⃣ Regresión Logística

Modelo lineal que permite interpretar fácilmente la influencia de cada variable mediante sus coeficientes.

Debido a su sensibilidad a la escala de los datos, se aplicó normalización mediante StandardScaler.

2️⃣ Random Forest

Modelo basado en árboles de decisión, capaz de capturar relaciones no lineales entre variables.

Este modelo no requiere normalización y permite analizar la importancia relativa de cada variable en la predicción.

📊 Evaluación de Modelos

Los modelos fueron evaluados utilizando las siguientes métricas:

Accuracy

Precision

Recall

F1-score

Matriz de confusión

Estas métricas permiten analizar el desempeño del modelo en la identificación de clientes con riesgo de cancelación.

En general, el modelo Random Forest mostró un mejor desempeño, debido a su capacidad para capturar relaciones más complejas en los datos.

🔍 Variables Más Importantes

El análisis de importancia de variables identificó los principales factores asociados con la cancelación:

Tipo de contrato (Month-to-month)

Tiempo de permanencia del cliente

Cargos mensuales

Servicios contratados

Método de pago

Estas variables tienen una influencia significativa en la probabilidad de churn.

💡 Estrategias de Retención Propuestas

Con base en los resultados del análisis, se proponen las siguientes estrategias:

Incentivar contratos de largo plazo

Ofrecer beneficios a clientes que cambien de contratos mensuales a contratos anuales.

Programas de retención para clientes nuevos

Los primeros meses son críticos para la permanencia, por lo que se recomienda implementar incentivos o seguimiento personalizado.

Optimización de precios

Diseñar paquetes de servicios que aumenten el valor percibido para clientes con cargos mensuales elevados.

Cross-selling de servicios

Promover servicios adicionales puede aumentar la retención de clientes.

📌 Conclusión

Este proyecto demuestra cómo el análisis de datos y los modelos de machine learning pueden ayudar a identificar clientes con alto riesgo de cancelación y generar insights accionables para mejorar la retención.

La combinación de análisis exploratorio, modelado predictivo e interpretación de variables permite transformar datos en decisiones estratégicas para el negocio.
