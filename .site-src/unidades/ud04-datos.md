# UD04 · Datos comunes y reglas del caso

Caso completamente ficticio compartido por A/B. Fechas del conjunto: febrero de 2027, utilizadas como escenario de entrenamiento; no son fechas de clase ni de entrega. Corte para consultas: **2027-02-15**. Los CSV usan UTF-8, separador `;`, decimal `.` y fechas AAAA-MM-DD.

## Archivos de partida

- [Registros sucios](../assets/datos/ud04/registros_sucios.csv): muestra para ACT-4.1; no importar directamente en producción.
- [Clientes](../assets/datos/ud04/clientes.csv): 4 registros.
- [Servicios](../assets/datos/ud04/servicios.csv): 4 registros, procedentes de los conceptos y precios de UD03.
- [Técnicos](../assets/datos/ud04/tecnicos.csv): 3 registros.
- [Incidencias](../assets/datos/ud04/incidencias.csv): 8 registros.

Los cuatro CSV limpios son la entrada común de ACT-4.2 y permiten comprobar las consultas. Limpiar la muestra de A1 es un ejercicio previo: no sustituye ni aumenta automáticamente estas ocho incidencias. Mantén intactos los originales.

## Diccionario mínimo que debes completar

| Tabla | Campos | Reglas de este caso |
| --- | --- | --- |
| Clientes | id_cliente, nombre, email | PK entera manual; nombre obligatorio de hasta 80 caracteres; email texto hasta 120 |
| Servicios | id_servicio, codigo_ud03, nombre, tarifa | PK entera manual; código texto hasta 12, único; nombre obligatorio hasta 80; tarifa decimal de dos posiciones y no negativa |
| Tecnicos | id_tecnico, nombre | PK entera manual; nombre obligatorio hasta 80 |
| Incidencias | id_incidencia, fecha, descripcion, estado, id_cliente, id_servicio, id_tecnico | PK entera manual; fecha real; descripción obligatoria hasta 255; estado obligatorio hasta 12; tres FK enteras obligatorias |

Se propone longitud 12 para Estado porque «En curso» cabe y permite variantes futuras. Los únicos valores admitidos por el flujo de esta unidad son Abierta, En curso y Cerrada. Verifica las reglas de tabla y las de formulario por separado. Tarifa no negativa se comprueba al importar; si el motor no tiene una restricción configurada no se presume rechazo automático.

## Reglas de limpieza de la muestra

Recorta espacios exteriores y unifica mayúsculas/minúsculas de los estados. El mismo id de incidencia repetido representa un candidato a duplicado: conserva un registro solo después de comprobar coincidencia de campos. No fusiones clientes solo porque se parezcan sus nombres. Un id_cliente inexistente, un estado ajeno al catálogo o una fecha imposible se pone en cuarentena para revisión, sin inventar su sustituto. Registra fila de origen, problema, acción y motivo.

## Cinco preguntas comunes

1. Q_Pendientes: avisos Abierta o En curso, con identificador, fecha, cliente, servicio, técnico y estado; fecha ascendente e identificador como desempate.
2. Q_Carga: número de pendientes por técnico con al menos uno; identificador y nombre, orden por identificador.
3. Q_ClientesActividad: clientes con al menos un aviso durante febrero de 2027, una sola fila por cliente y recuento de avisos; no implica contrato activo.
4. Q_Tarifas: número de avisos e importe orientativo por servicio durante febrero, usando tarifa actual; orden por id_servicio. No es facturación ni se añade IVA.
5. Q_Antiguas: pendientes con fecha estrictamente anterior a 2027-02-12, mostrando los mismos campos que Q_Pendientes. Es el corte acordado para avisos de más de tres días al 15 de febrero, sin cálculo dinámico de antigüedad.

## Migración desde PROY-3

Para el proyecto de pareja exporta el catálogo del presupuesto anterior y relaciona sus cuatro conceptos con S01–S04. Si no tenía códigos, asígnalos una vez y documenta la correspondencia, conservando el archivo anterior. No conviertas los productos P01–P06 del inventario en servicios ni los totales mensuales en incidencias. Clientes, técnicos e incidencias se incorporan en esta unidad con los datos comunes. Si falta el CSV de PROY-3, utiliza el catálogo de este recurso y registra que la migración propia queda pendiente.

## Consulta y audiovisuales

[Ayuda oficial de Base](https://help.libreoffice.org/latest/es/text/sdatabase/main.html). Los cinco vídeos de las lecciones proceden de la Mediateca de EducaMadrid, con enlace directo y reproductor. Selecciona fragmentos y realiza la tarea asociada. Se han consultado sus páginas y descripciones/transcripciones el 1 de diciembre de 2026; no se ha comprobado reproducción completa, subtítulos ni acceso desde la red del centro. Si un reproductor falla, utiliza el enlace o la demostración escrita. No se requieren descargas ni cuentas de otros servicios.
