# Ficha de datos

| Campo | Detalle |
|---|---|
| Fuente | Scopus (acceso institucional UNAD) |
| Fecha de exportación | 13 de noviembre de 2026 |
| Registros | 1604 exportados; 1422 tras la depuración por pertinencia |
| Periodo | 2022–2026 (2026 incompleto) |
| Tipos | Article, Conference paper, Review |
| Idiomas | Inglés y español |
| Origen | Fase 3 del mismo grupo (bitácora de búsqueda y protocolo de depuración documentados) |

## Ecuación de búsqueda

```
TITLE-ABS-KEY ( ( "generative artificial intelligence" OR "generative AI" OR "GenAI" OR "ChatGPT" OR "large language model*" OR "LLM" OR "LLMs" OR "AI chatbot*" OR "GPT-4" OR "conversational AI" ) AND ( "teacher education" OR "teacher training" OR "teacher preparation" OR "pre-service teacher*" OR "preservice teacher*" OR "student teacher*" OR "prospective teacher*" OR "initial teacher education" OR "teacher professional development" OR "in-service teacher*" OR "teacher educator*" ) ) AND ( LIMIT-TO ( DOCTYPE,"ar" ) OR LIMIT-TO ( DOCTYPE,"re" ) OR LIMIT-TO ( DOCTYPE,"cp" ) ) AND ( LIMIT-TO ( LANGUAGE,"English" ) OR LIMIT-TO ( LANGUAGE,"Spanish" ) ) AND PUBYEAR > 2021 AND PUBYEAR < 2027
```

## Publicación del archivo (decisión del grupo: opción B)

Las condiciones de uso de Scopus restringen la redistribución pública de sus registros. Por eso:

- El CSV completo (con resúmenes y referencias) **no se publica**. Se carga en el notebook desde Google Drive (`MyDrive/UNAD_107071_Fase4/data_privada/`) y se entrega al tutor por el campus.
- Este repositorio publica `corpus_doi_fechas.csv`: DOI, año de Scopus y fecha de publicación obtenida de Crossref.
- Huella MD5 del CSV depurado: `326140963f66dc906e9477a82b00efd4`.
