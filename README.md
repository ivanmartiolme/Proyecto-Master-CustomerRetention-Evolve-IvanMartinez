# Customer Retention ML

## Descripción del proyecto

Este proyecto analiza el comportamiento de compra de clientes a partir de un dataset de ventas online, con el objetivo de identificar patrones relacionados con la retención de clientes y la probabilidad de recompra.

Objetivos principales:

- Explorar el comportamiento de compra de los clientes.
- Identificar segmentos de clientes de alto valor.
- Detectar patrones relacionados con la retención.
- Construir una base para futuros modelos predictivos de machine learning.

---

## Dataset

**Fuente:** Dataset transaccional de ventas online (*Online Retail Dataset*)

Contiene información sobre:

- Transacciones de clientes
- Productos comprados
- Fechas de compra
- Cantidades
- Precios
- Identificadores de cliente
- Países

---

## Estructura del proyecto

```bash
PROYECTO_ML_MARTINEZ_IVAN/
├── customer_retention_analysis.ipynb
├── Modelo de Fidelización y Recompra.pptx
├── online_retail_ll.xlsx
├── requirements.txt
└── README.md
```

---

## Análisis Exploratorio de Datos (EDA)

Principales análisis realizados:

### 1. Limpieza de datos

Se realizaron tareas de preparación y depuración del dataset:

- Tratamiento de valores nulos
- Eliminación de registros duplicados
- Filtrado de transacciones inválidas

---

### 2. Análisis del comportamiento de compra

Se analizaron distintos indicadores relacionados con el consumo:

- Frecuencia de compra
- Tamaño medio de la cesta
- Contribución al ingreso total

---

### 3. Análisis tipo RFM (Recency, Frequency, Monetary)

Se estudió el comportamiento del cliente mediante tres dimensiones clave:

- **Recency:** tiempo desde la última compra
- **Frequency:** frecuencia de compra
- **Monetary:** gasto total realizado

Este enfoque permite identificar clientes fieles, clientes potencialmente perdidos y segmentos estratégicos.

---

### 4. Insights sobre retención de clientes

Preguntas clave exploradas:

- ¿Qué clientes tienen mayor probabilidad de volver a comprar?
- ¿Quiénes son los clientes más valiosos?
- ¿Qué segmentos presentan riesgo de abandono?

---

## Tecnologías utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Scikit-learn

---

## Aprendizajes adquiridos

Este proyecto me ha permitido practicar y consolidar conocimientos en:

- Limpieza y preparación de datos
- Análisis exploratorio de datos (EDA)
- Análisis del comportamiento de clientes
- Ingeniería de variables (*feature engineering*)
- Extracción de insights de negocio

---

## Próximas mejoras

Posibles ampliaciones futuras del proyecto:

- Entrenar un modelo predictivo de churn o recompra
- Realizar segmentación de clientes mediante clustering
- Construir un sistema de recomendación
- Crear un dashboard interactivo en Power BI