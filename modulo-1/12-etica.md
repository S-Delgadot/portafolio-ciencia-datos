# Ética, privacidad y marco legal


## Parte 1 · Checklist de 8 preguntas aplicado a mi proyecto

1. **¿El proyecto puede causar daño directo en la vida o derechos de las personas?**  
   **No.** Es un análisis exploratorio descriptivo que orienta hábitos personales de descanso.

2. **¿Los resultados y criterios son transparentes y explicables?**  
   **Sí.** Todos los hallazgos provienen de promedios y comparaciones directas entre variables visibles (`Stress_Level`, `Sleep_Duration`, `Physical_Activity_Minutes`).

3. **¿Quién falta en mis datos?**  
   **Sí.** El dataset proviene de una fuente pública de Kaggle sin contexto geográfico ni socioeconómico detallado, por lo que pueden faltar poblaciones.

4. **¿Alguna columna delata algo sensible o funciona como *proxy*?**  
   **Sí.** Las columnas `Sleep_Disorder`, `BMI` y `Stress_Level` contienen información directa sobre el estado de salud.
   
5. **¿El análisis funciona igual para todos los grupos?**  
   **Sí.** Se verificó observan distribuciones homogéneas entre hombres y mujeres.

6. **¿Es posible reidentificar a una persona combinando columnas?**  
   **Sí.** Aunque no incluye nombres ni correos, combinar tres columnas como `Age` + `Gender` + `BMI` (junto con `Sleep_Duration`) puede volver identificable a una persona.

7. **¿Se aplica el principio de minimización de datos?**  
   **Sí.** Para responder la pregunta del proyecto se utilizan únicamente las variables fisiológicas y de hábitos necesarias.

8. **¿Se evita tomar decisiones automatizadas sin intervención humana ?**  
   **Sí.** El tablero funciona solo como apoyo informativo para el participante.

---

## Parte 2 · Caso de O’Neil: Modelo de «valor agregado» para maestros en Washington D. C.

En 2011, el distrito escolar de Washington D. C. utilizó un modelo matemático de «valor agregado» para calificar el desempeño de los docentes a partir de los resultados estandarizados de sus alumnos, provocando el despido de más de 200 profesores:

* **Opacidad:** El algoritmo era secreto y complejo; ni los maestros despedidos ni los directivos pudieron conocer cómo se calculaba el puntaje ni auditar sus variables.
* **Escala:** Se aplicó de manera masiva y estandarizada a cientos de docentes y miles de estudiantes en todo el distrito escolar sin distinguir contextos de aula.
* **Daño:** Tuvo consecuencias graves e irreversibles sobre la vida laboral, los ingresos y la reputación profesional de personas evaluadas injustamente.

**Cambio que lo haría menos dañino:** Siguiendo el principio de que *«el modelo recomienda; una persona decide y responde»*, se debería **eliminar el despido automático** sustituyéndolo por una revisión humana obligatoria (integrando evaluaciones presenciales de directivos y contexto del grupo), hacer transparentes las variables del cálculo.

---

---

## Parte 3 · Ficha de datos de mi dataset (en 5 líneas)

1. **Origen y fuente:** Dataset *Lifestyle and Sleep Patterns*, obtenido como fuente de acceso público desde Kaggle.

2. **Estructura:** Tabla limpia (`Limpia`) con 9 variables principales (`Patient_ID`, `Age`, `Gender`, `Physical_Activity_Minutes`, `Sleep_Duration`, `Sleep_Quality`, `BMI`, `Stress_Level`, `Sleep_Disorder`).

3. **Clasificación legal:** Contiene **datos personales sensibles** relacionados con la salud física y mental (`Sleep_Disorder`, `BMI`, `Stress_Level`).

4. **Riesgo de privacidad:** Aunque los registros están disociados de nombres directos, el cruce de `Age`, `Gender` y `BMI` representa un riesgo potencial de reidentificación indirecta.

5. **Uso y resguardo:** Se emplea exclusivamente con fines educativos y exploratorios agregados, respetando el principio de minimización y sin emitir decisiones automatizadas sobre individuo.
