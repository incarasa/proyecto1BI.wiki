## Sección 1. Documentación del proceso de aprendizaje automático

### Canvas de Aprendizaje Automático – Proyecto 1 BI

---

#### 1. Tarea de Aprendizaje
- **Tipo de aprendizaje:** Supervisado  
- **Qué se predice:** Etiqueta correspondiente a un ODS (1: Fin de la pobreza, 3: Salud y bienestar, 4: Educación de calidad).  
- **Posibles resultados:** Clasificación en ODS 1, 3 o 4 + probabilidad asociada.  
- **Momento de observación:** Inmediato, en tiempo real al ingresar la opinión.  

---

#### 2. Decisiones
- ¿Cómo se convierten los resultados en recomendaciones?  
  - Agrupación de opiniones por ODS.  
  - Priorización de problemáticas sociales.  
  - Informes y dashboards de tendencias.  
  - Insumos para asignar recursos y monitorear impacto.  

---

#### 3. Propuesta de Valor
- **Beneficiario final:** UNFPA (Fondo de Población de las Naciones Unidas).  
- **Problemas abordados:**  
  - Procesar grandes volúmenes de opiniones ciudadanas.  
  - Relacionar automáticamente la voz de la ciudadanía con los ODS.  
  - Reducir tiempo y costos del análisis manual.  
- **Riesgos:**  
  - Clasificación incorrecta → decisiones mal orientadas.  
  - Sesgos en los datos → invisibilización de grupos.  
  - Dependencia tecnológica sin validación humana.  

---

#### 4. Fuentes de Datos
- **Fuentes utilizadas:**  
  - Archivos Excel/CSV con opiniones etiquetadas.  
  - Datos de prueba adicionales para validación.  
- **Origen:**  
  - Suministrados por el curso / procesos de participación ciudadana vinculados a la Agenda 2030.  
- **Adecuación:**  
  - Datos directamente relacionados con ODS, en formato texto + etiqueta → adecuados para clasificación supervisada.  

---

#### 5. Simulación de Impacto
- **Costo/beneficio:**  
  - Decisiones correctas → mejor asignación de recursos, alto impacto social.  
  - Decisiones incorrectas → desperdicio de recursos, pérdida de confianza.  
- **Criterios de éxito:**  
  - F1-score ≥ 0.70 en las tres clases.  
  - Coherencia cualitativa de predicciones.  
  - Estabilidad y utilidad percibida en despliegue.  
- **Restricciones de equidad:**  
  - Evitar sesgos hacia comunidades sobrerrepresentadas.  
  - Asegurar diversidad y justicia en las clasificaciones.  

---

#### 6. Aprendizaje (Uso del Modelo)
- **Modo de uso:**  
  - Tiempo real: predicción inmediata por opinión.  
  - Por lotes: cargas periódicas (diarias/semanales).  
- **Frecuencia:**  
  - Continua con cada opinión ingresada.  
  - Consolidación periódica para reportes.  

---

#### 7. Construcción de Modelos
- **Número de modelos:**  
  - 1 modelo final de clasificación.  
  - ≥3 modelos candidatos en la fase experimental.  
- **Actualización:**  
  - Periódicamente con nuevos datos y aumentación (Etapa 2).  
- **Tiempo disponible:**  
  - ~2–3 semanas para Etapa 1 (incluye EDA, ingeniería de características, entrenamiento y evaluación).  

---

#### 8. Ingeniería de Características
- **Variables utilizadas:**  
  - Texto de la opinión.  
  - Longitud del texto.  
  - N-gramas, TF-IDF, embeddings semánticos.  
  - Metadatos (fecha, ubicación, canal, si existen).  
- **Transformaciones aplicadas:**  
  - Limpieza y normalización de texto.  
  - Tokenización.  
  - Eliminación de stopwords.  
  - Lematización/stemming.  
  - Vectorización (TF-IDF, embeddings).  
  - Escalado de variables numéricas.  

---
#### Descarga Canvas an archivo

