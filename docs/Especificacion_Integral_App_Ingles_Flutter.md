# Especificación funcional, pedagógica y técnica — Aplicación móvil de inglés (Flutter)

**Estado:** propuesta de diseño para validación institucional · **Versión del documento:** 1.0 · **Alcance:** cinco niveles, 40 unidades · **Destinatarios:** estudiantes, docentes y coordinación del Centro de Lenguas de la Universidad de La Guajira.

> **Trazabilidad:** Los cinco documentos `Guía Curricular Nivel 1.docx` a `Guía Curricular Nivel 5.docx` son la fuente de los títulos, la secuencia de unidades, los objetivos generales y los enfoques comunicativo/dialógico. `Mapa_Aprendizajes_Ingles_Niveles_1_a_5.md` contiene una propuesta previa de aprendizajes por unidad. **Todas las funciones digitales, reglas de juego, roles, umbrales y decisiones de tecnología descritas a continuación son propuestas de producto, no exigencias expresas de las guías.** Antes de publicar contenido como currículo oficial, debe validarlo la coordinación académica.

## 1. Decisiones de producto

1. **Sí, incluir docentes desde la primera versión.** Sin docente no hay asignación por grupo, retroalimentación humana ni seguimiento de evidencias; el aplicativo sería solo un juego autónomo.
2. **Una sola base académica y dos experiencias principales:** móvil para estudiantes; web adaptable para docentes y administración. Flutter puede soportar ambas.
3. **Primero aprender, luego jugar:** puntos y rachas motivan, pero no equivalen a una calificación académica.
4. **Currículo configurable:** las 40 unidades no se incrustan en código; se administran como contenido versionado.
5. **Primero una unidad completa y probada:** el piloto inicial será Inglés 1, unidad 01, con el ciclo de aprendizaje, evidencias y panel docente de principio a fin.
6. **La IA será complementaria:** no decide notas definitivas ni sustituye al docente; debe poder desactivarse.
7. **Diseño inclusivo y conectividad variable:** modo offline para actividades descargadas, sincronización posterior, interfaz clara y accesible.

## 2. Alcance curricular y progresión

Cada nivel contiene ocho unidades. Las guías declaran **64 horas de docencia directa + 128 de trabajo independiente = 192 horas por nivel**; la aplicación complementa estas actividades, sin sustituir automáticamente la docencia. El nivel de competencia MCER exacto de cada unidad **no debe presumirse** sin una matriz de alineación y validación.

### Nivel 1 — unidades oficiales

| Unidad | Título según guía |
|---|---|
| 01 | What’s your name? |
| 02 | Where are my keys? |
| 03 | Where are you from? |
| 04 | Is this coat yours? |
| 05 | What time is it? |
| 06 | I ride my bike to school. |
| 07 | Does it have a view? |
| 08 | Where do you work? |

### Nivel 2 — unidades oficiales

| Unidad | Título según guía |
|---|---|
| 01 | I always eat breakfast |
| 02 | What sports do you like? |
| 03 | I´m going to have a party |
| 04 | How do you feel? |
| 05 | How do I get there |
| 06 | I had a good time |
| 07 | Where Were you born? |
| 08 | Can I take a message? |

### Nivel 3 — unidades oficiales

| Unidad | Título según guía |
|---|---|
| 01 | Where are you from? |
| 02 | What do you do? |
| 03 | How much are these? |
| 04 | Do you play the guitar? |
| 05 | What and interesting family! |
| 06 | How often do you run? |
| 07 | We went dancing |
| 08 | How’s the neighborhood? |

### Nivel 4 — unidades oficiales

| Unidad | Título según guía |
|---|---|
| 01 | What does she look like? |
| 02 | Have you ever been there? |
| 03 | It’s a really nice city |
| 04 | It’s important to get rest |
| 05 | What would you like? |
| 06 | It’s the coldest city! |
| 07 | What are you doing later? |
| 08 | How have you changed? |

### Nivel 5 — unidades oficiales

| Unidad | Título según guía |
|---|---|
| 01 | Good Memories |
| 02 | Life in the City |
| 03 | Making Changes |
| 04 | Have You Ever Tried It? |
| 05 | Hit the Road! |
| 06 | Sure! I’ll Do It! |
| 07 | What Do You Use This For? |
| 08 | Time to Celebrate! |

