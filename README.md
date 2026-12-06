# Análisis Económico: Sustitución de Microsoft 365 en DACEA-UJAT

Estudio empírico sobre la respuesta económica y conductual de **163 estudiantes** de la División Académica de Ciencias Económico Administrativas (UJAT) tras la suspensión de las licencias institucionales de Microsoft 365.

## 🎯 Objetivo e Hipótesis
Evaluar cómo la restricción presupuestaria, la asimetría de información y los costos de cambio determinan la adopción de software alternativo. Se planteó que la elección no responde únicamente al nivel de ingreso, sino a la **minimización de costos de transacción**, donde la compatibilidad técnica pesa más que el precio.

## 📊 Hallazgos Principales
* **Asimetría de información:** Aunque el 100% de los encuestados utilizaba Microsoft 365, solo el **80.4%** sabía que contaba con una licencia institucional gratuita y el **77.9%** la aprovechaba.
* **Primacía técnica sobre el precio:** Según el análisis de Pareto, la compatibilidad con formatos tradicionales (`.doc`, `.xlsx`, `.pptx`) con **35.1%** y el trabajo sin conexión (**34.8%**) impulsan más la disposición a pagar que el precio mismo (**25.0%**).
* **Restricción presupuestaria e inelasticidad:** El **57.1%** de la muestra percibe ingresos bajos o nulos (≤ $2,000 MXN mensuales). La disposición a comprar una licencia sube de **20.0%** (sin ingresos) a **48.1%** (ingresos > $5,000 MXN), comportándose como un bien normal necesario.
* **Freno técnico a la piratería:** Pese a una alta inclinación actitudinal hacia software no auténtico (>50% en ingresos bajos y medios), los riesgos de seguridad y costos de instalación desvían la demanda hacia alternativas legales *freemium* (Canva, WPS Office).

## 🛠️ Herramientas y Metodología
* **Diseño de encuesta:** Cuestionario estructurado aplicado a 163 estudiantes de Economía (28.8%), Contaduría Pública (27.0%), Mercadotecnia (25.8%) y Administración (18.4%).
* **Procesamiento y visualización:** Python en Google Colab (`Pandas`, `Matplotlib`, `Seaborn`).

## 📂 Contenido del Repositorio
* `analisis_sustitucion_m365.ipynb`: Cuaderno de Python con limpieza de datos, pruebas estadísticas y visualizaciones.
* `presentacion_ejecutiva_m365.pdf`: Reporte ejecutivo con hallazgos económicos y conclusiones.
* `ARCHIVO PARA PYTHON.xlsx`: Base de datos anonimizada utilizada para el estudio.
