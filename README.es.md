# Auditoría Estadística y Pipeline ETL de Campañas en Google Ads

*[Read in English](README.md)*

Pipeline de ingeniería de datos y auditoría estadística de extremo a extremo diseñado para evaluar la eficiencia de campañas publicitarias, la integridad de los registros y la viabilidad de implementar modelos predictivos de regresión lineal sobre métricas de inversión.

**Autores:** Federico Alejandro Acevedo Haedo, María del Rosario Cámpora Lorenzo, Sebastián Lazarte

## Stack Tecnológico
* **Procesamiento y ETL:** Python (`pandas`, `numpy`)
* **Bases de Datos e Infraestructura:** PostgreSQL (Docker Compose, `pgAdmin`), SQLite
* **Business Intelligence:** Power BI
* **Métodos Estadísticos:** Correlación de Pearson, Prueba de Independencia Chi-Cuadrado, Detección de Outliers por Rango Intercuartílico (IQR)

## Arquitectura del Pipeline
1. **Ingesta y Limpieza:** Procesamiento del dataset `google-ads-sales-dataset`, eliminando símbolos de moneda (`$`), estandarizando variables categóricas (`Device`, `Location`), imputando valores nulos y filtrando valores atípicos mediante IQR (**2.349 registros limpios**).
2. **Ingeniería de Variables:** Cálculo de métricas clave de negocio (`ROI`, `CTR`, `tasa_conversion_lead`) y desagregación temporal.
3. **Persistencia Relacional Contenerizada:** Diseño de un esquema relacional en **PostgreSQL** desplegado mediante Docker Compose para consultas SQL de agregación y conexión con BI.
4. **Dashboard Ejecutivo y Pruebas de Hipótesis:** Desarrollo de un tablero interactivo en Power BI y contraste estadístico de supuestos del embudo comercial.

## Hallazgos Principales
* **Inversión vs. ROI ($r = -0.0192$):** No existe correlación lineal entre el gasto publicitario y el retorno neto; escalar presupuesto sin optimizar la tasa de conversión no garantiza mayor ganancia.
* **Homogeneidad entre Dispositivos:** Aunque el tráfico móvil lideró marginalmente en conversión ($6,41\%$), la prueba de Chi-Cuadrado confirmó independencia estadística entre dispositivos.
* **Detección de Sesgo Estructural:** El análisis temporal reveló una concentración artificial de registros los días 11 de cada mes (excepto noviembre), demostrando que el dataset es simulado y descartando el uso de regresión lineal simple en producción.

## Contenido del Repositorio
* `report/Informe_Auditoria_ETL_Google_Ads.pdf` — Informe Técnico Completo y Anexos (Español).
* `report/Google_Ads_ETL_Audit_Report_EN.pdf` — Informe Técnico Completo (Inglés).
* `README.md` — Documentación del proyecto en inglés.
