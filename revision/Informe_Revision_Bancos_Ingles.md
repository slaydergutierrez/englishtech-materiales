# Informe de revisión pedagógica y exportación JSON

## Alcance verificado
- **40 unidades** examinadas, **1200 actividades** detectadas y exportadas.
- Distribución por etapa: Challenge: 80, Discover: 120, Grammar: 200, Learn: 80, Listening: 160, Practice: 80, Reading: 120, Refuerzo: 40, Speaking: 120, Vocabulary: 120, Writing: 80.
- Los 40 documentos se conservaron sin modificación; cada registro JSON incluye su fragmento original.
- El análisis es una **auditoría automática preliminar**, no una validación docente integral.

## Hallazgos
- **Repetición de plantilla:** 30 consignas distintas aparecen 15 veces o más; se recomienda diversificar actividades, textos y escenarios.
- **Autocorrección incompleta:** los campos de respuestas abiertas, rúbricas y múltiples subpreguntas requieren normalización específica.
- **Unidad 1 del nivel 1:** usa tablas y formatos distintos; sus 30 actividades se preservaron en Markdown íntegro, pero no se pueden convertir con seguridad a preguntas autocorregibles sin un trabajo adicional.
- **Multimedia:** los guiones no son archivos de audio; las ilustraciones y grabaciones siguen pendientes.
- **Distractores:** revisar coherencia, unicidad de respuesta y distribución de opciones correctas.
- **Progresión:** revisar con docentes que la complejidad, el léxico y la evidencia realmente aumenten de nivel a nivel.
- **Trazabilidad:** las unidades corresponden a títulos institucionales, pero las actividades son propuestas originales; no deben atribuirse a las guías.

## Dictamen
**Apto como material de trabajo para desarrollo y revisión; no apto todavía para publicación ni para calificación automática en producción.**

## Plan de corrección priorizado
1. **Crítico:** completar claves únicas, separar subpreguntas y comprobar correspondencia entre pregunta y respuesta.
2. **Alto:** producir y verificar audios, normalizar interacciones y validar rúbricas.
3. **Medio:** corregir repetición excesiva de textos, aumentar diversidad de distractores y contextualizar los ejercicios.
4. **Antes de lanzamiento:** revisión curricular de los cinco niveles, pruebas con estudiantes, seguridad y accesibilidad.

## Entregables
- 40 JSON por unidad.
- Un JSON Schema de contrato preliminar.
- CSV de incidencias.
- Resumen estadístico.
