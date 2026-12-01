# UD04 · Rúbrica, pruebas y control individual

## Trazabilidad de RA4

Referencia consultada: [RD 1691/2007, módulo 0223, RA4](https://www.boe.es/buscar/doc.php?id=BOE-A-2008-819). Las descripciones siguientes son paráfrasis de trabajo, no citas literales ni una nueva programación oficial. La aplicación autonómica y la programación del centro deben contrastarse antes de cerrar la evaluación; esta unidad no da por validado ese trámite.

| CA | Aprendizaje resumido | Actividad y evidencia | Aspecto de rúbrica |
| --- | --- | --- | --- |
| a | Reconocer elementos relacionales | A1: diagrama, claves y diccionario explicados | Modelo |
| b | Crear bases ofimáticas | A2: archivo reabierto y tablas tipadas | Integridad y carga |
| c | Insertar, modificar y eliminar registros | A2/A4: tres operaciones en copia con restauración | Integridad y carga |
| d | Crear consultas con asistentes | A3: pasos del asistente y consulta guardada | Consultas |
| e | Crear formularios con asistentes | A4: asistente y formulario que persiste datos | Formularios/informes |
| f | Crear informes con asistentes | A4: asistente, origen y PDF regenerado | Formularios/informes |
| g | Buscar y filtrar información | A3: consulta, búsqueda y filtro explicado | Consultas |
| h | Crear y utilizar macros | A4: macro propia, evento y ejecución tras reabrir | Formularios/informes |

A5 reúne pruebas y comprobaciones individuales, sin sustituir evidencias de A1–A4. Una macro bloqueada no acredita ejecución. Una lista o botón con acción incorporada no sustituye la macro creada.

## Rúbrica técnica · 10 puntos

Se conserva el reparto previsto de 25/20/25/20/10. Dentro de cada aspecto, puntúa por separado las evidencias indicadas: así se identifica un CA pendiente sin ocultarlo en la nota global.

| Aspecto | Máximo y distribución | Completo y comprobado | Funcional con error menor | Parcial | Inicial | Sin evidencia |
| --- | --- | --- | --- | --- | --- | --- |
| Modelo y relaciones | 2,5: entidades/campos 1; claves/cardinalidad 1; diccionario/reglas 0,5 | Explica un modelo coherente y coincide con la base | Imprecisión de documentación, relaciones correctas | Entidades útiles con relaciones incompletas | Tabla plana o claves sin justificar | No se aporta modelo |
| Integridad y carga | 2: creación/tipos 0,5; importación/recuentos 0,5; mantenimiento y rechazos 1 | Reabre, carga y demuestra alta/modificación/baja y rechazos | Un defecto de presentación sin alterar datos | Carga o mantenimiento parcialmente comprobados | Base creada sin integridad operativa | No se abre ni hay evidencia alternativa |
| Consultas y búsqueda | 2,5: cinco consultas 1,5; uso de asistente 0,5; búsqueda/filtro 0,5 | Preguntas exactas, comprobación y procedimiento visibles | Un orden o etiqueta menor incorrectos | Varias consultas funcionan, criterios incompletos | Consultas sin verificar o uniones incorrectas | No hay consultas ni búsqueda |
| Formularios, informes y macro | 2: formulario/asistente 0,75; informe/asistente 0,75; macro 0,5 | Guarda claves correctas, regenera informe y ejecuta macro persistente | Pequeño ajuste visual, funcionamiento demostrado | Uno de los tres productos incompleto | Objetos presentes que no realizan la tarea | No hay evidencia |
| Documentación y privacidad | 1: manual 0,25; datos mínimos 0,25; copia/aceptación 0,5 | Un usuario completa tareas y se recupera copia | Una instrucción mejorable, sin impedir uso | Manual o copia incompletos | Descripción sin pruebas utilizables | Sin documentación |

Para cada evidencia aplica 100 %, 75 %, 50 %, 25 % o 0 % de sus puntos según el nivel; justifica con objeto y prueba. En las cinco consultas, los 1,5 puntos se distribuyen a 0,3 por consulta. No confundir ausencia de evidencia con error demostrado ni penalizar dos veces un fallo por arrastre.

En las actividades individuales se utilizan solo evidencias exigidas por su enunciado y se normaliza sobre 10: A1 modelo (2,5); A2 integridad/carga (2); A3 consultas/búsqueda (2,5); A4 interfaz/macro más manual y datos mínimos (2,5); A5 copia/aceptación (0,5). La reflexión de A5 documenta autoría y limitaciones; no añade exigencias técnicas ocultas. Si una evidencia aparece en varias fases se usa su versión final, sin registrar dos calificaciones por la misma operación.

## Batería de pruebas del archivo final

1. Abrir la base y comprobar 4/4/3/8 registros y tipos de fecha/tarifa.
2. Intentar PK duplicada, FK de cliente inexistente y eliminación de cliente con avisos: rechazo y ausencia de cambios parciales.
3. Dar de alta un cliente temporal, modificar correo y eliminarlo; restaurar recuentos.
4. Ejecutar las cinco consultas; contrastar un caso manual y el límite de fecha.
5. Buscar id y aplicar/quitar filtro de estado, explicando diferencia respecto a consulta.
6. Guardar un aviso por formulario con listas; comprobar claves en tablas y eliminar el temporal.
7. Cambiar un estado en copia, regenerar el informe, restaurar y exportar el PDF final; revisar páginas y ausencia de contactos innecesarios.
8. Ejecutar macro dos veces y tras reabrir; comprobar que no cambia registros.
9. Recuperar una copia cerrada y ejecutar una consulta/formulario; comprobar dependencias.
10. Cinco tareas cruzadas de A5 y registro de una mejora o ausencia de incidencias observadas.

Usa la ficha entrada/esperado/observado/evidencia/corrección de T05. Los autores predicen resultados antes de ejecutar. Si una prueba no se pudo hacer, queda identificada como no verificada.

## Control práctico individual · 40 minutos · 10 puntos

El profesor proporciona una copia reducida con un defecto de modelo, tablas relacionadas y datos distintos. No se usa la base de la pareja. No se exige construir toda la unidad en 40 minutos.

- 5 min: guardar copia y reconocer PK/FK.
- 10 min: identificar y reparar el defecto de relación en esa copia; probar rechazo de un huérfano (3 puntos).
- 10 min: crear con asistente una consulta de pendientes, ordenar y explicar un criterio (3 puntos).
- 10 min: corregir el enlace de cliente en un formulario existente y guardar un aviso temporal verificando la clave (3 puntos).
- 5 min: explicar un resultado y conservar el archivo (1 punto).

El control toma una muestra de a/b/c/d/e/g; f y h se acreditan con las evidencias individuales de A4 y observación docente. Los datos, instrucciones de preparación y respuestas del control permanecen en `Docente_privado/UD04/`, fuera de la web. Recuperación con otros datos y las mismas tareas; para criterios de informe/macro pendientes, nueva ejecución individual equivalente con apoyo decreciente.

## Calificación y proyecto

Son propuestas para revisión del profesor; no se registran notas definitivas desde estos materiales. No cambian el reparto 50/20/20/10 del módulo. PROY-4 utiliza esta rúbrica técnica × 0,4 y los otros seis puntos de continuidad, integración, documentación, registros y defensa de la matriz general. La evidencia de defensa se cuenta una vez.
