# PROY-4 · Gestionamos clientes e incidencias

**Una entrega por pareja de dos · RA4 · Base operativa y memoria de empresa v4.**

## 1. Mensaje de gerencia

«Nuestra empresa ya prepara documentos y controla presupuestos. Necesitamos registrar quién solicita un servicio, qué aviso está pendiente y qué técnico lo atiende. Otra persona debe poder registrar un aviso y obtener un informe siguiendo un manual breve. Queremos una base que conserve datos coherentes y se pueda recuperar».

Continúa la misma empresa de PROY-3. Las actividades ACT-4.1–ACT-4.5 conservan su entrega individual. El proyecto compara, selecciona e integra las soluciones de ambos; no consiste en adjuntar dos bases ni copiar dos veces los ejercicios.

## 2. Punto de partida y tiempo

Abre `EMPRESA_EquipoXX` v3, el libro anterior y las evidencias individuales. Las comparaciones comienzan en ACT-4.2, la integración se desarrolla en los 75 minutos previstos de ACT-4.4 y la aceptación, corrección y defensa cierran ACT-4.5. No se añaden horas a las 28 de UD04. Los dos grupos comparten datos, preguntas, rúbrica y fecha objetivo pendiente de concretar por el profesor.

## 3. Comparad y elegid

Conservad los originales. Elegid una base individual como punto de partida y trasladad mejoras del compañero de forma controlada. Copiar formularios o consultas puede dejar referencias a tablas o bibliotecas que no existen: volved a probar cada objeto incorporado. Alternad producción y revisión.

| Parte | Solución A | Solución B | Decisión y motivo | Prueba del archivo común |
| --- | --- | --- | --- | --- |
| Modelo y claves | [Objeto] | [Objeto] | [Regla elegida] | [Integridad] |
| Importación | [Proceso] | [Proceso] | [Transformación] | [Recuentos/tipos] |
| Consultas | [Criterios] | [Criterios] | [Elección] | [Caso manual] |
| Interfaz e informe | [Diseño] | [Diseño] | [Mejora] | [Usuario y PDF] |
| Macro y copia | [Ubicación] | [Ubicación] | [Decisión] | [Reapertura] |

## 4. Producto mínimo

Una base común con cuatro tablas y tres relaciones íntegras; los 19 registros comunes repartidos en 4 clientes, 4 servicios, 3 técnicos y 8 incidencias; cinco consultas con las condiciones del [recurso común](../Recursos/DATOS_COMUNES.md); F_Incidencias con listas de nombres que guarden claves; R_Pendientes obtenido de consulta; macro de guía propia, enlazada y probada; y copia recuperable. Las pruebas temporales deben quedar retiradas de la versión final.

La base común conserva los nombres de objetos acordados y usa la identidad de vuestra empresa. El diagrama y diccionario reflejan lo que existe realmente en el archivo. No exijáis a recepción recordar identificadores numéricos ni presentéis suma de tarifas como facturación.

## 5. Migración real desde PROY-3

Exportad los cuatro servicios del presupuesto anterior a CSV UTF-8 y comprobad sus precios. Registrad campo de origen, campo de destino, transformación, filas y prueba. Conservad o asignad una correspondencia S01–S04; no reutilicéis los códigos P del inventario como servicios.

Los clientes, técnicos e incidencias son datos nuevos de UD04. Importadlos de los CSV comunes; no inventéis avisos a partir de ingresos mensuales. Si el libro anterior difiere del catálogo común, conservadlo y justificad la adaptación utilizada para las pruebas comparables. Si utilizáis el CSV de apoyo porque falta la exportación propia, declarad esa limitación: no la presentéis como migración verificada.

## 6. Memoria v4

Actualizad el documento acumulativo `EMPRESA_EquipoXX`; conservad sus capítulos anteriores. Añadid un apartado «Gestión de clientes y servicios» con problema, diagrama, diccionario, comparación, migración, consultas y conclusiones de dirección. Referenciad los objetos y archivos funcionales en lugar de pegar todas las actividades.

Incluid manual de 1–2 páginas, acta de aceptación de otra pareja y resumen de pruebas. Actualizad ficha de empresa, decisiones, versiones con fecha real, contribuciones y pendientes. Identificad quién construyó y quién revisó cada mejora. Declarad fuentes y uso de IA si lo hubiera, conforme a los registros habituales del proyecto.

## 7. Aceptación y defensa

Repetid en la base final la batería de la [rúbrica](../Evaluacion/RUBRICA_Y_CONTROL.md). Otra pareja realiza las cinco tareas de ACT-4.5 con una copia y el manual. Registrad también los fallos: un acta no necesita declarar todo correcto para ser útil.

Cada integrante debe explicar una relación, cambiar o reparar una consulta y describir una operación segura de mantenimiento. La defensa puede combinar observación durante el trabajo con una intervención breve al cierre. Un fallo sin resolver queda documentado como pendiente y afecta a su criterio; no se declara un producto aceptado si mantiene huérfanos o resultados incorrectos.

## 8. Archivos y entrega

- `PROY_4_EquipoXX.odb` o `.accdb`, cerrado correctamente y probado tras reabrir.
- `PROY_4_EquipoXX_Informe.pdf`, generado con los datos restaurados.
- `PROY_4_EquipoXX_Datos/`: CSV utilizados y exportación propia de servicios, identificada como origen.
- `EMPRESA_EquipoXX_v4` en editable y PDF, con diagrama, diccionario, registros, manual y acta, o enlaces relativos a anexos incluidos.
- `PROY_4_EquipoXX_Copia/`: copia cerrada y registro de restauración. Si hay motor externo, incluir respaldo y procedimiento acordados.

Agrupadlo en `PROY_4_EquipoXX.zip` si la plataforma exige un archivo único. Comprobad la extracción en otra carpeta y la apertura de sus enlaces. No incluyáis temporales ni datos personales.

## 9. Evaluación del hito

| Apartado | Puntos |
| --- | ---: |
| Producto técnico y pruebas: rúbrica técnica sobre 10 × 0,4 | 4 |
| Continuidad y migración desde PROY-3 | 2 |
| Comparación e integración de las soluciones individuales | 1,5 |
| Documentación, orden y accesibilidad | 1 |
| Versiones y contribuciones comprobables | 0,5 |
| Defensa individual | 1 |

La puntuación es una propuesta para revisión del profesor. No se penaliza dos veces el mismo error técnico en distintos bloques. La defensa confirma el dominio personal. Se mantiene el reparto del módulo: proyectos 50 %, prácticas individuales 20 %, controles 20 % y portafolio/defensa/seguimiento 10 %. La defensa incluida en el instrumento del hito no se vuelve a registrar como otra nota por la misma evidencia.

## 10. Lo que continúa

Para PROY-5 se conservan catálogo de servicios e información agregada que ayude a explicar la oferta de la empresa; no se trasladan contactos a piezas promocionales. La base y el manual también servirán para el videotutorial de UD06. La práctica de soporte prepara el trabajo posterior de RA9 en empresa, sin convertirlo en una unidad de aula.
