Estructura del proyecto

El análisis se divide en seis etapas principales:

1. Limpieza y calidad de datos (Python)

Se realizó un proceso de preparación de los datos para garantizar su consistencia y confiabilidad.

Actividades:

Exploración de datasets.

Identificación y eliminación de registros duplicados.

Tratamiento de valores nulos.

Conversión de variables a formatos adecuados.

Validación de información numérica y categórica.

Exportación de archivos limpios para análisis posterior.

2. Análisis de rentabilidad del negocio (Python)

Se calcularon indicadores financieros y comerciales para evaluar el desempeño del negocio.

KPIs:

Revenue total.

Costos totales.

Inversión en marketing.

Profit.

Ticket promedio por orden.

Cantidad promedio de productos por orden.

Productos más vendidos.

Inversión en marketing por canal.

3. Funnel de conversión (SQL)

Se analizaron los eventos de comportamiento de los usuarios dentro de la plataforma para identificar oportunidades de mejora en el proceso de compra.

Etapas analizadas:

First Visit.

Add to Cart.

Select Item.

Begin Checkout.

Add Payment Info.

Purchase.

Se utilizaron consultas SQL para:

Calcular usuarios únicos por evento.

Medir tasas de conversión entre etapas.

Identificar pérdidas de usuarios.

Calcular la conversión total del funnel.

4. Retención de usuarios por cohortes (SQL)

Se realizó un análisis de retención para comprender el comportamiento de los usuarios después de su registro.

Actividades:

Identificación de cohortes por mes de registro.

Análisis de usuarios activos.

Cálculo de retención semanal.

Comparación de porcentajes de retención entre cohortes.

Se utilizaron funciones SQL como:

DATE_TRUNC

COUNT DISTINCT

CASE WHEN

JOIN

ROUND

5. Experimento A/B y análisis estadístico (Python)

Se evaluó si una modificación en la interfaz del proceso de checkout generaba un cambio significativo en la tasa de conversión.

Metodología:

Definición de hipótesis nula y alternativa.

Construcción de una tabla de contingencia.

Aplicación de la prueba Chi-cuadrado.

Interpretación del valor p.

Evaluación de significancia estadística con un nivel de confianza del 95%.

Resultado:

Se obtuvo un valor p de 0.432, superior al nivel de significancia de 0.05.

Por lo tanto, no se encontró evidencia estadísticamente significativa para afirmar que la variante de tratamiento generara una diferencia en la conversión respecto al grupo de control.

6. Visualización y comunicación de resultados (BI)

Se contempla la construcción de dashboards para presentar los principales indicadores del negocio.

Propuesta de visualización:

Dashboard ejecutivo

Revenue total.

Profit.

Inversión en marketing.

Ticket promedio.

Evolución mensual de ingresos.

Desempeño por producto y categoría.

Dashboard de detalle

Órdenes y productos.

Cantidades vendidas.

Revenue, costos y profit por producto.

Filtros por fecha y categoría.
 Aprendizajes y habilidades desarrolladas

Este proyecto permitió aplicar conocimientos técnicos y analíticos en un escenario de negocio:

Limpieza y preparación de datos.

Análisis exploratorio de datos (EDA).

Manipulación de información con Python.

Consultas SQL para análisis de negocio.

Cálculo e interpretación de KPIs.

Análisis de conversión y retención.

Pruebas de hipótesis y estadística.

Comunicación de resultados y generación de insights.

📁 Archivos del proyecto

S12 Estudiante_Proyecto_Final.ipynb: Notebook principal con el desarrollo del análisis.

orders_clean.csv: Dataset de pedidos procesado.

catalog_clean.csv: Catálogo de productos procesado.

marketing_clean.csv: Datos de inversión en marketing procesados.

👨‍💻 Autor

Rodolfo Guzmán

Proyecto desarrollado como parte de mi formación en análisis de datos, aplicando herramientas de Python, SQL y Business Intelligence para resolver problemas de negocio mediante el análisis de información.