**Ficha curricular obligatoria por unidad:** identificador, nivel, orden, título original, fuente y versión, objetivos, prerrequisitos, funciones comunicativas, vocabulario, gramática, lectura, escucha, habla, escritura, interacción, mediación cuando proceda, contexto cultural, recursos, actividades, evidencia final, rúbrica, adaptaciones de accesibilidad y criterios de logro. Los detalles de distribución por unidad propuestos en el mapa previo requieren validación docente.

## 3. Modelo pedagógico

### 3.1 Métodos y su aplicación

| Enfoque | Implementación concreta en la app | Evidencia de aprendizaje |
|---|---|---|
| Comunicativo (CLT) | Diálogos, toma de decisiones, intercambios con propósito | Respuesta pertinente en contexto |
| Dialógico (priorizado por las guías) | Preguntas abiertas, escucha, réplica, reflexión, interacción entre pares | Conversación y reflexión guiadas |
| Aprendizaje basado en tareas (TBLT) | Resolver una necesidad real: pedir direcciones, organizar una salida, entrevistar | Producto comunicativo terminado |
| Aprendizaje situado | Escenarios universitarios, laborales y cotidianos pertinentes | Transferencia a situaciones reales |
| Andamiaje gradual | Modelo → práctica guiada → práctica libre → producción | Autonomía progresiva |
| Recuperación activa y repetición espaciada | Recordatorios y repasos según historial de errores | Retención diferida |
| Evaluación formativa | Pistas graduadas, explicación del error, segundo intento | Mejora entre intentos |
| Microaprendizaje | Sesiones cortas y enfocadas, no como única estrategia | Progreso frecuente y verificable |
| Aprendizaje multimodal | Texto, audio, imagen y voz cuando aporten valor | Comprensión y producción por canal |
| Diferenciación | Refuerzos según habilidad y error; rutas de apoyo | Reducción de dificultades específicas |

### 3.2 Ciclo de siete etapas por unidad

1. **Discover:** situación inicial, activación de conocimientos y vocabulario en contexto.
2. **Learn:** explicación explícita breve, ejemplos correctos y contrastes de uso.
3. **Practice:** ejercicios guiados con retroalimentación por distractor y dificultad gradual.
4. **Listen:** audio con tareas de idea principal, detalles e inferencias apropiadas al nivel.
5. **Speak:** repetición, grabación y diálogo; práctica oral con alternativas accesibles.
6. **Write:** producción breve o extendida, revisión, reescritura y envío de evidencia.
7. **Challenge:** tarea integradora contextualizada y retroalimentación final.

**Regla pedagógica:** una unidad puede habilitar repaso sin impedir el acceso a recursos de apoyo; la aprobación formal y el desbloqueo de retos son configurables. No se bloquea la práctica por perder una racha.

### 3.3 Flujo de cada lección

Objetivo visible → ejemplo contextualizado → intento inicial → retroalimentación específica → práctica variada → tarea aplicada → autoevaluación → repaso programado. Registrar intentos, errores conceptuales y tiempo activo (no solo tiempo con la pantalla abierta).

## 4. Actividades interactivas y minijuegos

| Tipo | Interacción | Competencia | Regla de calidad |
|---|---|---|---|
| Word Match | Relacionar palabra–imagen–audio | Vocabulario | Distractores plausibles |
| Sentence Builder | Ordenar tarjetas para crear oraciones | Sintaxis | Aceptar variantes correctas previstas |
| Listening Detective | Escuchar y seleccionar información | Listening | Audio repetible y transcripción posterior |
| Grammar Quest | Resolver decisiones en escenarios | Gramática en uso | Explicar por qué cada alternativa falla |
| Conversation Simulator | Elegir o producir turnos de diálogo | Interacción | Coherencia pragmática, no solo forma |
| Vocabulary Memory | Recuperar expresiones sin pistas | Retención | Repaso espaciado |
| Picture Description | Describir escenas oralmente o por escrito | Speaking/Writing | Rúbrica por contenido y claridad |
| Role-play | Simular entrevista, compra o solicitud | Función comunicativa | Múltiples rutas válidas |
| Story Branch | Elegir acciones que cambian una historia | Lectura/decisión | Consecuencias comprensibles |
| Error Detective | Detectar y corregir un error contextual | Edición | No penalizar formas válidas alternativas |
| Pronunciation Lab | Escuchar, grabar y comparar | Pronunciación | No confundir transcripción con fonética |
| Mission Project | Crear audio, póster, texto o diálogo | Integración | Evaluación por rúbrica |

