# Encuestas sobre ChatGPT (Sonora, México) 2024–2025 — Bases de datos (ES)

Este repositorio contiene bases de datos de encuestas **anonimizadas** sobre el uso de **ChatGPT y otras herramientas de IA generativa** en el ámbito educativo en Sonora, México (2024–2025). Incluye respuestas de:

- **Estudiantes** (preparatoria y universidad), y
- **Docentes** (preparatoria y universidad).

> Nota: En este repositorio trabajamos con las **bases en español**. Si existe una carpeta/versión en inglés, se trata de una traducción para facilitar reutilización internacional (ver “Transparencia sobre traducción al inglés”).

---

## Archivos incluidos (exportaciones originales en español)

- `Encuestas preparatoria y universidades uso de Chatgpt 2025 - Universidad_preparatoria estudiantes GITHUB.csv`
  **Encuesta de estudiantes** (preparatoria + universidad), base combinada.

- `Formulario_ Experiencia de maestro con ChatGPT prepa2 - Maestros Preparatoria ChatGPT GITHUB.csv`
  **Encuesta de docentes de preparatoria**.

- `Formulario_ Experiencia de maestro con ChatGPT UNIVERSIDAD (Responses) - Maestros universidad chatgpt GITHUB.csv`
  **Encuesta de docentes de universidad**.

---

## Privacidad, ética y uso responsable (aviso de protección de datos)

### Prohibición de reidentificación
Las y los usuarios **no deben intentar reidentificar** a participantes, escuelas o grupos, ni vincular respuestas con fuentes externas con fines de identificación.

### Precaución con respuestas abiertas (texto libre)
Las preguntas abiertas pueden incluir accidentalmente detalles personales o contextuales. Si detectas información potencialmente identificable:
- no la redistribuyas,
- evita citarla textualmente de forma que identifique a alguien,
- prioriza la **paráfrasis** y el **reporte agregado**.

### No usar para decisiones sobre individuos
Estos datos **no** deben usarse para evaluar o perfilar estudiantes/docentes a nivel individual, sustentar acciones disciplinarias, ni tomar decisiones institucionales que afecten a una persona específica.

### Cumplimiento legal/ético
Las y los usuarios son responsables de cumplir con normativas aplicables de privacidad/protección de datos y lineamientos institucionales de investigación con participantes humanos.

---

## Diccionario de datos / Codebook (Español)

### Convenciones compartidas
- **Valores faltantes:** celdas vacías indican no respuesta.
- **Escalas:** cuando la pregunta lo indica, se usan escalas **0–10**.
- **Texto abierto:** se conserva tal como fue capturado (sin corrección ortográfica ni traducción).

---

# 1) Base de estudiantes (Preparatoria + Universidad)
**Archivo:** `Encuestas preparatoria y universidades uso de Chatgpt 2025 - Universidad_preparatoria estudiantes GITHUB.csv`
**Unidad de análisis:** Respuesta individual de estudiante.

## Variables (según columnas del CSV)

### Metadatos
- **Timestamp**: fecha/hora de envío de la encuesta.
- **Year**: año de envío.
- **Month**: mes de envío.
- **tipo_institucion_actual**: nivel actual (`preparatoria` / `universidad`).
- **Sexo**: sexo/género reportado (según opciones del formulario).
- **Ciudad**: ciudad como la escribió el/la participante.

### Uso y adopción
- **¿Has utilizado alguna vez un asistente digital como ChatGPT?**
- **¿Qué asistentes digitales has utilizado?** (lista/texto libre)
- **¿Qué porcentaje de tus tareas que requieren textos realizas utilizando ChatGPT?**

### Percepción, aprendizaje y prácticas (selección de columnas)
- **1. ¿Has utilizado ChatGPT para ayudarte en tus tareas escolares?**
- **4. ¿Del 0 al 10, qué tanto confías en la precisión de los contenidos generados por ChatGPT?** (0–10)
- **7. En una escala del 0 al 10, ¿qué tanto has aprendido…?** (0–10)
- **8. ¿Se ha incrementado tu productividad utilizando ChatGPT?**
- **9. ¿Has utilizado ChatGPT para mejorar tu comprensión…?**
- **9.2. ¿A quién prefieres hacerle preguntas cuando tienes dudas?** (texto libre)
- **10. ¿Sueles leer las respuestas generadas por ChatGPT o simplemente las copias tal cual?**
- **11. En caso de modificar las respuestas… ¿cuánto las modificas?**
- **12. ¿Complementas las respuestas generadas por ChatGPT con tus propias ideas?**
- **25. ¿Cuánto tiempo estimas que te ahorra el uso de ChatGPT?**
- **27. ¿Tienes conocimiento sobre las implicaciones éticas del uso de ChatGPT…?**

---

# 2) Base de docentes de preparatoria
**Archivo:** `Formulario_ Experiencia de maestro con ChatGPT prepa2 - Maestros Preparatoria ChatGPT GITHUB.csv`
**Unidad de análisis:** Respuesta individual de docente.

## Variables (según columnas del CSV)
- **Timestamp**
- **Sexo**
- **Ciudad de residencia**

### Uso docente de IA
- **¿Ha utilizado ChatGPT o alguna otra herramienta de IA similar para generar material didáctico…?**
- **¿Utiliza ChatGPT para sus labores docentes?**
- **En caso de utilizar ChatGPT… ¿Cómo lo utiliza?** (texto libre)

### Percepciones sobre uso por estudiantes
- **¿Cree que el uso de ChatGPT por parte de los estudiantes afecta negativamente…?**
- **¿Cree que el uso de ChatGPT puede ser beneficioso…?**
- **¿Considera que el uso de ChatGPT… podría afectar su desarrollo profesional futuro?**
- **Por favor, explique su respuesta anterior** (texto libre)

---

# 3) Base de docentes de universidad
**Archivo:** `Formulario_ Experiencia de maestro con ChatGPT UNIVERSIDAD (Responses) - Maestros universidad chatgpt GITHUB.csv`
**Unidad de análisis:** Respuesta individual de docente.

## Variables (según columnas del CSV)
- **Timestamp**
- **Sexo**
- **Ciudad de residencia**

### Uso docente de IA
- **¿Ha utilizado ChatGPT o alguna otra herramienta de IA similar para generar material didáctico…?**
- **¿Utiliza ChatGPT para sus labores docentes?**
- **En caso de utilizar ChatGPT… ¿Cómo lo utiliza?** (texto libre)

### Percepciones sobre uso por estudiantes
- **¿Cree que el uso de ChatGPT por parte de los estudiantes afecta negativamente…?**
- **¿Considera que el uso de ChatGPT… para la realización de tareas podría afectar su desarrollo profesional futuro?**
- **Por favor, explique su respuesta anterior** (texto libre)

### Campos adicionales del export
- **Consentimiento** (texto de autorización, si aparece como columna en el export)
- **Column 54** (columna adicional del export; se conserva por completitud)

---

## Transparencia sobre traducción al inglés (si aplica)
En caso de que el repositorio incluya también versiones en inglés, dichas tablas se generaron con apoyo de **ChatGPT como herramienta de traducción** para:
- traducir **encabezados** y **opciones categóricas cerradas** (Sí/No, rangos, etc.),
- y **preservar sin traducción** las respuestas abiertas (texto libre) para evitar distorsión.

---

## Cita sugerida
Si utilizas estos datos, por favor cita este repositorio.

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.18626800.svg)](https://doi.org/10.5281/zenodo.18626800)
