# ACT-4.2 · Construimos la base

**Trabajo individual · 8 h · RA4.b y RA4.c; refuerzo de RA4.a.** Las horas incluyen explicación, práctica y evidencias.

## Mensaje de la empresa

La empresa aprueba el diseño y necesita una primera base local fiable. Vas a construirla con los datos comunes; todavía no necesita una interfaz comercial.

## Antes de empezar

Abre [la teoría correspondiente](../Teoria/T02_construccion.md) y los [datos comunes](../Recursos/DATOS_COMUNES.md). Utiliza solo datos ficticios. La fecha objetivo será la común que indique el profesor para A/B.

## Pasos

1. Guarda una base individual `ACT_4_2_Apellido_Nombre.odb` o `.accdb` y anota aplicación, versión y motor.
2. Crea las cuatro tablas desde el diccionario, con claves manuales, tipos y campos obligatorios.
3. Crea las tres relaciones 1:N con integridad y borrado restringido.
4. Importa los cuatro CSV limpios en orden de dependencia. Conserva evidencias de la correspondencia de campos y comprueba 4 clientes, 4 servicios, 3 técnicos y 8 incidencias.
5. En una copia, intenta repetir una PK, introducir un cliente 999 en una incidencia y borrar un cliente referenciado. Anota el rechazo y verifica que no hay cambios parciales.
6. Crea un cliente temporal con id libre, modifica su correo y elimínalo. Conserva pruebas antes y después; restaura el conjunto inicial.
7. Cierra, copia y reabre; comprueba recuentos y una fecha/tarifa. Conserva una versión que servirá de base para ACT-4.3.
8. Compara los modelos con tu pareja y registra la elección provisional para PROY-4. No mezcles archivos abiertos ni sustituyas entregas individuales.

## Entrega y nombres

Base editable y ficha `ACT_4_2_Apellido_Nombre_Pruebas` en PDF: importación, recuentos, relaciones, tres rechazos y operaciones de mantenimiento. Si el archivo conecta con datos externos, entrega también los datos y las instrucciones de conexión acordadas.

## Criterios de éxito y evaluación

Se valora que el producto cumpla los pasos obligatorios, que las decisiones se expliquen y que las pruebas permitan repetir el resultado. Consulta la [rúbrica y trazabilidad](../Evaluacion/RUBRICA_Y_CONTROL.md): se aplican los criterios de esta actividad y se normalizan sobre 10 para la propuesta de valoración individual. La actividad no cambia los pesos generales del módulo.

## Organización del tiempo

45 min de demostración, 120 de tablas, 75 de relaciones, 90 de carga, 90 de pruebas/copia y 60 de documentación/comparación: 480 min.

## Apoyo y ampliación

Ensaya primero Clientes y dos filas en una copia. Como ampliación, compara clave manual y autovalor sin cambiar las claves del conjunto común.
