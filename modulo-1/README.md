# Proyecto Módulo 1: Factores asociados a los trastornos del sueño

## Pregunta
**¿La actividad física se asocia a un trastorno del sueño, o qué factores fisiológicos y de estilo de vida muestran mayor relación con su presencia?**

* **Tipo de pregunta:** Exploratoria (busca identificar patrones y diferencias entre grupos sin afirmar causalidad).
* **Decisión que apoya:** Orientar a los participantes del estudio sobre qué hábito diario priorizar para mejorar su descanso.

---

## Datos
* **Fuente:** Dataset público *Lifestyle and Sleep Patterns* obtenido de [Kaggle](https://kaggle.com).
* **Periodo y alcance:** Registros transversales de hábitos diarios, indicadores fisiológicos y diagnóstico de trastornos del sueño.
* **Filas y variables:** Tabla limpia (`Limpia` en [text](datos/Sleep_health_and_lifestyle_dataset_full.xlsx) con 9 columnas estructuradas : `Patient_ID`, `Age`, `Gender`, `Physical_Activity_Minutes`, `Sleep_Duration`, `Sleep_Quality`, `BMI`, `Stress_Level` y `Sleep_Disorder`.

---

## Análisis
* **Métricas clave:** Se calcularon conteos (`COUNTIFS`), medianas (`MEDIAN`), desviación estándar (`STDEV.S`) y promedios condicionales (`AVERAGEIFS`).

* **Exploración con tablas dinámicas (Sesión 7):** Se cruzaron `Sleep_Disorder` y `Gender` contra actividad física, estrés y horas de sueño, descubriendo que el ejercicio diario es casi idéntico entre grupos mientras el estrés cambia drásticamente.

![alt text](Img/07_tabla_dinamica.PNG)

---

## Hallazgos
* **La gran idea:** Entre los participantes del estudio, el nivel de estrés promedio se duplica en quienes padecen trastorno de sueño mientras los minutos de actividad física son prácticamente iguales (**~50 min/día**); por eso recomendamos adoptar prácticas diarias de manejo del estrés si tienes estrés alto.

* **Visualizaciones clave:**
  1. **Nivel de estrés por trastorno (Barras ordenadas):** El grupo con *Trastorno* alcanza **9.0 puntos**, más del doble que el grupo sin trastornos (**4.0 puntos**).
  2. **Actividad física por trastorno (Barras ordenadas):** Todos los grupos promedian alrededor de **50 minutos diarios**, descartando que la falta de ejercicio explique los trastornos en esta muestra.
 
![alt text](<Img/08_Grafica 1_despues.png>)
![alt text](<Img/08_Grafica 2_despues.png>)

---

## Dashboard
Se construyó el informe interactivo en Power BI Desktop ([text](archivos/proyecto_sleep.pbix)) con una página narrativa (`Historia`) y una página interactiva (`Tablero`).

* **¿Qué decisión permite tomar?** **Este tablero permite decidir** a cada participante del estudio, tras filtrar por su género o condición de sueño, si necesita priorizar hábitos de reducción de estrés.
![alt text](Img/11_PBI_pagina_tablero.png)


---

## Consideraciones éticas
* **Privacidad y datos sensibles:** Aunque el dataset no contiene nombres directos, incluye indicadores de salud (`Sleep_Disorder`, `BMI`, `Stress_Level`) considerados **datos personales sensibles** (Art. 2, fr. VI de la LFPDPPP, 2025). Para evitar la reidentificación indirecta mediante el cruce de variables como `Age`, `Gender` y `BMI` (Art. 2, fr. V), los resultados se muestran de forma agregada.
* **Sesgos y limitaciones:** Al provenir de una fuente pública sin contexto clínico o geográfico completo, los patrones detectados son exploratorios y no generalizables a toda la población.
* **Uso responsable:** El tablero es una herramienta preventiva e informativa; no emite diagnósticos médicos automatizados ni sustituye la valoración profesional (Art. 26, fr. II).

---

## Valor y siguientes pasos
* **Valor práctico:** Permite a cada participante identificar si su nivel de estrés (> 7 puntos) está afectando su descanso para priorizar hábitos diarios de manejo del estrés antes de dormir.
* **Siguientes pasos:** Escalar el flujo de limpieza hacia bases de datos y programación (Módulo 2) y evaluar modelos predictivos supervisados para estimar el riesgo de trastornos del sueño (Módulo 3).