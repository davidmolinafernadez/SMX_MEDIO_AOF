# ACT-4.1 · Del caos al modelo

**Trabajo individual · 6 h · RA4.a.** Las horas incluyen explicación, práctica y evidencias.

## Mensaje de la empresa

Gerencia recibe una hoja con nombres repetidos y avisos incoherentes. Antes de construir la base necesitas decidir qué significa cada columna y qué registros son fiables.

## Antes de empezar

Abre [la teoría correspondiente](../Teoria/T01_modelo.md) y los [datos comunes](../Recursos/DATOS_COMUNES.md). Utiliza solo datos ficticios. La fecha objetivo será la común que indique el profesor para A/B.

## Pasos

1. Conserva el CSV de registros sucios y abre una copia en Calc o Excel, revisando el separador.
2. Añade una hoja o tabla de incidencias de calidad: fila, problema, acción, motivo. Separa correcciones seguras de casos que requieren consulta.
3. Aplica las reglas del recurso común. Entrega la muestra depurada y otra tabla con los registros en cuarentena; no inventes datos para completarlos.
4. Diseña individualmente Clientes, Servicios, Tecnicos e Incidencias; marca PK, FK y cardinalidades.
5. Completa el diccionario con tipo, longitud/decimales, obligatoriedad y ejemplo. Explica dónde cambiarías el correo de un cliente y por qué no borrarías en cascada.
6. Revisa tu modelo con un compañero y anota una corrección propia. La comparación para el proyecto se conserva, pero la entrega sigue siendo individual.

## Entrega y nombres

Modelo legible, diccionario y registro de limpieza en `ACT_4_1_Apellido_Nombre` (editable y PDF), más CSV depurado y de cuarentena. El PDF debe explicar al menos dos decisiones y conservar referencia a las filas originales.

## Criterios de éxito y evaluación

Se valora que el producto cumpla los pasos obligatorios, que las decisiones se expliquen y que las pruebas permitan repetir el resultado. Consulta la [rúbrica y trazabilidad](../Evaluacion/RUBRICA_Y_CONTROL.md): se aplican los criterios de esta actividad y se normalizan sobre 10 para la propuesta de valoración individual. La actividad no cambia los pesos generales del módulo.

## Organización del tiempo

25 min de activación, 35 de vídeo/demostración, 90 de limpieza, 120 de modelo y diccionario, 60 de revisión y 30 de cierre: 360 min.

## Apoyo y ampliación

Puedes usar tarjetas de entidades y señalar claves con texto. Si terminas, explica cómo cambiaría el modelo con dos técnicos por aviso, sin implementarlo.
