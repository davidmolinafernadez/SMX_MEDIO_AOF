# 1. Consultas y preguntas de negocio

**Meta:** obtener información verificable sin duplicar registros. Corresponde a ACT-4.3, 6 horas con explicación, práctica y revisión.

## Pregunta antes que herramienta

Una consulta conserva una definición: al ejecutarla lee los datos actuales. Una tabla copiada con resultados queda desactualizada. Un filtro muestra temporalmente parte de la información; guardar una consulta permite repetir la pregunta.

Antes de construirla escribe: pregunta, campos de salida, tablas necesarias, condición, orden y comprobación manual. «Clientes problemáticos» es ambiguo; «clientes con incidencias pendientes al corte indicado» se puede verificar y evita etiquetas sobre personas.

## Taller · Empezar por una tabla

En una base de entrenamiento crea tres avisos: 901 Abierta, 902 Cerrada y 903 En curso. Todos llevan fecha y técnico válidos.

1. Abre Consultas → Usar el asistente para crear consulta. Selecciona identificador, fecha y estado de Incidencias.
2. Añade un criterio Estado igual a Abierta, ordena por fecha y guarda como Q_Entrenamiento.
3. Ejecuta: debe aparecer únicamente 901. Abre después en diseño y observa dónde se guardó el criterio.
4. Modifica 903 a Abierta y ejecuta otra vez: ahora aparecen dos avisos. Restaura el estado.
5. Mira la vista SQL: relaciona SELECT con campos, FROM con origen, WHERE con condición y ORDER BY con orden. No necesitas memorizar sintaxis para completar el taller.

Conserva una evidencia del uso del asistente: no basta con entregar SQL descargado. En Access la ruta equivalente es Crear → Asistente para consultas, seguido de vista Diseño para ajustar criterios.

## Y, O y el significado de pendiente

En este caso pendiente significa Abierta o En curso. El criterio debe admitir cualquiera de esos estados. No escribas «Abierta Y En curso» sobre un único campo: un registro no tiene simultáneamente ambos valores. Para combinar con técnico 1 hay que aplicar ese técnico a las dos alternativas. Prueba al menos un registro de cada combinación; la cuadrícula del diseñador puede colocar condiciones en filas diferentes.

## Añadir nombres sin multiplicar filas

Una consulta puede unir Incidencias con Clientes para mostrar el nombre del cliente. Comprueba que la unión conecta id_cliente con id_cliente. Repite con Servicios y Tecnicos solo si hacen falta sus campos. Si aparecen muchas más filas que avisos, revisa uniones antes de ocultar duplicados.

Una unión interna muestra solo coincidencias. Cuando queremos todos los técnicos, incluidos los que tienen cero avisos, necesitamos una unión externa y contar el identificador de incidencia, no todas las filas resultantes. Esta segunda ruta es ampliación; la consulta básica de carga pide únicamente técnicos con pendientes y lo indica en su título.

## Agrupar y calcular sin inventar facturación

Agrupar por técnico produce una fila por técnico; contar incidencias responde cuántos avisos tiene. Sumar tarifas tras unir Servicios calcula un importe orientativo según tarifa actual. No es facturación: un aviso no demuestra una venta y cambiar la tarifa puede cambiar ese cálculo histórico. Para facturas harían falta precios pactados y otro modelo.

En el diseñador activa las funciones de agrupación/totales, agrupa por identificador y nombre del técnico y cuenta id_incidencia. Aplica el criterio de pendiente antes de contar. Comprueba el resultado contando a mano los avisos de un técnico.

## Fechas y parámetros

Trabajaremos con un corte fijo ficticio: 2027-02-15. No uses HOY ni la fecha del equipo para comparar entregas. «Anterior a 2027-02-12» excluye el día 12. Para un intervalo mensual incluye el primer día y excluye el primero del mes siguiente: evita perder registros con hora al final del día.

El profesor demuestra una consulta que solicita id_tecnico. En Base suele emplearse un parámetro como :p_tecnico; en Access se puede usar [Indique tecnico] y declarar su tipo. Los literales de fecha y los parámetros varían entre motores: utiliza el diseñador y verifica los límites antes de copiar SQL de otra aplicación. La consulta parametrizada es práctica guiada de refuerzo; las cinco consultas comunes usan criterios fijos.

## Vídeo · Del asistente al resultado

[Consultas en LibreOffice Base, Cristina Moreno Ruiz](https://mediateca.educa.madrid.org/video/s528b4ph6jsfeza2).

<iframe src="https://mediateca.educa.madrid.org/video/s528b4ph6jsfeza2/fs" title="Consultas en LibreOffice Base" width="100%" height="360" loading="lazy" allowfullscreen></iframe>

Observa la selección de campos y los criterios durante un fragmento de unos 6 minutos. Antes de ejecutar, predice qué filas aparecerán. Después crea una consulta de entrenamiento y cambia un criterio. Explica el cambio sin usar «porque lo dice el programa».

**Salida:** [las cinco preguntas de ACT-4.3](../Actividades/A3_consultas.md), con un recuento manual, una prueba de cambio y su restauración. Si una consulta sale vacía, comprueba criterios y datos: puede ser una respuesta correcta.
