# 2. Formularios, informes y automatización

**Meta:** facilitar el trabajo a quien no conoce las tablas. ACT-4.4 dispone de 6 horas, incluida la integración progresiva del proyecto.

## Formulario: ver, escribir y corregir

La tabla almacena; el formulario presenta controles conectados a sus campos. Una etiqueta bonita sin conexión no guarda información. Antes de diseñar decide la tarea: registrar un aviso, elegir cliente, servicio y técnico, escribir descripción y estado, guardar y comprobar.

1. En Formularios abre el asistente y elige Incidencias. Incluye sus campos; no hace falta un subformulario para este mínimo.
2. Elige una disposición legible, permite consultar e introducir registros y guarda F_Incidencias. En Access: Crear → Asistente para formularios.
3. Abre en diseño y mejora etiquetas, tamaño de descripción, orden de tabulación y campos de fecha.
4. Sustituye la entrada manual de las FK por listas. Deben mostrar un nombre y guardar el identificador correspondiente. En Base, utiliza el asistente de cuadro de lista: tabla de origen, nombre visible y enlace entre el identificador de esa tabla y el campo FK del formulario. No uses una lista que guarde el nombre en un campo numérico.
5. Para Estado utiliza selección limitada a Abierta, En curso y Cerrada. Comprueba que no admite texto libre. Si el control no permite limitarlo, cambia el tipo de control o documenta y corrige la limitación.
6. Sal del modo diseño. Introduce un caso de prueba, cierra y vuelve a abrir. Verifica los datos en tabla y consulta; una captura del formulario relleno antes de guardar no basta.

En Access revisa Origen de la fila, Columna dependiente y Limitar a la lista. En ambos programas prueba dos clientes: si siempre se guarda el primero, revisa el enlace. El formulario no sustituye la integridad de la tabla ni constituye un sistema de permisos.

## Informe: información para una decisión

Un informe es una presentación preparada para lectura o impresión. Parte de una consulta que incluya únicamente lo necesario. Nuestro informe de pendientes muestra fecha, cliente, servicio, técnico y estado; no necesita correos ni teléfonos.

Usa el asistente de informes, selecciona la consulta, agrupa por técnico y ordena por fecha. Escribe título, criterio de pendiente, corte ficticio y número de página. Selecciona un informe que vuelva a consultar los datos al generarse si el asistente ofrece esa opción. En Access se usa Crear → Asistente para informes.

Genera una vista previa, comprueba todas las páginas y exporta PDF. Cambia temporalmente un aviso a Cerrada, regenera y verifica su desaparición. Restaura y vuelve a generar el PDF final. Un PDF ya exportado no se actualiza al cambiar la base.

## Macro breve · Guía de trabajo

Una macro ejecuta instrucciones o acciones al recibir un evento. Un botón de navegación con acción incorporada no demuestra por sí solo que hayas creado una macro. Aquí construiremos una macro que muestra el orden de registro: no modifica datos y permite entender almacenamiento, evento y ejecución.

En Base abre Herramientas → Macros → Organizar macros → Basic. Selecciona la biblioteca del documento de base de datos actual, crea un módulo y una subrutina de entrenamiento:

```basic
Sub MostrarGuia
    MsgBox "Elige cliente, servicio y tecnico. Completa fecha, descripcion y estado. Guarda y comprueba.", 64, "Guia de registro"
End Sub
```

Ejecuta desde el editor. Después abre F_Incidencias en diseño, añade un botón «Guía», y en sus propiedades, Eventos, asigna la macro al evento de ejecutar la acción. Cierra, guarda y prueba en modo uso. Cierra toda la base y reabre: vuelve a probar para comprobar que la macro y la asignación viajan con el archivo. Si la biblioteca del ODB no está disponible en esa instalación, el profesor adaptará su almacenamiento al documento de formulario y comprobará la persistencia; no la guardes únicamente en Mis macros del equipo.

En Access crea mediante Crear → Macro una acción CuadroDeMensaje con las mismas instrucciones, guarda M_Guia y asígnala a Al hacer clic de un botón del formulario. Prueba tras reabrir. No se requiere VBA.

Adapta el texto a tu flujo real y explica evento, acción y efecto. Ejecuta dos veces: debe mostrar la guía y conservar los mismos registros. Habilita solo código de procedencia conocida conforme a la configuración del centro; no reduzcas globalmente la seguridad. Si la política lo bloquea, registra la limitación y realiza la ejecución supervisada en un entorno autorizado. La evidencia de crear y utilizar la macro queda pendiente hasta entonces.

El ejemplo es un andamio de entrenamiento. En la entrega se pide tu texto, enlace, prueba y explicación. [Ayuda oficial: asignación de macros a eventos](https://help.libreoffice.org/latest/es/text/sbasic/shared/01040000.html).

## Vídeos · Observar y repetir

[Formularios en Libre Office Base, Cristina Moreno Ruiz](https://mediateca.educa.madrid.org/video/oqw8eufdxr4r67ti).

<iframe src="https://mediateca.educa.madrid.org/video/oqw8eufdxr4r67ti/fs" title="Formularios en LibreOffice Base" width="100%" height="360" loading="lazy" allowfullscreen></iframe>

Selecciona con el profesor unos 5 minutos de creación y edición. Anota qué tabla alimenta el formulario y reproduce un cambio de etiqueta. Los subformularios del vídeo son ampliación.

[Crear informes en LibreOffice Base, Mediateca de EducaMadrid](https://mediateca.educa.madrid.org/video/hv7puyrnoufzx3om).

<iframe src="https://mediateca.educa.madrid.org/video/hv7puyrnoufzx3om/fs" title="Crear informes en LibreOffice Base" width="100%" height="360" loading="lazy" allowfullscreen></iframe>

Observa durante unos 4 minutos origen, campos y disposición. Antes de generar tu informe escribe quién lo leerá y qué decisión tomará. Después revisa un corte de página en tu PDF. Los fragmentos se incluyen en el taller; no añaden horas.

**Salida:** [ACT-4.4](../Actividades/A4_interfaz.md), formulario que guarda, informe regenerable y macro probada.