**Banco de ítems:** cada pregunta tendrá objetivo, habilidad, dificultad, respuesta(s) válida(s), distractores, retroalimentación por opción, pista, audio/imagen con licencias y estado de revisión. Para actividades abiertas, evaluar mediante rúbrica, no coincidencia literal.

## 5. Gamificación responsable

- **XP:** experiencia por práctica significativa; límites para impedir farmear puntos repitiendo ítems triviales.
- **Monedas cosméticas:** canjeables por avatares, marcos y temas; nunca por aprobar o comprar notas.
- **Insignias:** logros de habilidades verificables (por ejemplo, completar una tarea oral).
- **Misiones diarias/semanales:** objetivos realistas y opcionales, ajustados a la carga académica.
- **Mapa de progreso:** desbloqueo gradual de misiones, con rutas de refuerzo visibles.
- **Rachas flexibles:** celebración de constancia sin castigos, ansiedad ni mensajes culpabilizadores.
- **Retos cooperativos:** metas por equipos que premian contribución, no solo rapidez.
- **Desafíos entre pares:** optativos y basados en participación; evitar clasificaciones públicas de bajo rendimiento.
- **Narrativa:** exploración de escenarios y personajes, sin desplazar los objetivos lingüísticos.
- **Retroalimentación inmediata:** pistas y explicaciones, no solo confeti o sonidos.
- **Personalización:** avatar, preferencias visuales y metas personales.

**Separación obligatoria:** `XP != dominio`, `monedas != calificación`, `racha != asistencia`, `ranking != competencia lingüística`. Docente y coordinación configuran si una mecánica se usa en su curso.

## 6. Roles, permisos e interacciones

### 6.1 Roles

| Rol | Puede | No puede |
|---|---|---|
| Visitante | Ver demostración limitada y políticas | Acceder a cursos, perfiles o resultados ajenos |
| Estudiante | Inscribirse por invitación, estudiar, entregar, consultar notas y feedback, pedir revisión | Modificar contenidos oficiales, notas o permisos |
| Docente | Gestionar sus grupos, asignar actividades, revisar evidencias, calificar con rúbrica, enviar retroalimentación, ver analítica de sus estudiantes | Consultar otros grupos sin autorización, cambiar currículo institucional publicado |
| Coordinador académico | Gestionar oferta, docentes, asignaciones, versiones curriculares, reportes agregados y reglas académicas | Leer datos personales innecesarios ni eludir auditoría |
| Administrador técnico | Configurar servicios, seguridad, respaldo, monitoreo y soporte | Alterar notas académicas sin procedimiento autorizado |
| Autor/revisor de contenido (permiso adicional) | Crear borradores, revisar ítems y solicitar publicación | Publicar sin flujo de aprobación si no está autorizado |

**Modelo:** control de acceso por rol (RBAC) + alcance por institución/sede/curso/grupo; una persona puede ser docente y estudiante en contextos distintos. Las operaciones sensibles requieren autorización en servidor y auditoría.

### 6.2 Interacciones estudiante ↔ aplicación

Registro/invitación → aceptación de políticas → diagnóstico → curso asignado → lección → juego → feedback → tarea oral/escrita → revisión → progreso → siguiente actividad. Puede consultar sus datos, descargar contenidos, gestionar notificaciones y solicitar corrección.

### 6.3 Interacciones docente ↔ estudiante

Asignar misión o tarea; publicar instrucciones y fecha; responder dudas; revisar audios/textos; retroalimentar por rúbrica; permitir reentrega; programar refuerzo; emitir avisos al grupo; consultar avance individual. **Mensajería moderada y académica**, sin chat abierto anónimo ni exposición pública de datos personales.

### 6.4 Interacciones coordinación ↔ docentes

Aprobar materiales, distribuir grupos, publicar currículo versionado, supervisar cobertura, revisar alertas y consultar informes por nivel, sede y cohorte.

