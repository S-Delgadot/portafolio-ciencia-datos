# Dashboards interactivos

---

## 1. Medidas creadas


* **`Estrés promedio`:** `AVERAGE(Limpia[Stress_Level])` — Calcula el nivel medio de estrés en escala de 1 a 10.
* **`Sueño promedio`:** `AVERAGE(Limpia[Sleep_Duration])` — Calcula el promedio de horas diarias de descanso.
* **`Participantes`:** `DISTINCTCOUNT(Limpia[Patient_ID])` — Contabiliza el número de personas evaluadas según la selección activa.

---

## 2. Estructura de la página `Tablero`

* **Segmentadores:** Para filtrar por **diagnóstico de sueño** y **género**.
* **Indicadores clave (KPIs):** **`Estrés promedio`**, **`Sueño promedio`** y **`Participantes`**.
* **Visuales interactivos:**
  1. **Gráfico de columnas agrupadas:** Compara el `Estrés promedio`  en color de acento el grupo con **Trastorno de sueño**.
  2. **Gráfico de columnas agrupadas:** Compara el `Sueño promedio`  por tipo de trastorno.

![Página Tablero interactivo en Power BI](../Img/11_PBI_pagina_tablero.png)

---

## 3. Decisión que apoya el tablero

> **Este tablero permite decidir** a cada participante del estudio, tras filtrar por su género o condición de sueño, si necesita priorizar hábitos de reducción de estrés.
