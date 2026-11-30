# Inteligencia estratégica sobre la IA generativa en la formación docente

Dashboard de inteligencia de negocios para orientar el diseño del seminario de inteligencia artificial de 40 horas de la **Escuela Normal Superior de Corozal** (Sucre, Colombia).

| Campo | Detalle |
|---|---|
| Curso | Métodos Cuantitativos y Cualitativos para los Negocios (107071) |
| Institución | Universidad Nacional Abierta y a Distancia (UNAD) — ECACEN — Maestría en Administración de Organizaciones |
| Actividad | Fase 4 – Diseño y construcción de dashboard de inteligencia de negocios |
| Periodo | 23 de noviembre – 6 de diciembre de 2026 |
| Estado | En construcción (F3: entorno) |

## 1. Problemática de negocio

La Escuela Normal Superior de Corozal forma docentes de educación inicial, preescolar y básica primaria (Decreto 1236 de 2020). Diseñó un seminario de IA de 40 horas para su ciclo complementario, aplazado sin fecha, y debe decidir su **alcance** y su **foco temático** antes de la primera cohorte.

**Pregunta de análisis.** ¿Qué tendencia de crecimiento, qué estructura temática y qué tono valorativo presenta la producción científica sobre IA generativa en la formación docente entre 2022 y 2026, y qué implican para el foco temático, el alcance y la modalidad de implementación del seminario?

**Alternativas de decisión:** D1 integrar a escala · D2 pilotar y documentar · D3 postergar el uso instrumental.

Las hipótesis (H1–H5) y los criterios de decisión se registraron el **30 de noviembre de 2026, antes de ejecutar el análisis** (ver la sección 0.1 del notebook).

## 2. Flujo analítico

| Paso de la guía | Método | Ubicación |
|---|---|---|
| 2. Entorno | Google Colab, Python y R (rpy2) | `notebooks/` §1 |
| 3. Datos | CSV exportado de Scopus | `notebooks/` §2, `data/README.md` |
| 5. Bibliometría | bibliometrix (R) | §3 — pendiente |
| 6. Sentimiento | Comparación de dos métodos contra 60 etiquetas humanas | §4 — pendiente |
| 7. Tendencia y predicción | Densidades de probabilidad y ML con validación temporal | §5 — pendiente |
| 8. Dashboard | HTML interactivo (Plotly) y figuras en PDF; interpretación con LLM | `dashboard/` — pendiente |
| 9–10. Estrategias y KPI | Vinculados a hallazgos | §7 — pendiente |

## 3. Estructura del repositorio

```
├── data/          Ficha de datos e identificadores (sin datos protegidos de Scopus)
├── notebooks/     Notebook reproducible integrado
├── outputs/       Tablas y figuras generadas por el notebook
├── dashboard/     Dashboard HTML y figuras en PDF
└── docs/actas/    Actas de revisión del grupo
```

## 4. Cómo reproducir

1. Abrir `notebooks/fase4_dashboard_IAG_ENS_Corozal.ipynb` en Google Colab.
2. Obtener el corpus según `data/README.md`.
3. Ejecutar las celdas en orden (*Entorno de ejecución → Ejecutar todas*).

## 5. Autoría y contribuciones (CRediT)

*Se completa al cierre, con base en las actas de `docs/actas/`.*

## 6. Declaración de uso de inteligencia artificial

*Se completa al cierre:* asistente de diseño metodológico, código y revisión; modelo de lenguaje usado para la interpretación del dashboard, con el prompt completo.

## 7. Antecedente

Este trabajo reutiliza el corpus, los scripts y las salidas de la Fase 3 del mismo grupo (Contreras Royet et al., 2026), con origen declarado en cada sección.

## Referencias

Contreras Royet, H. M., Beltrán Cortina, C. A., Calero Cayopare, A., Soto Baldiris Pacheco, I., & Vélez, G. A. (2026). *Inteligencia estratégica sobre la inteligencia artificial generativa en la formación docente: Bibliometría, análisis de sentimiento con BERT y un modelo de lenguaje local* [Informe académico inédito, curso 107071]. Universidad Nacional Abierta y a Distancia.

Decreto 1236 de 2020. Por el cual se adiciona el Capítulo 7 al Título 3, Parte 3, Libro 2 del Decreto 1075 de 2015. 14 de septiembre de 2020. Diario Oficial No. 51.437. https://www.funcionpublica.gov.co/eva/gestornormativo/norma_pdf.php?i=141999