### 6.5 Interacciones entre estudiantes

Retos cooperativos, pares de conversación asignados o aprobados por docente, comentarios guiados y revisión entre pares con rúbrica; activar gradualmente y con moderación. No habilitar mensajes privados libres en la versión inicial.

## 7. Evaluación, dominio y calificaciones

- **Diagnóstica:** no promocional; identifica fortalezas y necesidades.
- **Formativa:** feedback inmediato, intentos y rutas de refuerzo.
- **Sumativa:** retos y entregas con rúbricas; docente valida producciones abiertas.
- **Por habilidad:** vocabulario, gramática, lectura, escucha, producción oral, interacción oral y escritura, evitando un promedio opaco.
- **Criterios configurables:** porcentajes, intentos, fechas, rúbricas y recuperación por grupo; no asumir un 80 % institucional.
- **Integridad:** banco aleatorio, variantes equivalentes, historial de intentos, límites de tiempo solo cuando sean pertinentes, revisión humana.
- **Transparencia:** estudiante ve qué se evalúa, evidencias y criterios; puede solicitar revisión.
- **Exportación:** CSV/XLSX de resultados autorizados, sin alterar plataformas oficiales ni publicar notas automáticamente.

## 8. Adaptación y tutor de IA

**Motor inicial basado en reglas:** identifica errores por objetivo y habilidad; prioriza práctica de baja competencia, mezcla repaso y contenido nuevo, programa recuperación espaciada, muestra progreso explicado. No inferir niveles MCER certificados de un único quiz.

**IA opcional en fase posterior:** conversación por escenarios curriculares, pistas, ejemplos, reformulación, práctica de escritura y simulación de roles. Debe recibir nivel, unidad, objetivos y restricciones; registrar uso; filtrar respuestas inadecuadas; limitar costos y permitir reporte de errores. No entrenar modelos con trabajos estudiantiles sin autorización pertinente. La evaluación automática de habla debe distinguir **reconocimiento de palabras** de **evaluación fonética especializada**; ninguna puntuación automática será definitiva sin validación apropiada.

## 9. Pantallas y navegación

**Estudiante (móvil):** bienvenida, acceso, consentimiento, diagnóstico, inicio, mapa de cinco niveles, mapa de unidad, lección, minijuego, reproductor de audio, grabación, escritura, reto final, resultados, repaso, misiones, logros, perfil, accesibilidad, descargas, notificaciones, ayuda y privacidad.

**Docente (web adaptable):** acceso, tablero de grupos, listado de estudiantes, plan de unidades, asignaciones, calendario, revisión de entregas, rúbricas, libro de resultados, analítica por habilidad, alertas, banco de actividades autorizadas, avisos y exportaciones.

**Coordinación:** cursos, sedes, grupos, docentes, catálogo curricular, aprobación y publicación de versiones, métricas institucionales y auditoría académica.

**Administración técnica:** usuarios/roles, configuración, seguridad, incidentes, colas de sincronización, costos y estado de servicios.

## 10. Modelo de datos mínimo

`users`, `profiles`, `roles`, `memberships`, `institutions`, `campuses`, `courses`, `groups`, `enrollments`, `curriculum_levels`, `curriculum_units`, `learning_objectives`, `lessons`, `activities`, `items`, `item_options`, `media_assets`, `content_versions`, `assignments`, `attempts`, `responses`, `feedback`, `submissions`, `rubrics`, `rubric_scores`, `grades`, `skill_mastery`, `review_schedule`, `xp_ledger`, `badges`, `user_badges`, `missions`, `notifications`, `sync_events`, `consents`, `audit_logs`.

**Relaciones clave:** un grupo pertenece a un curso; un estudiante tiene matrícula por grupo; una actividad apunta a objetivos curriculares; cada intento preserva versión del ítem; cada nota tiene rúbrica, autor y trazabilidad. Identificadores estables; fechas en UTC y presentación en zona local. Prohibir eliminación silenciosa de evidencias calificadas.

## 11. Arquitectura Flutter propuesta

