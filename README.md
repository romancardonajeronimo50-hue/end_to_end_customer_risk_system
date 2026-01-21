# end_to_end_customer_risk_system

## Autor
**Jeronimo Roman Cardona**  
Analista de Datos Junior  
Interés en Inteligencia Artificial y Ciberseguridad  

---

## Descripción General

**end_to_end_customer_risk_system** es un proyecto que implementa un pipeline
end-to-end para el análisis y modelado de riesgo de clientes utilizando
datos de viajes a gran escala.

El sistema cubre todo el ciclo analítico moderno, desde la ingesta de datos
crudos hasta la evaluación del impacto de negocio y la explicabilidad del
modelo, siguiendo buenas prácticas de Data Science, Big Data y
Machine Learning.

El proyecto está diseñado para ser **reproducible**, **escalable** y
orientado a la **toma de decisiones empresariales**.

---

## Objetivo del Proyecto

El objetivo principal es construir un sistema analítico que permita
transformar grandes volúmenes de datos en información accionable
para el negocio.

En particular, el proyecto busca:

- Identificar patrones de comportamiento asociados a riesgo
- Entrenar modelos de Inteligencia Artificial aplicables a negocio
- Reducir decisiones basadas en intuición
- Servir como base para un producto analítico en expansión

---

## Datos y Volumen

Los datos utilizados corresponden a registros de viajes almacenados
en formato **Parquet**, con millones de observaciones.

El volumen del dataset se valida directamente desde el entorno de trabajo,
tanto en tamaño en disco como en número exacto de registros procesados,
garantizando trazabilidad y control del pipeline.

El dataset incluye variables:

- Temporales
- Numéricas
- Categóricas

Esto permite analizar comportamiento, costos y patrones operativos
a gran escala.

---

## Estructura del Proyecto

La estructura del proyecto está organizada de forma modular y clara,
facilitando mantenimiento, escalabilidad y reutilización.

### Data

**Data/raw**  
Contiene los datos originales sin transformación.  
Estos archivos representan el punto de partida del pipeline y **no deben
ser modificados**.

Ejemplo:
- `yellow_tripdata_2025-01.parquet`

**Data/processed**  
Contiene los datos limpios y enriquecidos tras validaciones, limpieza
y feature engineering.

Incluye variables derivadas como:
- Duración del viaje
- Métricas de costo
- Indicadores de riesgo

Ejemplo:
- `trips_features_2025-01.parquet`

---

## Notebooks

La carpeta **Notebooks** contiene el pipeline analítico dividido en etapas
secuenciales:

- **01_data_ingestion.ipynb**  
  Carga de datos, validación de estructura, tipos y volumen.

- **02_big_data_eda.ipynb**  
  Análisis exploratorio sobre grandes volúmenes de datos,
  detección de outliers y problemas de calidad.

- **03_feature_engineering.ipynb**  
  Construcción de variables analíticas y métricas de riesgo.

- **04_modeling_ml.ipynb**  
  Entrenamiento de modelos de Machine Learning.

- **05_evaluation_business_impact.ipynb**  
  Evaluación de resultados desde la perspectiva de negocio.

- **06_model_explainability.ipynb**  
  Análisis de explicabilidad y contribución de variables.

Adicionalmente, `test_sklearn.py` se utiliza para pruebas técnicas
y validación del entorno de modelado.

---

## Pipeline Analítico

El flujo de trabajo sigue una lógica clara y profesional:

1. Ingesta de datos crudos
2. Validación de calidad y volumen
3. Análisis exploratorio
4. Feature engineering
5. Entrenamiento de modelos
6. Evaluación técnica y de negocio
7. Explicabilidad del modelo

Se utilizan la mayoría de enfoques estándar de modelado,
excluyendo técnicas de selección múltiple y escenarios
donde ninguna opción aporta valor analítico.

El enfoque prioriza modelos **estables**, **interpretables**
y **aplicables a negocio**.

---

## Herramientas y Tecnologías

- Python  
- Pandas y NumPy para manipulación de datos  
- Scikit-learn para Machine Learning  
- Jupyter Notebook y VS Code  
- Git y GitHub para control de versiones  
- Formato Parquet para datos a gran escala  

---

## Enfoque de Negocio

Este proyecto está concebido como la base de un sistema
aplicable en entornos empresariales.

Permite:

- Identificar clientes con patrones de riesgo
- Optimizar decisiones operativas
- Reducir costos asociados a comportamientos anómalos
- Servir como base para productos basados en IA

---

## Trabajo Futuro

- Optimización y comparación de modelos
- Incorporación de nuevos períodos de datos
- Integración en pipelines productivos
- Desarrollo de dashboards ejecutivos
- Escalamiento como producto de negocio basado en IA