[**Descargar Canvas en Word**](https://github.com/user-attachments/files/22311758/Canvas.Proyecto.1.docx)

---

## 4. Resultados

### 4.1. Enfoque de evaluación
- **Conjunto de prueba:** 485 opiniones (ODS1=112, ODS3=168, ODS4=205).
- **Métrica principal:** **F1-macro**.
- **Otras métricas reportadas:** Accuracy, Precision-macro, Recall-macro.
- **Representación:** TF-IDF; para los modelos comparados se usó la misma vista enriquecida:
  - **Word n-grams (1–2)** + **Char n-grams (3–5)** unidos y reducción con **χ²** (k=10.000).
  - Para Naive Bayes se empleó **alpha=1.0** y **fit_prior=False**.

---

### 4.2. Resultados por modelo (test)

#### a) Regresión Logística
- **Accuracy:** 0.9711  
- **Precision-macro:** 0.9732 · **Recall-macro:** 0.9607 · **F1-macro:** **0.9659**  
- **Lectura:** alto rendimiento global, pero **recall bajo en ODS1 (0.8929)**. Confusiones de ODS1 con ODS3 y ODS4 más frecuentes.

**Matriz (filas=verdad, columnas=predicción):**
- ODS1: [100, 8, 4] · ODS3: [1, 167, 0] · ODS4: [0, 1, 204]

---

#### b) SVM lineal
- **Accuracy:** 0.9773  
- **Precision-macro:** 0.9750 · **Recall-macro:** 0.9746 · **F1-macro:** **0.9748**  
- **Lectura:** el **mejor F1-macro**; matriz casi diagonal. Pequeñas confusiones entre ODS1 y ODS4.

**Matriz:**
- ODS1: [107, 3, 2] · ODS3: [2, 166, 0] · ODS4: [2, 2, 201]

---

#### c) Naive Bayes (word+char + χ²)
- **Accuracy:** 0.9773  
- **Precision-macro:** 0.9746 · **Recall-macro:** 0.9726 · **F1-macro:** **0.9735**  
- **Lectura:** rendimiento **muy cercano a SVM**; destaca el **recall altísimo en ODS4 (0.9951)**. Entrega **probabilidades** (útil para umbrales/confianza).

**Matriz:**
- ODS1: [106, 2, 4] · ODS3: [4, 164, 0] · ODS4: [1, 0, 204]

---

### 4.3. Comparación global

| Modelo | Accuracy | Precision-macro | Recall-macro | **F1-macro** |
|---|---:|---:|---:|---:|
| **SVM lineal** | 0.9773 | 0.9750 | 0.9746 | **0.9748** |
| **Naive Bayes (word+char + χ²)** | 0.9773 | 0.9746 | 0.9726 | **0.9735** |
| **Regresión Logística** | 0.9711 | 0.9732 | 0.9607 | **0.9659** |

**Conclusiones clave**
- **SVM** obtiene el **mejor F1-macro**, con errores residuales mínimos.
- **Naive Bayes word+char** queda **muy cerca** y aporta ventajas prácticas:
  - **`predict_proba`** para calibrar umbrales/confianza y priorizar revisión humana.
  - Mayor simplicidad y trazabilidad de términos relevantes (útil para explicar decisiones).
- **Regresión Logística** rinde bien pero pierde **recall en ODS1**, lo que la deja detrás.

---

### 4.4. Modelo seleccionado y criterio
Seleccionamos **Naive Bayes (word+char + χ²)** como **modelo final** para la etapa actual porque:
1) Su desempeño es **prácticamente equivalente a SVM** (ΔF1-macro ≈ 0.0013).  
2) Proporciona **probabilidades**, facilitando políticas de umbral, priorización y análisis de confianza.  
3) Mantiene **simplicidad** y facilita el análisis de términos/explicaciones para equipos no técnicos.

> Nota: si el único objetivo fuese maximizar F1-macro sin necesidad de probabilidades, **SVM** sería una alternativa válida.

---

### 4.5. Entregables de la sección
- **Excel de comparación de modelos:**
[comparacion_modelos_LR_SVM_NB.xlsx](https://github.com/user-attachments/files/22313608/comparacion_modelos_LR_SVM_NB.xlsx)


---

## Sección 5. Trabajo en equipo

### Roles y tareas de los integrantes

**Raul Insuasty**  
- **Rol:** Líder del proyecto.  
- **Tareas:** Entendimiento y preparación de los datos, construcción y evaluación de modelos de clasificación.  
- **Trabajo realizado:** Implementación de modelos de clasificación supervisada (Naive Bayes, SVM y Regresión Logística), con especial foco en la comparación de métricas.  
- **Horas dedicadas:** ~10 horas.  
- **Retos enfrentados:** Manejo del desbalance de clases y ajustes de parámetros en los modelos.  
- **Soluciones planteadas:** Uso de técnicas de validación cruzada, métricas balanceadas (f1-score) y experimentación con diferentes representaciones de texto.  
- **Uso de ChatGPT:** Asistencia en la depuración de código, explicación conceptual de métricas y recomendaciones para la optimización del preprocesamiento.

---

**Martin Del Gordo**  
- **Rol:** Líder de datos y líder de analítica.  
- **Tareas:** Evaluación comparativa de algoritmos, ajuste de hiperparámetros y consolidación de resultados. Responsable de la elaboración del video de presentación.  
- **Trabajo realizado:** Optimización de hiperparámetros de modelos mediante GridSearchCV y análisis de resultados.  
- **Horas dedicadas:** ~18 horas.  
- **Retos enfrentados:** Definir criterios de selección del “mejor modelo” y comunicación efectiva de los resultados.  
- **Soluciones planteadas:** Tablas comparativas, gráficos de métricas y guion estructurado para el video.  
- **Uso de ChatGPT:** Generación de borradores de guion para el video, ayuda en la redacción de explicaciones técnicas y consejos de visualización de resultados.

---

**Nicolás Prada**  
- **Rol:** Líder de negocio y documentación.  
- **Tareas:** Construcción del *canvas* de documentación del proceso, redacción del informe y organización de la wiki en GitHub.  
- **Trabajo realizado:** Apoyo en la interpretación de resultados para integrarlos en el *canvas*.  
- **Horas dedicadas:** ~12 horas.  
- **Retos enfrentados:** Sintetizar la información técnica en un formato claro y alineado con los objetivos del negocio.  
- **Soluciones planteadas:** Uso del *canvas* de machine learning, diagramas de flujo y redacción en lenguaje accesible.  
- **Uso de ChatGPT:** Revisión de redacción, generación de resúmenes y verificación de consistencia con los objetivos del proyecto.

---

### Distribución de puntos (100 en total)

- Raul Insuasty: **40 puntos**  
- Martin Del Gordo: **30 puntos**  
- Nicolás Prada: **30 puntos**

La distribución se basó en el compromiso en el logro de resultados, la calidad de las contribuciones, el cumplimiento de compromisos adquiridos y la participación equitativa.

---

### Puntos a mejorar para la siguiente entrega

- Definir con mayor anticipación un cronograma detallado de tareas para reducir cargas acumuladas al final.  
- Establecer reuniones de seguimiento más frecuentes para detectar dificultades técnicas a tiempo.  
- Integrar la elaboración de documentación de manera paralela al modelado, para no dejar esta tarea al final.  
- Documentar desde el inicio el uso de herramientas de IA generativa para dar mayor trazabilidad al proceso.