- **Cliente:** Flutter/Dart, Riverpod (estado), go_router (rutas), diseño adaptable y accesible.
- **Estructura modular:** `auth`, `curriculum`, `learning`, `games`, `assessment`, `teacher`, `gamification`, `offline`, `analytics`, `admin`.
- **Backend inicial:** Firebase Authentication, Firestore, Cloud Storage, Cloud Functions y FCM, sujeto a revisión de costos y políticas institucionales.
- **Offline:** almacenamiento local (Drift/SQLite), paquetes descargables con versión, cola de eventos idempotentes, reconciliación y avisos de conflicto.
- **Multimedia:** audio comprimido y subtitulado, imágenes optimizadas, grabaciones con controles de permiso y retención.
- **IA:** servidor intermediario; jamás claves de API embebidas en el APK.
- **Observabilidad:** errores, latencia, tasa de sincronización, consumo de almacenamiento y gasto por servicio.
- **Despliegue:** ambientes separados de desarrollo, pruebas y producción; CI/CD, pruebas automatizadas y versiones controladas.

### Estructura de proyecto sugerida

```text
lib/
  app/                 # rutas, tema, localización, arranque
  core/                # errores, permisos, red, almacenamiento
  features/
    auth/
    curriculum/
    learning/
    games/
    assessment/
    gamification/
    teacher/
    coordinator/
    offline/
  shared/              # widgets y modelos reutilizables
```

## 12. Accesibilidad, privacidad y seguridad

- Contraste suficiente, tipografía escalable, lectores de pantalla, controles grandes, navegación por teclado en web y evitar depender exclusivamente de color o sonido.
- Subtítulos y transcripciones para audio; alternativas a grabar voz cuando corresponda.
- Español como idioma de navegación inicial; inglés como idioma de aprendizaje; soporte futuro para otras lenguas de interfaz si se valida.
- Aplicar principios de minimización, finalidad, consentimiento y derechos de titulares bajo la normativa colombiana de protección de datos personales (incluida Ley 1581 de 2012 y reglamentación aplicable); revisión jurídica institucional antes del despliegue.
- Reglas de seguridad en backend, aislamiento de grupos, validación de archivos, control de tasas, copias de seguridad, cifrado en tránsito y auditoría de cambios de notas y permisos.
- Política de retención para grabaciones, tareas, analítica y logs; borrado/exportación sujetos a obligaciones académicas.
- Si se incorporan menores, diseñar salvaguardas específicas y autorización pertinente antes de habilitar su registro.

## 13. Requisitos no funcionales y métricas de aceptación

**Objetivos de diseño (a verificar con pilotos, no garantías):** apertura de lecciones descargadas sin red; sincronización sin pérdida ni duplicados; interfaz usable en Android de gama media; actividades básicas que respondan con fluidez; recuperación ante cierres; protección de notas y archivos. Definir presupuestos medibles de rendimiento tras probar dispositivos reales.

**Métricas educativas:** finalización de tareas, mejora pre/post, retención de vocabulario a 7/30 días, precisión por objetivo, calidad de evidencias orales y escritas según rúbrica, participación sostenida y accesibilidad efectiva. **Métricas de producto:** usuarios activos, fallos, sincronizaciones, consumo de datos, tiempo de carga y costo por estudiante. No usar tiempo de pantalla como sustituto de aprendizaje.

## 14. Plan por fases y prioridades

| Fase | Entregables | Criterio de salida |
|---|---|---|
| 0. Diseño | Validación de mapa curricular, historias de usuario, prototipo de pantallas, modelo de datos, política de evaluación | Aprobación pedagógica y técnica |
| 1. MVP | Acceso por roles, grupo docente, Inglés 1 unidad 01, ciclo de siete etapas, 4 minijuegos, entrega, rúbrica, progreso y feedback | Estudiante completa unidad y docente evalúa sin pasos manuales externos |
| 2. Currículo | Gestor de contenido y publicación versionada, 40 unidades con recursos revisados, más juegos, reportes | Cobertura curricular revisada por docentes |
| 3. Inteligencia | Refuerzo adaptativo, conversación con IA opcional, práctica oral mejorada | Mejora educativa y costo verificados en piloto |
| 4. Escala | Offline robusto, cooperación, analítica longitudinal, integraciones institucionales autorizadas | Seguridad, accesibilidad y operación aprobadas |

**No incluir en el MVP:** ranking global, chat privado entre estudiantes, IA de calificación definitiva, compra de monedas, funciones sociales abiertas o generación automática de todo el currículo sin revisión.

