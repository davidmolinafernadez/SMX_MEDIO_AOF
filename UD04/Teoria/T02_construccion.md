# Construcción · Tablas, carga e integridad

**Meta:** crear una base que se pueda cerrar, reabrir y mantener sin perder sus relaciones. Se trabaja durante las 8 horas de ACT-4.2. Referencia de las instrucciones: LibreOffice Base; Access es una alternativa si está disponible. El entorno definitivo de aula sigue pendiente de acuerdo.

## Qué contiene el archivo

Una base ofimática reúne tablas, consultas, formularios e informes. Un archivo ODB también puede ser una conexión a un servidor externo: en ese caso copiar únicamente el ODB no copia los datos. Para estas prácticas se propone una base local con datos incrustados. Anota aplicación, versión y motor en tu ficha técnica. Si el aula utiliza un servidor, el profesor debe facilitar además el procedimiento de copia de sus datos.

En Base elige Archivo → Nuevo → Base de datos, crea una base nueva y guarda el ODB en una carpeta local de trabajo. En Access crea una base en blanco y guarda ACCDB. No trabajes dos personas simultáneamente sobre el mismo archivo ni sobre una copia que se esté sincronizando mientras está abierta.

## Construir primero la estructura

1. En Tablas, elige crear en vista de diseño. Introduce los campos de tu diccionario y asigna la PK.
2. Para los identificadores de los datos comunes utiliza enteros introducidos manualmente. Desactiva autovalor en esta práctica: los CSV ya contienen sus claves. Un identificador automático nuevo necesitaría revisar la correspondencia de todas las FK.
3. Define textos, fechas e importes; no aceptes el tipo que el importador adivine sin comprobarlo. Para tarifa usa decimal con dos posiciones. Marca los campos obligatorios acordados.
4. Guarda Clientes, Servicios y Tecnicos. Crea Incidencias con sus tres FK del mismo tipo que las PK correspondientes.
5. En Base abre Herramientas → Relaciones; en Access, Herramientas de base de datos → Relaciones. Une cada PK con su FK, verifica 1:N y aplica integridad. Conserva el borrado restringido.

Una relación dibujada sin restricciones comprobadas no demuestra integridad. Las opciones dependen del motor: prueba siempre una entrada imposible y una eliminación protegida.

## Importar desde CSV con control

CSV transporta texto, no relaciones, formularios ni reglas. Nuestros archivos utilizan UTF-8, punto y coma, fechas AAAA-MM-DD y punto decimal. Establece un idioma de importación compatible con el punto decimal y revisa que 25.00 sea el número 25, no texto ni 2500.

En Base abre el CSV con Calc, comprueba columnas y tipos, copia el rango con encabezados y pégalo en el panel Tablas de Base. El asistente permite incorporar datos a una tabla existente: selecciona esa opción y empareja campos. No sustituyas por otra tabla inferida la estructura que acabas de diseñar. Ensaya primero dos filas en una copia. En Access utiliza Datos externos → archivo de texto e incorpora a la tabla existente, revisando separador y tipos.

Importa primero Clientes, Servicios y Tecnicos; al final Incidencias. Cuenta filas antes y después, revisa una fecha y una tarifa y abre las relaciones. Si una carga se interrumpe puede haber filas ya importadas: revisa antes de repetir para evitar duplicados. Conserva el CSV original y anota cualquier transformación.

## Alta, modificación y baja

En una copia, crea un cliente de prueba sin incidencias, modifica su correo y elimínalo. Son tres operaciones diferentes. Después intenta eliminar un cliente que sí tiene incidencias: debe rechazarse. No borres avisos para ocultar el error. Guarda entrada, resultado esperado, observado y explicación en tu registro.

Una regla de formulario no protege entradas hechas directamente en tablas. Las PK y FK deben protegerse en la base. Para Estado utilizaremos una lista cerrada en el formulario y revisión de valores importados; si el motor permite una restricción de tabla, el profesor puede demostrarla como mejora. No afirmes que la tabla rechaza estados arbitrarios sin probarlo.

## Problemas habituales

| Síntoma | Qué revisar |
| --- | --- |
| No permite la relación | Tipos y tamaños compatibles, PK presente y ausencia de huérfanos |
| Importación rechazada | Orden de carga, claves repetidas, campo obligatorio y fecha válida |
| Tarifa almacenada como texto | Idioma y decimal de la importación; comprobar ordenación y operación numérica |
| CSV en una sola columna | Separador punto y coma y comillas de texto |
| Informe o asistente no abre | Componentes instalados y Java si esa función lo requiere; avisar al profesor |

## Vídeo · Crear tablas en diseño

[Tablas en bases de datos con LibreOffice Base, Cristina Moreno Ruiz](https://mediateca.educa.madrid.org/video/ibpfh7g243q99dhe).

<iframe src="https://mediateca.educa.madrid.org/video/ibpfh7g243q99dhe/fs" title="Creación de tablas en LibreOffice Base" width="100%" height="360" loading="lazy" allowfullscreen></iframe>

Localiza una clave y un tipo de dato. Pausa, reproduce el procedimiento con una tabla de entrenamiento y explica por qué teléfono sería texto. Dedica al fragmento unos 5 minutos; la reproducción completa queda como repaso.

**Salida:** base reabierta, recuentos anotados y tres pruebas de integridad. Continúa con [ACT-4.2](../Actividades/A2_base.md). [Ayuda oficial de Base](https://help.libreoffice.org/latest/es/text/sdatabase/main.html).
