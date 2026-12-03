# Inteligencia estratégica sobre la IA generativa en la formación docente

Dashboard de inteligencia de negocios para orientar el diseño del seminario de inteligencia artificial de 40 horas de la **Escuela Normal Superior de Corozal** (Sucre, Colombia).

| Campo | Detalle |
|---|---|
| Curso | Métodos Cuantitativos y Cualitativos para los Negocios (107071) |
| Institución | Universidad Nacional Abierta y a Distancia (UNAD), ECACEN, Maestría en Administración de Organizaciones |
| Actividad | Fase 4: Diseño y construcción de dashboard de inteligencia de negocios |
| Periodo | 23 de noviembre a 6 de diciembre de 2026 |
| Estado | Entregado |

**Accesos rápidos**

- Dashboard interactivo: https://semillaslatroncal-ops.github.io/bi-iag-formacion-docente-ens-corozal/dashboard/dashboard_IAG_ENS_Corozal.html
- Dashboard en PDF: [`dashboard/dashboard_IAG_ENS_Corozal.pdf`](dashboard/dashboard_IAG_ENS_Corozal.pdf)
- Notebook en Colab: https://colab.research.google.com/github/semillaslatroncal-ops/bi-iag-formacion-docente-ens-corozal/blob/main/notebooks/fase4_dashboard_IAG_ENS_Corozal.ipynb

## 1. Problemática de negocio

La Escuela Normal Superior de Corozal forma docentes de educación inicial, preescolar y básica primaria (Decreto 1236 de 2020). Diseñó un seminario de IA de 40 horas (13 módulos, 20 sesiones) para su ciclo complementario, aplazado sin fecha, y debe decidir su **alcance** y su **foco temático** antes de la primera cohorte.

**Pregunta de análisis.** ¿Qué tendencia de crecimiento, qué estructura temática y qué tono valorativo presenta la producción científica sobre IA generativa en la formación docente entre 2022 y 2026, y qué implican para el foco temático, el alcance y la modalidad de implementación del seminario?

**Alternativas de decisión:** D1 integrar a escala · D2 pilotar y documentar · D3 postergar el uso instrumental.

Las hipótesis (H1–H5) y las reglas de decisión se registraron el **30 de noviembre de 2026, antes de ejecutar el análisis** (sección 0 del notebook).

## 2. Resultados principales

| Componente | Resultado | Implicación |
|---|---|---|
| Corpus (Scopus, exportado el 13-nov-2026) | 1 422 documentos de 527 fuentes, 2022–2026; crecimiento anual de 340,2 % | Campo en expansión acelerada |
| Cobertura por nivel | Inicial o primaria: 8,2 %; educación superior: 35,4 % | Por debajo del umbral de 15 %: **D1 descartada** |
| Mapa temático (bibliometrix 5.5.0) | Tema motor: *feedback*. Tema básico mayor: *ai literacy* (42,1 % en 2026). *Chatbots* cae de 11,6 % (2024) a 3,9 % (2026) | Sostiene H1 y H2; indicio para H4 |
| Temas en inicial o primaria (exploratorio) | Sobrerrepresentados: *formative assessment* (×7,51), *digital literacy* (×5,18), *feedback* (×1,48). Subrepresentados: *ai literacy* (×0,88), *lesson planning* (×0,74) | Orientan el foco del seminario hacia la retroalimentación y la alfabetización digital |
| Sentimiento (3 métodos frente a 60 etiquetas humanas) | Mejor método: M3 (Gemini), κ = 0,103 (IC95: −0,025 a 0,247), por debajo de 0,41 | **El sentimiento no se usa para decidir**; solo se reporta de forma descriptiva |
| Densidad de las citas | Binomial negativa (AIC 8 065,9) frente a Poisson (AIC 60 682,8); ambas rechazadas por ji cuadrado | Sobredispersión extrema; exposición heterogénea |
| Predicción mensual (origen móvil, 12 meses) | Perceptrón multicapa: MAE 15,73 frente a 16,58 del modelo ingenuo | Mejora pequeña y no concluyente |
| Regla de decisión | R = 1,36 (IP90: 1,10 a 1,65); D2 en 7 de 10 escenarios de sensibilidad | **Decisión: D2, pilotar y documentar** |
| Limitación abierta | Pronóstico de ago–oct 2026: 93,4; observado provisional: 58,3 | No se puede separar el rezago de indexación de una desaceleración: se vigila con K8 |

## 3. Estrategias y KPI (Pasos 9 y 10)

