# TelecomX LATAM - Análisis de Evasión de Clientes (Churn)

## Descripción

Proyecto de análisis de datos enfocado en la evasión de clientes (*churn*) de la empresa ficticia TelecomX. Se sigue un enfoque ETL (Extracción, Transformación y Carga) junto con un Análisis Exploratorio de Datos (EDA) para identificar patrones y variables clave que influyen en la decisión de los clientes de abandonar el servicio.

Este trabajo fue desarrollado como parte del programa **Alura ONE - Data Science LATAM**.

## Objetivos

- Extraer datos de clientes desde una fuente JSON con estructura anidada.
- Transformar y limpiar el dataset para obtener una tabla estructurada y lista para análisis.
- Realizar un análisis exploratorio para identificar las variables más asociadas al *churn*.
- Generar conclusiones y recomendaciones estratégicas basadas en los hallazgos.

## Tecnologías Utilizadas

- **Python 3**
- **Pandas** – manipulación y limpieza de datos
- **NumPy** – operaciones numéricas
- **Matplotlib** – visualización de datos
- **Seaborn** – visualización estadística avanzada (heatmap de correlación)
- **Google Colab** – entorno de ejecución

## Estructura del Proyecto

```
proyecto telecom/
├── TelecomX_LATAM.ipynb   # Notebook principal con el análisis completo
└── README.md              # Este archivo
```

## Proceso ETL

### Extracción
- Carga de datos desde una URL pública en formato JSON utilizando `pd.read_json()`.
- Aplanamiento de columnas anidadas (`customer`, `phone`, `internet`, `account`) mediante `pd.json_normalize()`.
- Concatenación de los DataFrames resultantes en un único dataset.

### Transformación
- Conversión de `account_Charges.Total` a tipo numérico con manejo de errores (`pd.to_numeric()`).
- Filtrado para conservar solo registros con valores válidos de Churn (`Yes`/`No`).
- Creación de columna numérica `Churn_num` (1 = abandonó, 0 = se quedó).
- Estandarización de texto a minúsculas.
- Reemplazo de "no internet service" y "no phone service" por "no".
- Imputación de valores nulos en cargos totales con la media.
- Eliminación de filas duplicadas.
- Cálculo de cargos diarios (`Cuentas_Diarias`).
- Conversión de variables binarias (Sí/No) a formato numérico (1/0).
- Renombramiento de columnas al español para mayor claridad.

### Carga
- El dataset limpio queda disponible en memoria para su análisis exploratorio.

## Análisis Exploratorio (EDA)

- **Estadísticas descriptivas** de variables numéricas y categóricas.
- **Distribución de Churn**: gráficos de barras y pastel mostrando la proporción de clientes que abandonaron vs. los que permanecieron.
- **Análisis por variables categóricas**: tasas de evasión por tipo de contrato, método de pago y servicio de internet.
- **Análisis por variables binarias**: distribución de servicios como pareja, dependientes, servicio telefónico, seguridad en línea, soporte técnico y factura en línea.
- **Matriz de correlación**: heatmap para identificar relaciones entre variables numéricas.
- **Histogramas**: distribución de cargos mensuales, cargos totales y antigüedad.
- **Diagramas de caja (boxplots)**: comparación de cargos mensuales y antigüedad entre clientes que abandonaron y los que no.

## Hallazgos Principales

1. **Tipo de contrato**: los clientes con contratos mensuales presentan una tasa de evasión significativamente mayor que aquellos con contratos anuales o bianuales.
2. **Método de pago**: el cheque electrónico está asociado a una mayor tasa de abandono.
3. **Servicio de internet**: los clientes con fibra óptica muestran mayor tendencia a abandonar en comparación con los de DSL.
4. **Antigüedad**: los clientes más nuevos (menor cantidad de meses) tienen mayor probabilidad de evasión.
5. **Cargos mensuales**: los clientes que abandonan tienden a tener cargos mensuales más altos.
6. **Servicios adicionales**: la falta de servicios como seguridad en línea y soporte técnico se correlaciona con mayor churn.

## Cómo Ejecutar

1. Abrir el archivo `TelecomX_LATAM.ipynb` en [Google Colab](https://colab.research.google.com/) o Jupyter Notebook.
2. Ejecutar todas las celdas en orden secuencial.
3. Los datos se cargan automáticamente desde la URL configurada en el notebook.

## Autor

Trabajo realizado como parte del Challenge 2 del programa Alura ONE - Data Science LATAM.
