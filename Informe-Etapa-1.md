# Integrantes
- Andrés Felipe Gómez García - 202021189
- Sebastián Contreras Salazar - 202020903
- Juan Miguel Manrique Cruz - 202021447

# Documentación del Proceso de Aprendizaje Automático (Canvas)
[CanvasML Gráfico](https://github.com/user-attachments/files/22312163/CanvasML.v1.2.1.1.pdf)

## Tarea de aprendizaje
| Pregunta | Respuesta |
|---|---|
| ¿Cuál es el tipo de aprendizaje? | Supervisado, **clasificación multiclase**. |
| ¿Qué se predice? | **ODS** al que pertenece una opinión (p. ej., ODS 1, ODS 3, ODS 4). |
| ¿Cuáles son los posibles resultados? | La **etiqueta ODS** asociada al texto. |
| ¿Cuándo se observan los resultados? | **En segundos**, inmediatamente tras recibir un nuevo texto. |

## Decisiones
| Pregunta | Respuesta |
|---|---|
| ¿Cómo se convierten los resultados en decisiones procesables? | Las clasificaciones permiten **priorizar acciones** por ODS, **orientar recursos** y **generar alertas**; los casos de baja confianza pasan a **revisión humana**. |

## Propuesta de valor
| Pregunta | Respuesta |
|---|---|
| ¿Quién es el beneficiario final? ¿De qué empresa es? | **Entidades públicas/UNFPA** y equipos que analizan opinión ciudadana alineada con ODS. |
| ¿Qué problemas específicos se abordan? | **Escalar** el análisis de grandes volúmenes de texto y **clasificarlos** en ODS relevantes de forma consistente. |
| ¿Qué riesgo puede tener el uso del modelo? | **Clasificaciones erróneas** que prioricen mal; **sesgos** hacia ciertas formas de escritura; **pérdida de confianza** si no hay transparencia. |

## Fuentes de datos
| Pregunta | Respuesta |
|---|---|
| ¿Qué fuentes de datos se utilizan? | **Archivos/tablas** provistos en el curso con opiniones y su etiqueta ODS (1/3/4). Futuro: **APIs** de participación ciudadana y **bases abiertas**. |
| ¿De dónde se toman los datos? | Del **enunciado/curso** para el set inicial; posibles fuentes futuras: **repositorios UNFPA**, redes/foros. |
| ¿Se pueden usar para el objetivo del análisis? | **Sí**. Texto (X) + etiqueta ODS (y) en formato tabular facilitan preprocesamiento y vectorización. |

## Simulación de impacto
| Pregunta | Respuesta |
|---|---|
| ¿Cuáles son los valores de costo/beneficio de las decisiones (in)correctas? | **FP = 1×** (re-trabajo); **FN en clase prioritaria = 2×** (se pierde acción/alerta); **Acierto = 0×**. |
| ¿Cuáles son los criterios de éxito del modelo para su posterior despliegue? | **F1-macro ≥ 0.75** y **Balanced Accuracy ≥ 0.75** en test; < **10%** de textos a revisión humana (confianza < 0.60). |
| ¿Existen restricciones de equidad? | Monitorear métricas por **fuente/dialecto/longitud**; **anonimizar** identificadores; **auditorías trimestrales** de sesgo. |

## Aprendizaje (uso del modelo)
| Pregunta | Respuesta |
|---|---|
| ¿El uso del modelo es por lotes o en tiempo real? ¿Con qué frecuencia se usa? | **Batch diario** (reportes/tableros) + **near-real-time** para picos; inferencia **bajo demanda** al llegar nuevas opiniones. |
| ¿Con qué latencia objetivo? | < **200 ms** por documento (TF-IDF + modelos lineales; KNN puede aumentar si el set de entrenamiento crece). |

## Construcción de modelos
| Pregunta | Respuesta |
|---|---|
| ¿Cuántos modelos se necesitan? ¿Cuándo deben actualizarse? | **Tres** modelos comparables: **KNN**, **Naive Bayes**, **Regresión Logística/SVM lineal**. **Actualización mensual** o si el **F1-macro cae > 5 p.p.** |
| ¿Tiempo disponible (incluye ingeniería y evaluación)? | **≤ 30–60 min** con validación **5-fold** y **tabla comparativa**; se promueve a producción solo si supera umbrales. |

## Ingeniería de características
| Pregunta | Respuesta |
|---|---|
| ¿Qué variables/características se utilizan? ¿Qué agregaciones o transformaciones se aplican? | **TF-IDF** de palabras **1–2-gram** (`min_df=2–5`). Metadatos: **longitud del texto**, números/hashtags. Transformaciones: **minúsculas**, normalización de tildes, limpieza de **URLs, men­ciones y emojis**. |
| ¿Cuáles son las más importantes? | **TF-IDF** (1–2-gram) es la base; SVD es opcional para rendimiento. |

# Entendimiento y Preparación de los Datos
El entendimiento, perfilamiento, análisis de calidad y la preparación de los datos se encuentra detallada en el notebook. A continuación, se presenta un resumen de lo realizado.

## Entendimiento  

El dataset contiene 2.424 filas y 2 columnas. Se identificó el diccionario siguiente:

| Atributo | Descripción |
|----------|-------------|
| **textos** | Opiniones ciudadanas en español, provenientes de mecanismos de participación territorial. |
| **labels** | Entero en {1, 3, 4}, donde 1 = *Fin de la pobreza*, 3 = *Salud y bienestar*, 4 = *Educación de calidad*. |

Características clave:  
- Todos los textos son únicos.  
- Solo existen las 3 clases esperadas en la variable objetivo.  
- Los textos son en español y corresponden a opiniones cortas.  
- No se especificaron restricciones sobre longitud, caracteres especiales, ni el criterio de asignación de etiquetas, lo cual fue necesario considerarlo en el perfilamiento, análisis de calidad y preparación.  

## Perfilamiento  

En esta etapa se identificó que las clases están desbalanceadas: la clase 4 tiene 1025 registros, la clase 3 tiene 894 y la clase 1 tiene 505. Este desbalance puede afectar el rendimiento de los modelos, pero la aumentación de datos se dejará para la etapa 2 del proyecto.

Respecto a las características de los textos:  
- La longitud en caracteres sigue una distribución aproximadamente normal, con media $\approx$ 683 y  desviación estándar $\approx$ 224, sin presencia de textos excesivamente largos.  
- La cantidad de palabras también tiene una distribución aproximadamente normal, con media $\approx$ 108 y desviación estándar $\approx$ 36, confirmando que la mayoría de opiniones tienen una longitud razonable para la vectorización.  
- En promedio, por texto un 4.8% de los caracteres son especiales (acentos, puntuación, números), lo cual es esperable en textos en español. Aunque algunos registros presentan un porcentaje alto de caracteres especiales, estos no se consideran erróneos, pues varios contienen información sustancial. 
- Al ser la presencia de caracteres tildados y caracteres numéricos significativa, se opta por no eliminarlos, concluyendo que en la preparación se deberá encontrar una manera de tenerlos en cuenta.  

En conclusión, el perfilamiento confirma que los datos, aunque desbalanceados en clases, tienen textos de longitudes manejables y con presencia moderada de caracteres especiales, lo cual permite avanzar a la etapa de normalización y vectorización.

## Análisis de calidad

**Completitud**  
No se encontraron valores nulos en ninguna de las columnas.

**Unicidad**  
No hay textos duplicados. No se revisan duplicados en *labels* ya que esta variable corresponde a las clases.

**Consistencia**  
No se identificaron aspectos a evaluar en términos de consistencia. No es posible determinar si los textos son consistentes con las clases asignadas y no hay otras columnas que deban ser consistentes entre sí.

**Validez**  
- La variable objetivo contiene únicamente las clases esperadas: 1, 3 y 4.  
- Se cambió el tipo de dato de la columna textos para que sea explícitamente de tipo string.  

## Preparación

Se realizó un preprocesamiento sobre los textos y se creó la representación TF–IDF que se usa en los modelos. Pasos y decisiones clave:

- **Objetivo:** producir los conjuntos de test, train y validation con los vectores tf-idf de 1-gramas y 2-gramas listos para utilizar en los modelos de clasificación.

### Pasos de preprocesamiento
1. **Normalización inicial**
   - Pasar todo a minúsculas y strip para eliminar espacios al inicio y final.
   - Se reemplazan carácteres con acentos por sus equivalentes sin acento.
   - Los dígitos se convierten a texto (ej. 1 -> "uno").
   - Se eliminan caracteres especiales restantes.

2. **Tokenización**
   - Se tokeniza usando nltk en español.

3. **Stemming y stopwords**
   - Se hace stemming para reducir tokens a sus raíces.
   - Se eliminan las stopwords para reducir ruido y dimensionalidad.

### Partición de datos
- Se hizo una triple partición manteniendo índices originales de los textos:
  - 64% train, 20% test, 16% validation.
- Se usó stratify en los splits para preservar la proporción de clases, de lo contrario, el desbalance de las clases podría generar particiones no representativas.

### Vectorización TF–IDF
- Vectorizador tf-idf con unigramas + bigramas.
- El vectorizador se ajusta únicamente con X_train (fit en train). Esto evita fugas de información.
- Las estructuras resultantes son los dataframes df_train, df_test y df_val con los vectores tf-idf y los numpy arrays y_train, y_test y y_val con las etiquetas.

# Modelado y Evaluación

Es importante resaltar que las explicaciones detalladas y completas están en el Notebook.

| Integrante                 | Algoritmo                 | Resumen breve |
|-----------------------------|---------------------------|---------------|
| Juan Miguel Manrique Cruz   | K-Nearest Neighbors (KNN) | Clasificador por cercanía de vecinos |
| Andrés Felipe Gómez García  | Regresión Logística       | Modelo lineal probabilístico |
| Sebastián Contreras Salazar | Naive Bayes Multinomial   | Clasificador probabilístico basado en Bayes |

---

## Detalle de los modelos

Los modelos se encuentran detallados en el notebook. Acá se resumen algunos aspectos generales de los modelos implementados.

- **K-Nearest Neighbors (Juan Miguel Manrique Cruz):**  
  Clasificador basado en la cercanía de un punto a sus vecinos más próximos. Se probó con distintos valores de *k* y métricas de distancia.
  Para un texto nuevo, el algoritmo busca los k más parecidos, según una distancia, y vota la clase más común. De usar pesos por distancia, los vecinos 
  más cercanos cuentan más.
  KNN compara contra muchos textos; así que la predicción puede volverse más lenta si el histórico crece mucho.
  Aunque tuvo buen desempeño, presentó mayor variabilidad, y un F-score un poco más bajo al compararlo con los demás modelos.

- **Regresión Logística (Andrés Felipe Gómez García):**
La regresión logística, un modelo lineal probabilístico, fue usada en su variante multinomial para casos multiclase. Se optimizaron C, la regularización, y class\_weight mediante validación cruzada estratificada (5-fold) con f1\_macro como objetivo. Se eligió porque funciona bien con representaciones tf-idf, entrega probabilidades útiles para priorización y sus coeficientes permiten identificar qué n-gramas que impulsan las predicciones por ODS. La evaluación muestra un modelo de alta calidad con F1 macro de 0.9599. El modelo tuvo menor recall en el ODS 1, lo que evidencia la dificultad de esta clase minoritaria relativo a las otras clases. Este tuvo un peor F1 macro que Naive Bayes. En resultados se detallan las métricas y en el notebook se detallan e interpretan también.

- **Naive Bayes Multinomial (Sebastián Contreras Salazar):**  
  Algoritmo de clasificación probabilístico que aplica el teorema de Bayes:  
  **P(Clase|Datos) = P(Datos|Clase) × P(Clase) / P(Datos)**.  
  Con representaciones **TF-IDF**, el modelo alcanzó un **F1-macro de 0.961** y una **exactitud del 96.3%**, con métricas equilibradas en todas las clases (ODS1: 0.95, ODS3: 0.96, ODS4: 0.97). Esto demuestra que clasifica de forma confiable y consistente, incluso con el desbalance de datos. Además, ofrece interpretabilidad al identificar las palabras clave más representativas de cada ODS.

# Resultados

Los resultados detallados de cada modelo con el conjunto de test y del mejor modelo con el conjunto de validación se encuentran en el notebook. En lo siguiente, se resume de manera general los resultados de cada modelo.

- **K-Nearest Neighbors (Juan Miguel Manrique Cruz):** 
La validación cruzada 5-fold obtuvo un F1-macro = 0.965, lo que anticipa un rendimiento estable fuera de muestra. En train, el modelo logra accuracy = 0.953 y balanced accuracy = 0.952: en términos simples, acierta cerca del 95% de los casos y lo hace de forma equilibrada entre clases. Por clase, el F1 es 0.937 para ODS1, 0.953 para ODS3 y 0.961 para ODS4; la ligera menor puntuación en ODS1 sugiere mayor solapamiento de vocabulario con otras categorías, pero el desempeño sigue siendo alto. En conjunto, la cercanía entre accuracy y balanced accuracy, y los F1 similares por clase, indican que KNN discrimina bien sin depender de una clase dominante y constituye una opción sólida para el despliegue. En el notebook se pueden ver los resultados más a detalle.

- **Regresión Logística (Andrés Felipe Gómez García):** La evaluación muestra un modelo de alta calidad, con exactitud 0.9629 y F1 macro 0.9599, lo que indica rendimiento consistente entre clases. Para OBS 1 la precisión es 0.9500 y el recall 0.9406, i.e. el 95% de los textos etiquetados como OBS 1 son correctos y se recuperaron el 94.06% de los textos que realmente son OBS 1. Para OBS 3 la precisión es 0.9508 y el recall 0.9721, i.e. cobertura muy alta con pocas falsas inclusiones. Para OBS 4 la precisión es 0.9802 y el recall 0.9659, i.e. es la clase con menos falsos positivos y también con muy buen recall. En conjunto, los F1 por clase (0.9453, 0.9613 y 0.9730) muestran un balance sólido entre precisión y cobertura, lo que sugiere un clasificador robusto para este test. No obstante, el modelo tuvo menor recall en el ODS 1, lo que evidencia la dificultad de esta clase minoritaria relativo a las otras clases. Los n-gramas del modelo identifican temas claros por ODS que facilitan acciones concretas: para ODS 1 aparecen ingresos, hogar, protección social, transferencias y pobreza infantil, lo que sugiere priorizar políticas focalizadas de apoyo financiero, revisar umbrales de elegibilidad y diseñar programas para infancia, empleo y vivienda. Para ODS 3 emergen salud, atención, hospitales, salud mental y consumo, indicando la necesidad de reforzar la atención primaria, protocolos hospitalarios, salud mental y prevención. Para ODS 4 destacan escuela, docente, aprendizaje y evaluación, orientando intervenciones en formación docente, prácticas pedagógicas, apoyo a estudiantes y mejora de la evaluación y la formación profesional. En conjunto, esta información traduce el lenguaje ciudadano en prioridades accionables para focalizar recursos, diseñar programas y monitorear impacto. Evidentemente estas conclusiones se ven limitadas por la stemmización de los textos, pero otorgan un punto de partida basado en datos para que la organización investigue y proponga medidas con base en sus nuevos hallazgos.

- **Naive Bayes Multinomial (Sebastián Contreras Salazar):** 
La búsqueda con validación cruzada (5-fold) seleccionó TF-IDF (1–2-gramas, min_df=2) y α=0.1, con F1-macro CV ≈ 0.961, señal de desempeño estable. En el conjunto de prueba, el modelo logró accuracy = 0.963, balanced accuracy = 0.958, F1-macro = 0.960 y F1-weighted = 0.963. Por clase, los F1 fueron 0.945 (ODS1), 0.967 (ODS3) y 0.968 (ODS4); la ODS1 muestra un recall algo menor (0.931), lo que sugiere leves confusiones con ODS3/ODS4 cuando el texto mezcla términos socioeconómicos y de servicios. Aun así, los errores cruzados son bajos y el rendimiento es ligeramente superior al de KNN y Regresión Logística en nuestro split de prueba. Operativamente, Naive-Bayes es muy rápido y simple de desplegar, robusto con textos cortos/desbalanceados y compatible con la interpretación basada en términos clave (coherentes con pobreza, salud y educación). Por su equilibrio entre calidad, velocidad e interpretabilidad, lo proponemos como modelo de referencia para producción.

## **Video explicativo**
[Video explicativo del proyecto y resultados](https://youtu.be/m4uNI1-nogM) 

# Trabajo en Equipo  

| Integrante                  | Rol(es)                         | Tareas realizadas                                                                                     | Tiempo (horas) | Algoritmo trabajado      | Retos y soluciones                                                                                           | Uso de ChatGPT                                                                                                   |
|------------------------------|---------------------------------|-------------------------------------------------------------------------------------------------------|----------------|--------------------------|---------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------|
| **Juan Miguel Manrique Cruz** | Líder de analítica              | Implementación del modelo K-Nearest Neighbors, validación de resultados y comparación con otros modelos | 12             | K-Nearest Neighbors (KNN) | Variabilidad en resultados y tiempos altos de cómputo; se resolvió optimizando hiperparámetros y limitando *k* | Apoyo en la interpretación de métricas y en la validación de resultados para compararlos con otros algoritmos      |
| **Andrés Felipe Gómez García** | Líder de datos                  | Preparación y limpieza de datos, gestión de repositorio y documentación de la fase de preprocesamiento  | 15             | Regresión Logística       | Partición de los datos de forma que el desbalance de clases no causara particiones sesgadas. Se usó estratificación para asegurarse de que las tres particiones mantuvieran la proporción de clases. | Uso para corrección de estilo de los análisis realizados en el notebook, para mejorar documentación del código y resumir aspectos importantes para colocar en la wiki en diferentes secciones. Las salidas de chat gpt se usaron siempre como versiones borrador para iterar manualmente sobre estas.|
| **Sebastián Contreras Salazar** | Líder de proyecto y de negocio | Coordinación del equipo, definición de fechas y entregables, conexión con el contexto UNFPA              | 11             | Naive Bayes Multinomial   | Dificultad en la clase minoritaria (ODS1); se resolvió ajustando parámetros de suavizado y usando bigramas     | Uso para analizar resultados, interpretar palabras clave y estructurar la justificación del modelo seleccionado   |

---

## Distribución de Puntos  

| Integrante                  | Puntos |
|------------------------------|--------|
| **Juan Miguel Manrique Cruz** | 33.3   |
| **Andrés Felipe Gómez García** | 33.4   |
| **Sebastián Contreras Salazar** | 33.3   |
 

## Puntos a mejorar para la siguiente entrega
- Definir con mayor claridad los roles y responsabilidades desde el inicio para evitar traslapes de tareas.  
- Incrementar la frecuencia de reuniones de seguimiento para validar avances antes de las fechas de entrega.  
- Documentar de forma más sistemática los experimentos y pruebas, facilitando la comparación de modelos y resultados.  
- Mejorar la comunicación en la fase de ideación para asegurar que todos los integrantes comprendan y aporten al enfoque del proyecto.  

## Roles asumidos
- **Líder de proyecto y de negocio (Sebastián Contreras Salazar):** Coordinó la gestión del proyecto, estableció fechas de reuniones y entregables, y aseguró la alineación con el contexto del UNFPA.  
- **Líder de datos (Andrés Felipe Gómez García):** Gestionó los datos del proyecto, se encargó de la preparación y limpieza de los mismos, y garantizó su disponibilidad en el repositorio.  
- **Líder de analítica (Juan Miguel Manrique Cruz):** Supervisó las tareas de modelado y evaluación, asegurando que se alcanzaran métricas de calidad y que se seleccionara el mejor modelo.  

## Reuniones realizadas
- **Reunión de lanzamiento y planeación:** Definición de roles, calendario de entregables y metodología de trabajo.  
- **Reunión de ideación:** Discusión sobre el problema de negocio, los ODS seleccionados y los enfoques analíticos a emplear.  
- **Reuniones de seguimiento:** Se realizaron varias sesiones cortas para revisar avances, resolver dudas y coordinar la integración de los entregables.  
- **Reunión de finalización:** Consolidación del informe, verificación de los resultados y ajustes finales antes de la entrega.  

## Código del Proyecto
Todo el código de la solución (notebooks, pipelines y scripts) se encuentra en este repositorio:  
[Repositorio GitHub - Proyecto 1 Analítica de Textos](https://github.com/afgomezg1/Proyecto1-BI.git)  