| Estrategia | Responde a | Acción | KPI |
|---|---|---|---|
| E1 Integrar la retroalimentación formativa asistida por IA | H1 | Nueva sesión N1 (2 h) articulada con M09 | K1, K2 |
| E2 Recontextualizar la alfabetización en IA hacia la primaria | H2 | Rediseño de M01–M03 sin horas nuevas | K3 |
| E3 Desplazar el foco de la herramienta a la competencia | H4 | Fusión de M05 y M12 en 4 h | K4 |
| E4 Dar horas propias al juicio ético | H3 (parcialmente sostenida) | Nueva sesión N2 (2 h) | K5 |
| E5 Pilotar con una cohorte y evaluación pre/post | H5 y D2 | Pretest y postest con la rúbrica D1–D6 | K6, K7 |
| E6 Vigilancia trimestral de la literatura | Limitación de la predicción | Reexportar Scopus cada tres meses | K8 |

E1 se apoya además en la evidencia sobre el efecto de la retroalimentación (Hattie & Timperley, 2007), y E2 y E4 en el marco de competencias docentes en IA de la UNESCO (Miao & Cukurova, 2024). La redistribución mantiene las 40 horas (suma cero). Las fichas técnicas completas (fórmula, unidad, línea base, meta, frecuencia, fuente y responsable) están en [`outputs/tabla_kpis.csv`](outputs/tabla_kpis.csv). Las metas de K2, K3 y K7 quedan a recalibrar en el piloto, porque no existe línea base. **Regla para escalar (D2 → D1):** ganancia normalizada K6 ≥ 0,30 (Hake, 1998) en al menos 4 de 6 dimensiones, y K7 en su meta recalibrada.

**Decisiones del grupo (2-dic-2026):**
- Se fusionan M05 y M12.
- Se mantiene la rúbrica original del seminario. D5 conserva el 15 % del peso con el 10 % de las horas; esta desalineación, efecto secundario de la fusión y no hipótesis previa, se revisará con los datos del piloto.
- El responsable institucional es la Coordinación Académica del Ciclo Complementario.

## 4. Flujo analítico

| Paso de la guía | Método | Ubicación |
|---|---|---|
| 2. Entorno | Google Colab, Python y R (rpy2); bibliometrix fijado en 5.5.0 | §1 |
| 3. Datos | CSV de Scopus (1 422 × 45) y fechas mensuales de Crossref | §2, `data/README.md` |
| 4. Problemática | Problema, pregunta, hipótesis y reglas registradas antes del análisis | §0 |
| 5. Bibliometría | bibliometrix (Aria & Cuccurullo, 2017): red de co-citación y mapa temático | §3 |
| 6. Sentimiento | BERT multilingüe, NLI zero-shot y Gemini, validados con κ de Cohen | §4 |
| 7. Tendencia y predicción | Poisson y binomial negativa; GLM de conteos y ML con validación de origen móvil | §5 |
| 8. Dashboard | HTML interactivo (Plotly), PDF estático e interpretación con LLM verificada | §6, `dashboard/` |
| 9–10. Estrategias y KPI | Vinculados a hallazgos, con fichas técnicas | §7, `outputs/` |

## 5. Lista de chequeo de la guía

| Ítem | Evidencia |
|---|---|
| Datos: archivo .csv descargado de Scopus | §2.2 (carga y verificación MD5). Por los términos de Elsevier, el CSV no se publica; ver `data/README.md` |
| NLP: calificación de sentimiento | §4.6 (1 422 resúmenes calificados); consolidado por año y por tema en §4.7 |
| ML: modelo predictivo | §5.3–5.4 (`outputs/tabla_validacion_temporal.csv`, `tabla_pronostico.csv`) |
| Dashboard: gráficas en PDF | `dashboard/dashboard_IAG_ENS_Corozal.pdf` y `outputs/figuras/*.pdf` |
| LLM: cuadro de interpretación estratégica | Cuadro del dashboard; prompt y respuesta en `dashboard/registro_llm.json` |
| GitHub: repositorio público con README | Este repositorio |

## 6. Estructura del repositorio

```
├── data/          Ficha de datos e identificadores (sin datos protegidos de Scopus)
├── notebooks/     Notebook reproducible integrado (secciones 0 a 8)
├── outputs/       Tablas (.csv) y figuras (.png y .pdf) generadas por el notebook
├── dashboard/     Dashboard HTML, versión PDF y registros del LLM
└── docs/actas/    Actas de revisión del grupo
```

## 7. Cómo reproducir

1. Abrir el notebook en Google Colab (enlace al inicio) con un entorno GPU T4.
2. Obtener el corpus según `data/README.md` y ubicarlo en la ruta de Google Drive indicada en la celda 2.1.
3. Ejecutar *Entorno de ejecución → Ejecutar todas*. Las cachés de Crossref, de la anotación con Gemini y de la interpretación del dashboard evitan repetir llamadas externas.