## 15. Historias de usuario críticas

1. Como estudiante, quiero ver la unidad de mi grupo para practicar los objetivos correctos.
2. Como estudiante, quiero recibir una explicación específica de mi error y reintentarlo.
3. Como estudiante, quiero descargar una lección y sincronizar mi progreso después.
4. Como estudiante, quiero conocer mi rúbrica y pedir revisión de una calificación.
5. Como docente, quiero asignar una actividad a un grupo y revisar sus entregas.
6. Como docente, quiero escuchar un audio, dejar comentarios y calificar por criterio.
7. Como docente, quiero detectar qué objetivo presenta más errores sin revisar alumno por alumno.
8. Como coordinador, quiero aprobar una versión de unidad antes de publicarla.
9. Como administrador, quiero limitar accesos y auditar cambios sensibles.
10. Como autor de contenido, quiero actualizar una pregunta sin alterar la evidencia histórica de intentos.

## 16. Pruebas de aceptación esenciales

- **Acceso:** estudiante A no puede consultar respuestas o notas del estudiante B; docente solo ve grupos autorizados.
- **Currículo:** cada **nivel** tiene ocho unidades; validar exactamente 40 unidades y su orden.
- **Aprendizaje:** cada unidad tiene objetivos, recursos, práctica, tarea comunicativa y evaluación trazable.
- **Juego:** repetir indefinidamente una pregunta no permite aprobar sin demostrar competencia.
- **Notas:** la modificación conserva autor, fecha, valor anterior, valor nuevo y motivo.
- **Offline:** dos envíos repetidos del mismo evento no generan dos notas ni dos recompensas.
- **Contenido:** una edición publicada no cambia retrospectivamente el texto de preguntas ya contestadas.
- **Accesibilidad:** actividades fundamentales operan con texto alternativo, subtítulos y navegación accesible.
- **IA:** el fallo o apagado del servicio no bloquea el curso básico.
- **Calidad:** revisar ítems para eliminar ambigüedades y alternativas igualmente válidas.

## 17. Riesgos y mitigaciones

| Riesgo | Mitigación |
|---|---|
| Atribuir a la guía contenidos que no detalla | Marcar como propuesta y aprobar matriz por unidad |
| Complejidad y costo de IA/voz | Lanzamiento sin dependencia de IA; cuotas y monitoreo |
| Gamificación superficial | Vincular logros a objetivos y evidencias |
| Brecha digital | Offline, multimedia ligera y dispositivos de prueba |
| Exposición de datos | Permisos por grupo, minimización y auditoría |
| Sobrecarga docente | Rúbricas reutilizables, filtros y retroalimentación asistida |
| Calidad desigual de preguntas | Revisión pedagógica y pruebas con usuarios |
| Falta de evidencia de efectividad | Piloto con diagnóstico y evaluación posterior comparables |

## 18. Decisiones pendientes antes de programar

- Confirmar nombre oficial, identidad visual y titularidad institucional del aplicativo.
- Confirmar si se usará solo en Centro de Lenguas o también en cursos curriculares.
- Definir el sistema oficial de calificaciones, pesos y reglas de promoción; la app no los presume.
- Validar matriz de resultados y actividades de las 40 unidades con docentes responsables.
- Definir política de cuentas, matrícula, integración con Akumaja y uso de correos institucionales.
- Confirmar presupuesto de hosting, audio, almacenamiento, IA y soporte.
- Aprobar tratamiento de datos, permisos de grabación y tiempos de retención.
- Seleccionar dispositivos Android de referencia y alcance real de iOS.

## 19. Definición de terminado (Definition of Done)

Una funcionalidad está terminada únicamente si: (1) satisface un objetivo de usuario y aprendizaje; (2) tiene criterios de aceptación y pruebas; (3) respeta permisos; (4) registra los eventos necesarios sin exponer datos; (5) funciona con errores de red manejados; (6) es accesible; (7) tiene contenido y retroalimentación revisados; (8) cuenta con documentación y puede mantenerse.

---

**Documentos relacionados:** `Guía Curricular Nivel 1.docx` … `Guía Curricular Nivel 5.docx`; `Mapa_Aprendizajes_Ingles_Niveles_1_a_5.md`.
