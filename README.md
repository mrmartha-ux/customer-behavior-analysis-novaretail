# customer-behavior-analysis-novaretail
Data analysis project identifying behavioral factors associated with customer revenue in an e-commerce platform.
Este proyecto analiza el comportamiento de clientes en una plataforma de comercio electrónico (NovaRetail+) con el objetivo de identificar los factores asociados con el ingreso anual generado.

El análisis es de tipo exploratorio y correlacional, por lo que busca encontrar patrones y generar insights de negocio, sin establecer relaciones de causalidad.
Objetivo

Responder la siguiente pregunta de negocio:

¿Qué factores del comportamiento del cliente están más fuertemente asociados con el ingreso anual?
Dataset
Registros: 15,000 clientes
Variables: 12 columnas, incluyendo:
Demográficas (edad, nivel de ingreso)
Comportamiento (visitas, compras)
Marketing (gasto en publicidad)
Estado del cliente (premium, abandono)
Variable objetivo: ingreso_anual
Herramientas utilizadas
Python
Pandas
NumPy
Seaborn
Matplotlib
Metodología
1. Exploración de datos (EDA)
Validación de datos
Análisis de variables numéricas, categóricas y binarias
Revisión de distribuciones
2. Visualización
Heatmap de correlación
Scatterplots para relaciones clave
3. Análisis estadístico

Se utilizaron diferentes coeficientes según el tipo de variables:

Pearson → variables numéricas
Spearman → relaciones no lineales
Punto biserial → variables binarias vs numéricas
V de Cramér → variables categóricas
Hallazgos principales
Las compras son el principal impulsor del ingreso
Correlación: 0.97
Relación muy fuerte entre número de compras e ingreso anual
Las visitas no garantizan ingresos
Correlación: 0.34
Más visitas no implican necesariamente más ingresos
La publicidad impulsa visitas, no ingresos directos
Publicidad vs visitas: 0.58
Publicidad vs ingreso: 0.20
El plan premium tiene impacto limitado
Correlación: 0.09
Relación débil con el ingreso
xiste relación entre región y tipo de dispositivo
V de Cramér: 0.50
Asociación moderada entre ambas variables
Insights de negocio
El ingreso está principalmente impulsado por la frecuencia de compra
Es clave mejorar la conversión de visitas a compras
La publicidad debe enfocarse en calidad de usuarios, no solo volumen
Existe oportunidad de mejorar el valor del plan premium
Se pueden diseñar estrategias diferenciadas por región y dispositivo
Limitaciones
La correlación no implica causalidad
El análisis se basa principalmente en relaciones lineales
No se consideran variables externas relevantes (preferencias, contexto, etc.)
Próximos pasos
Segmentación de clientes
Análisis de conversión
Modelos predictivos
Análisis de retención y abandono
Autor: Martha Miranda 
Nutrióloga & Data Analyst en formación