## 8. Uso de modelos de lenguaje en el análisis y revisión humana

**Componentes del análisis.**
- M3 del análisis de sentimiento: `google/gemini-3.6-flash` mediante `google.colab.ai`.
- Interpretación del dashboard: `google/gemini-3.5-flash-lite`. Se cambió de modelo porque `google.colab.ai` no permite fijar `max_output_tokens` y, tras la Fase 6, la reserva de cuota del modelo anterior excedía el saldo disponible (error 403).

**Controles aplicados al texto del LLM.**
1. Prompt anclado: el modelo solo recibe el JSON de cifras calculadas en el notebook, porque los errores factuales son un problema documentado en la generación de texto sobre visualizaciones (Hoque & Islam, 2024).
2. Verificación automática: cada número del texto se contrasta con ese JSON.
3. Dos iteraciones, ambas publicadas en `dashboard/registro_llm_v1.json` y `dashboard/registro_llm.json`.

La iteración 1 tenía cifras exactas, pero omitió el tema motor y recomendó temas subrepresentados en inicial y primaria. Por eso se refinó el prompt una sola vez (reglas 6 a 9). Esas reglas orientan qué debe cubrir el texto, no su conclusión. La iteración 2 pasó la verificación numérica (`verificado: true`) y se aceptó con la siguiente revisión humana:

| Defecto observado en la iteración 2 | Gravedad |
|---|---|
| Excede el límite de extensión (567 palabras frente a un máximo de 400) | Media |
| Filtra nombres de campos del JSON ("usado_en_decision", "R_mediana", "ip90") | Media |
| Repite una regla del prompt en lugar de aplicarla ("sin advertirlo previamente") | Baja |
| Errores de forma ("se sugiriere"; notación "[1,1, 1,65]") | Baja |
| No advierte que la razón de *formative assessment* descansa en 10 documentos | Media |

No se hizo una tercera iteración, para no ajustar el prompt hasta obtener un texto deseado, y el texto no se editó a mano, para preservar la trazabilidad.

## 9. Autoría y contribuciones (CRediT)

*[Pendiente de completar con las actas de revisión del grupo en `docs/actas/`.]*

## 10. Declaración de uso de inteligencia artificial

El grupo utilizó Claude (Anthropic) como asistente para el diseño metodológico, la redacción y prueba del código del notebook y la revisión de textos. Todas las decisiones analíticas y de diseño las tomó el grupo, y todas las salidas oficiales provienen de la ejecución del notebook en Google Colab por H. M. Contreras Royet. Los modelos de lenguaje que forman parte del análisis (Gemini y los modelos de Hugging Face de la sección 4) se documentan en el notebook y en la sección 8 de este README.

## 11. Antecedente

Este trabajo reutiliza el corpus, los parámetros y las salidas de la Fase 3 del mismo grupo (Contreras Royet et al., 2026), con origen declarado en cada sección.

## Referencias

Aria, M., & Cuccurullo, C. (2017). bibliometrix: An R-tool for comprehensive science mapping analysis. *Journal of Informetrics, 11*(4), 959–975. https://doi.org/10.1016/j.joi.2017.08.007

Contreras Royet, H. M., Beltrán Cortina, C. A., Calero Cayopare, A., Soto Baldiris Pacheco, I., & Vélez, G. A. (2026). *Inteligencia estratégica sobre la inteligencia artificial generativa en la formación docente: Bibliometría, análisis de sentimiento con BERT y un modelo de lenguaje local* [Informe académico inédito, curso 107071]. Universidad Nacional Abierta y a Distancia.

Decreto 1236 de 2020. Por el cual se adiciona el Capítulo 7 al Título 3, Parte 3, Libro 2 del Decreto 1075 de 2015. 14 de septiembre de 2020. Diario Oficial No. 51.437. https://www.funcionpublica.gov.co/eva/gestornormativo/norma_pdf.php?i=141999

Hake, R. R. (1998). Interactive-engagement versus traditional methods: A six-thousand-student survey of mechanics test data for introductory physics courses. *American Journal of Physics, 66*(1), 64–74. https://doi.org/10.1119/1.18809

Hattie, J., & Timperley, H. (2007). The power of feedback. *Review of Educational Research, 77*(1), 81–112. https://doi.org/10.3102/003465430298487

Hoque, E., & Islam, M. S. (2024). Natural language generation for visualizations: State of the art, challenges and future directions. *Computer Graphics Forum*. https://doi.org/10.1111/cgf.15266

Miao, F., & Cukurova, M. (2024). *AI competency framework for teachers*. UNESCO. https://doi.org/10.54675/ZJTE2084

Las referencias metodológicas completas del análisis están en la sección 8 del notebook.
