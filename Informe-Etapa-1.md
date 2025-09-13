# Integrantes
- Andrés Felipe Gómez García - 202021189
-
-
# Documentación del Proceso de Aprendizaje Automático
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
| ¿Qué variables/características se utilizan? ¿Qué agregaciones o transformaciones se aplican? | **TF-IDF** de palabras **1–2-gram** (`min_df=2–5`). (Opcional) **char 3–5-gram** para robustez a typos. Metadatos: **longitud del texto**, números/hashtags (si aportan). Transformaciones: **minúsculas**, normalización de tildes, limpieza de **URLs/men­ciones/emojis→tokens**; (opcional) **TruncatedSVD(100–300)** para acelerar KNN en corpora grandes. |
| ¿Cuáles son las más importantes? | **TF-IDF** (1–2-gram) es la base; SVD es opcional para rendimiento. |


# Entendimiento y Preparación de los Datos
# Modelado y Evaluación
|Integrante|Algoritmo|
|----------|------|
|Juan Miguel Manrique Cruz||
|Andrés Felipe Gómez García|Regresión Logística|
|Sebastián Contreras Salazar||

# Resultados

# Trabajo en Equipo
|Integrante|Roles|Tareas|Tiempo (horas)|Algoritmo|Retos y Soluciones|Uso de ChatGPT|
|----------|-----|------|--------------|---------|------------------|--------------|
|Juan Miguel Manrique Cruz|||||||
|Andrés Felipe Gómez García|||||||
|Sebastián Contreras Salazar|||||||

## Distribución de Puntos
|Integrante|Puntos|
|----------|------|
|Juan Miguel Manrique Cruz| $33.\overline{3}$|
|Andrés Felipe Gómez García| $33.\overline{3}$|
|Sebastián Contreras Salazar| $33.\overline{3}$|
