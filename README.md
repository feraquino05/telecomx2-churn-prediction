📊 Predicción de Cancelación de Clientes (Customer Churn Prediction)

Proyecto de Machine Learning enfocado en identificar los factores que influyen en la cancelación de clientes (churn) y desarrollar modelos predictivos capaces de anticiparla.

El análisis incluye limpieza de datos, preparación, entrenamiento de modelos, evaluación y análisis de variables relevantes, con el objetivo de proponer estrategias de retención de clientes basadas en datos.

🎯 Objetivo del Proyecto

El objetivo principal es predecir qué clientes tienen mayor probabilidad de cancelar un servicio, analizando diferentes variables relacionadas con el comportamiento y características de los clientes.

Esto permite a las empresas:

Identificar clientes en riesgo de cancelación

Comprender los factores que influyen en el churn

Diseñar estrategias de retención más efectivas

🧠 Modelos de Machine Learning Utilizados

Se implementaron y evaluaron los siguientes modelos:

Modelo	Descripción
Regresión Logística	Modelo lineal que permite interpretar el impacto de cada variable en la probabilidad de cancelación
K-Nearest Neighbors (KNN)	Clasificación basada en similitud entre clientes
Random Forest	Conjunto de árboles de decisión que mejora la precisión y reduce el overfitting
Support Vector Machine (SVM)	Encuentra la mejor frontera de decisión entre clientes que cancelan y los que no
🧹 Preparación de Datos

Antes del entrenamiento se realizaron varios pasos de preprocesamiento:

Limpieza de datos

Eliminación de columnas irrelevantes (ej: identificadores únicos)

Corrección de valores faltantes

Conversión de tipos de datos

Transformación de variables

Codificación One-Hot para variables categóricas

Escalado de variables usando StandardScaler

División del dataset

Los datos se dividieron en:

80% entrenamiento

20% prueba

Esto permite evaluar el desempeño del modelo en datos no vistos.

📏 Métricas de Evaluación

Para evaluar el rendimiento de los modelos se utilizaron las siguientes métricas:

Accuracy (Exactitud)

Precision

Recall

F1-score

Matriz de Confusión

Estas métricas permiten entender no solo cuántas predicciones son correctas, sino qué tan bien el modelo detecta clientes que realmente cancelarán.

📊 Análisis de Variables Importantes

Se analizaron las variables más influyentes en cada modelo:

Regresión Logística

Se analizaron los coeficientes del modelo, que muestran qué variables aumentan o reducen la probabilidad de cancelación.

KNN

El modelo clasifica clientes según similitud con sus vecinos más cercanos, por lo que las variables que más influyen en la distancia entre clientes tienen mayor impacto.

Random Forest

Se utilizó feature importance, que mide qué variables reducen más la impureza en los árboles.

SVM

Se analizaron los coeficientes del hiperplano de decisión, que indican qué variables influyen en la separación entre clases.

🔍 Factores Clave que Influyen en la Cancelación

El análisis identificó algunos factores importantes asociados al churn, como:

Tipo de contrato

Antigüedad del cliente

Costo mensual del servicio

Método de pago

Servicios adicionales contratados

Clientes con contratos mensuales, menor antigüedad y costos más altos mostraron mayor probabilidad de cancelar.

💡 Estrategias de Retención Basadas en los Resultados

A partir del análisis se proponen las siguientes estrategias:

📉 Incentivar contratos de largo plazo

Ofrecer descuentos o beneficios por contratos anuales o bianuales.

🎁 Programas de fidelización

Premiar a clientes con mayor antigüedad mediante beneficios exclusivos.

📞 Atención proactiva

Contactar clientes con alto riesgo de cancelación antes de que abandonen el servicio.

💳 Optimización de métodos de pago

Ofrecer métodos de pago automáticos o incentivos por pagos recurrentes.

📦 Mejora de paquetes de servicio

Diseñar planes más atractivos combinando servicios adicionales.

📂 Estructura del Proyecto
Customer-Churn-Prediction
│
├── data
│   └── dataset.csv
│
├── notebooks
│   └── churn_analysis.ipynb
│
├── models
│   └── trained_models
│
├── README.md
⚙️ Tecnologías Utilizadas

Python

Pandas

NumPy

Scikit-learn

Matplotlib

Seaborn

Google Colab

🚀 Cómo Ejecutar el Proyecto

1️⃣ Clonar el repositorio

git clone https://github.com/feraquino05/telecomx2-churn-prediction.git

2️⃣ Entrar al proyecto

cd telecomx2-churn-prediction

3️⃣ Ejecutar el notebook

Abrir el archivo en Google Colab o Jupyter Notebook:

churn_analysis.ipynb
📈 Resultados

Los modelos permitieron identificar patrones claros de cancelación y ofrecer una base sólida para implementar estrategias de retención basadas en datos.

Este tipo de análisis permite a las empresas reducir la pérdida de clientes y aumentar el valor del ciclo de vida del cliente (CLV).

👨‍💻 Autor

Proyecto desarrollado por Fernando Aquino
Como parte de prácticas y aprendizaje en Machine Learning y análisis de datos.
