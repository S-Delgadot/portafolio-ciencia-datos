# Portafolio de Ciencia de Datos

## Sobre mí
* **Perfil:** Soy profesional en **Sistemas de Información**, con experiencia en el área de **QA (Aseguramiento de Calidad)**.
* **Enfoque:** Análisis exploratorio de datos, visualización efectiva y toma de decisiones basada en evidencia.

---

# Proyecto Módulo 1: Factores asociados a los trastornos del sueño

## Pregunta
**¿La actividad física se asocia a un trastorno del sueño, o qué factores fisiológicos y de estilo de vida muestran mayor relación?**

* **Tipo de pregunta:** Exploratoria (busca identificar patrones sin establecer causalidad).
* **Audiencia:** Participantes del estudio que buscan mejorar sus hábitos de descanso.

## Datos
* **Fuente:** Dataset público *Lifestyle and Sleep Patterns* obtenido de [Kaggle](https://kaggle.com).
* **Estructura:** Tabla limpia (`Limpia`) con 9 variables principales: `Patient_ID`, `Age`, `Gender`, `Physical_Activity_Minutes`, `Sleep_Duration`, `Sleep_Quality`, `BMI`, `Stress_Level` y `Sleep_Disorder`.

## Análisis
El proyecto siguió la ruta completa del analista a lo largo del Módulo 1:
1. **Ordenamiento y limpieza (`05-datos-ordenados.md`):** Respaldo de datos originales creación de la tabla `Limpia` en Excel.
2. **Métricas clave (`06-funciones-excel.md`):** Cálculo de conteos, medianas, desviación estándar y promedios condicionales (`AVERAGEIFS`).
3. **Exploración (`07-tablas-dinamicas.md`):** Cruce de variables mediante tablas dinámicas (*PivotTables*) bajo el checklist exploratorio de Peng.
4. **Visualización y Storytelling (`08-visualizacion.md`, `09-storytelling.md`):** Selección de gráficos según la pregunta, eliminación de ruido visual, uso de color estratégico y diseño de un storyboard de 4 cuadros.
5. **Business Intelligence (`10-power-bi.md`, `11-dashboard.md`):** Construcción de un informe interactivo en Power BI con medidas DAX, tarjetas KPI, segmentadores y filtros cruzados.

## Hallazgos
* **Magnitud del problema:** 6 de cada 10 participantes (**60 %**) presentan algún trastorno del sueño.
* **Actividad física:** El tiempo promedio de ejercicio diario es prácticamente igual en personas con o sin trastornos del sueño, por lo que no diferencia los grupos.
* **Estrés y horas de sueño:** El nivel promedio de estrés se duplica en quienes padecen **Trastorno de sueño** y la duración del sueño disminuye en **2 horas**.

## Dashboard
Se desarrolló el informe interactivo en Power BI Desktop ([`modulo-1/archivos/proyecto_sleep.pbix`](modulo-1/archivos/proyecto_sleep.pbix)) dividido en dos páginas:
* **`Historia`:** Presenta los 4 cuadros del storyboard con títulos orientados al hallazgo y la recomendación final.
* **`Tablero`:** Permite filtrar por diagnóstico (`Sleep_Disorder`) y género (`Gender`) para consultar dinámicamente las medidas DAX (`Estrés promedio`, `Sueño promedio` y `Participantes`).

![Página Tablero interactivo en Power BI](modulo-1/Img/11_PBI_pagina_tablero.png)

## Consideraciones éticas
* **Privacidad y datos sensibles:** Aunque el dataset no contiene nombres directos, incluye indicadores de salud (`Sleep_Disorder`, `BMI`, `Stress_Level`) considerados **datos personales sensibles** (Art. 2, fr. VI de la LFPDPPP, 2025). Para evitar la reidentificación indirecta mediante el cruce de variables como `Age`, `Gender` y `BMI` (Art. 2, fr. V), los resultados se muestran de forma agregada.
* **Sesgos y limitaciones:** Al provenir de una fuente pública sin contexto clínico o geográfico completo, los patrones detectados son exploratorios y no generalizables a toda la población.
* **Uso responsable:** El tablero es una herramienta preventiva e informativa; no emite diagnósticos médicos automatizados ni sustituye la valoración profesional (Art. 26, fr. II).

## Valor y siguientes pasos
* **Valor práctico:** Permite a cada participante identificar si su nivel de estrés (> 7 puntos) está afectando su descanso para priorizar hábitos diarios de manejo del estrés antes de dormir.
* **Siguientes pasos:** Escalar el flujo de limpieza hacia bases de datos y programación (Módulo 2) y evaluar modelos predictivos supervisados para estimar el riesgo de trastornos del sueño (Módulo 3).
