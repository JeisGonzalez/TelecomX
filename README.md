# 📉 Telecom X — Análisis de Evasión de Clientes (Churn Analysis) *Alura LATAM*

## 📋 Descripción general

Este proyecto desarrolla un **análisis integral de la evasión de clientes (Churn)** para la empresa Telecom X, que actualmente enfrenta una tasa significativa de cancelaciones de servicio.

El objetivo principal es **comprender los factores que influyen en la decisión de un cliente de abandonar la empresa**, analizando características demográficas, tipo de contrato, servicios contratados y comportamiento de consumo.

El análisis se realiza utilizando Python en Google Colab, aplicando procesos de **ETL, Análisis Exploratorio de Datos (EDA)**, visualizaciones estratégicas y la generación de un informe automático en Markdown, orientado a apoyar decisiones de negocio y el desarrollo de modelos predictivos futuros.

---

## 🧰 Librerías utilizadas

| Librería | Función |
|----------|---------|
| **pandas** | Manipulación y análisis de datos tabulares |
| **numpy** | Operaciones numéricas |
| **plotly** | Visualizaciones interactivas y dashboards |
| **matplotlib** | Visualizaciones estadísticas |
| **IPython.display** | Renderizado dinámico de Markdown |

---

## 📂 Estructura del proyecto

**TelecomX.ipynb**

Incluye:

### 🗂️ 1. Carga y preparación de datos

- Lectura de datos desde un archivo JSON proveniente de una API.
- Normalización de estructuras anidadas.
- Conversión a un DataFrame tabular.
- Revisión inicial de columnas, tipos de datos y tamaño del dataset.

### 🧹 2. Limpieza y tratamiento de datos

- Identificación de valores nulos y strings vacíos.
- Normalización de campos de texto.
- Eliminación de registros sin información válida en la variable objetivo (Churn).
- Eliminación de registros con valores faltantes en variables clave de facturación.
- Verificación de duplicados.
- Creación de la variable Cuentas_Diarias a partir de la facturación mensual.
- Estandarización de tipos de datos (categóricos y numéricos).

### 📊 3. Análisis Exploratorio de Datos (EDA)

**🔹 Distribución general del Churn:**
- Proporción de clientes que permanecen vs. clientes que cancelan.
- Visualización con gráfico circular interactivo.

**🔹 Variables demográficas:**
- Género
- Adulto mayor (SeniorCitizen)
- Pareja (Partner)
- Dependientes (Dependents)

**🔹 Servicios contratados:**
- Servicio telefónico
- Múltiples líneas
- Tipo de servicio de internet
- OnlineSecurity
- OnlineBackup
- DeviceProtection
- TechSupport

**🔹 Servicios de entretenimiento:**
- StreamingTV
- StreamingMovies

**🔹 Variables contractuales y financieras:**
- Tipo de contrato
- Facturación electrónica (PaperlessBilling)
- Método de pago

**🔹 Variables numéricas:**
- Tiempo de permanencia (tenure)
- Cargo mensual
- Gasto total acumulado
- Gasto diario estimado

### 📝 4. Informe final

El proyecto incluye funciones que generan un **informe ejecutivo directamente desde el notebook**, estructurado en:

- Introducción
- Limpieza y tratamiento de datos
- Análisis Exploratorio de Datos
- Conclusiones e Insights
- Recomendaciones estratégicas

Esto permite reproducir el informe completo con una sola ejecución, facilitando su reutilización y actualización.

---

## 📊 Etapas

- **📈 Principales hallazgos**
- **🎯 Recomendaciones estratégicas**
- **🧪 Análisis adicional**

---

## 🧑‍💻 Autor

Proyecto desarrollado como parte del desafío:
**_Challenge Telecom X: análisis de evasión de clientes_**
Analizado y documentado en Google Colab como práctica de análisis de datos, visualización e interpretación estratégica.

---