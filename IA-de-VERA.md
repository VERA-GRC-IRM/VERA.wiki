# IA de VERA

El asistente permite consultar expedientes y realizar operaciones habituales desde una conversación. Se abre desde cualquier pantalla autenticada con **Preguntar a VERA** o `Ctrl+Alt+K` (`⌘+Option+K` en Mac). `Ctrl+K` abre la búsqueda superior: al escribir una pregunta completa, se puede llevar al chat como borrador sin cambiar de pantalla. El texto no se envía hasta que la persona lo confirma dentro de la conversación.

La IA usa la identidad y los permisos de quien inició sesión. El modelo puede redactar respuestas, pero **no decide permisos, no aprueba por sí solo y no escribe directamente en Supabase**. Las acciones reconocidas pasan por los servicios de negocio del servidor.

## Qué se puede hacer

| Área | Experiencia en la conversación | Condición |
| --- | --- | --- |
| Portafolio | Consultar y recorrer auditorías, propuestas, riesgos, controles, hallazgos y pendientes; solicitar detalles y relaciones de una auditoría. | Cada consulta se recalcula con el alcance vigente de la cuenta. |
| Compromisos | Crear, completar, cambiar estado y reasignar compromisos. | Según rol, con vista previa, confirmación y control de repetición. |
| Planificación | Crear y editar propuestas; aprobar, rechazar, iniciar y cerrar auditorías; editar campos permitidos de auditorías aprobadas o activas. | Según estado y rol; los cambios quedan en la bitácora. |
| Riesgos y controles | Crear, editar y evaluar riesgos y controles; registrar y cerrar hallazgos. | El asistente muestra los datos antes y después y pide confirmación. |
| Evidencia y actividad | Registrar referencias, vincular archivos privados como evidencia, comentar auditorías y consultar avisos. | Se comprueba el expediente visible; las operaciones varían por rol. |
| Cuentas y permisos | Solicitar cambios de rol, consultar su estado y buscar cuentas permitidas. Super Admin puede revisar solicitudes y habilitar o deshabilitar cuentas. | Las decisiones administrativas exigen motivo y confirmación. |
| Reportes | Consultar y descargar el reporte RF-29 del portafolio en CSV desde el chat. | El archivo usa las reglas de visibilidad del reporte original. |

Escribe **«¿Qué puedes hacer aquí?»** para obtener el catálogo correspondiente a tu rol y a las funciones habilitadas. El catálogo, los listados y los conteos reconocidos se calculan en el servidor sin consumir tokens de Azure OpenAI. Una pregunta analítica puede usar el modelo; comprueba siempre las fuentes.

## Conversaciones y documentos

Cuando el entorno lo permite, las conversaciones, proyectos privados y notas de memoria se conservan en los almacenes de VERA. Se pueden subir PDF, DOCX, TXT, CSV e imágenes admitidas para consultar su contenido en una conversación o biblioteca privada. La búsqueda en evidencias del portafolio y el análisis de archivos muestran fuentes y advertencias de cobertura; una respuesta parcial no equivale a revisar todos los documentos. La extracción OCR y la búsqueda semántica dependen de las funciones habilitadas y de los despliegues de Azure configurados.

Las citas identifican fuentes consultadas, pero no certifican toda la redacción. Para una decisión formal, revisa el expediente y el archivo originales.

## Cómo se confirma una acción

1. La persona pide una operación e identifica el registro. Si hay ambigüedad o faltan datos, VERA pide precisión.
2. El servidor verifica rol, propiedad, estado y alcance y muestra una vista previa específica; todavía no cambia el registro.
3. La persona confirma de forma explícita. El servidor vuelve a comprobar el estado y aplica las reglas de versión o idempotencia del dominio.
4. La respuesta distingue el cambio ejecutado de un borrador, una consulta o un error. Los cambios registrados incluyen actor y fecha, y motivo cuando corresponde.

La eliminación de propuestas **no** está ofrecida desde el chat: la ruta actual elimina físicamente el registro y antes se debe definir cómo tratar sus relaciones con comentarios y evidencias. Los reportes distintos de RF-29 requerirán reglas y criterios propios.

## Evidencia y estado de Production

El [programa chat-first](https://github.com/VERA-GRC-IRM/VERA/issues/208) enumera los PR integrados y los huecos pendientes. Los [casos de regresión de IA](https://github.com/VERA-GRC-IRM/VERA/actions/workflows/ai-evaluation.yml) y la [plataforma de calidad](https://vera-grc-irm.github.io/VERA/) muestran resultados reproducibles; las pruebas sintéticas no equivalen a una evaluación humana de exactitud documental.

El 24 de octubre de 2026, Vercel mostró `main` en Production `READY` para el SHA `6b00fe1`, y el [smoke público del mismo SHA](https://github.com/VERA-GRC-IRM/VERA/actions/runs/40076346489) pasó. La [aceptación autenticada por rol](https://github.com/VERA-GRC-IRM/VERA/issues/226) continúa abierta: falta verificar operaciones, bitácora, persistencia y rechazo de accesos ajenos con cuentas y expedientes de demostración en la web.

Para el detalle técnico consulta [capacidades por rol](https://github.com/VERA-GRC-IRM/VERA/blob/main/docs/ai-chat-capabilities.md), [operar desde la conversación](https://github.com/VERA-GRC-IRM/VERA/blob/main/docs/ai-command-center.md) y el [runbook de Azure OpenAI](https://github.com/VERA-GRC-IRM/VERA/blob/main/docs/hu34-azure-openai.md).
