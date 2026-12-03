# Exportación estructurada de bancos de inglés para Flutter

**Estado: BORRADOR, NO PUBLICABLE.** Se preserva el contenido original de cada actividad en `source_markdown` para evitar pérdida de información. Los campos estructurados son una extracción automática, **no** ejercicios validados.

## Contenido
- `N1_U01.json` a `N5_U08.json`: 40 unidades, 30 registros por unidad.
- `resumen_validacion.json`: estadísticas y hallazgos.
- `hallazgos_revision.csv`: incidencias por actividad.
- `modelo_actividad.schema.json`: contrato de datos preliminar.

## Reglas de integración
1. No importar directamente como actividades visibles al estudiante; todos los registros tienen `review_status=pending_pedagogical_review`.
2. `source_markdown` es el registro íntegro; algunos campos pueden estar vacíos, sobre todo en N1U01 (formato especial con tablas).
3. `grading_mode` indica una **hipótesis de procesamiento**, no habilita corrección automática.
4. Para `Listening` se requiere audio real, sincronización, transcripción oculta hasta responder y licencia de uso.
5. Para `Speaking` y escritura abierta, aplicar rúbrica y revisión docente; no calificar pronunciación solo con STT.
6. Para opción múltiple, convertir las alternativas a objetos individuales con IDs, comprobar que haya una única respuesta válida y aleatorizar la posición.
7. Antes de publicación: revisión lingüística por nivel, pruebas de accesibilidad, consentimiento y minimización de datos, pruebas con estudiantes y docentes.
8. Las 40 unidades incluyen actividades repetitivas de plantilla; la conversión a JSON **no corrige** su calidad pedagógica.

## Próximo paso técnico
Elegir 1 unidad, normalizar cada pregunta a un esquema de interacción específico (multiple_choice, matching, drag_order, audio_choice, open_text, recording, etc.), asociar recursos multimedia y escribir pruebas automatizadas del motor Flutter.
