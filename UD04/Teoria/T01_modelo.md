# 0. Del listado al modelo relacional

**Meta:** explicar qué guarda cada tabla y por qué las relacionamos. Se trabaja durante ACT-4.1, dentro de sus 6 horas. Necesitas papel o una herramienta de diagramas y los datos comunes.

## El problema de nuestra empresa

En UD03 calculamos presupuestos e inventario. Ahora llegan avisos de clientes: una instalación falla, alguien necesita configurar correo y otro solicita formación. Si copiamos el teléfono del cliente en cada aviso, un cambio de teléfono obliga a corregir muchas filas. Una fila olvidada deja dos versiones del mismo dato.

Una base relacional separa los hechos y conserva conexiones entre ellos. Calc sigue siendo útil para calcular; Base permite mantener registros relacionados con reglas. No se convierte una hoja en una base simplemente cambiando la extensión.

## Seis palabras para empezar

| Concepto | Qué significa | Ejemplo de entrenamiento |
| --- | --- | --- |
| Entidad | Tipo de cosa sobre la que guardamos datos | Cliente |
| Atributo o campo | Una característica | Nombre |
| Registro | Un caso concreto | La empresa ficticia Aula Norte |
| Tipo y dominio | Qué valores admite un campo | Fecha de apertura: fecha; estado: tres valores acordados |
| Clave primaria, PK | Identificador único, obligatorio y estable | id_cliente = 90 |
| Clave foránea, FK | Campo que apunta a la clave de otra tabla | id_cliente de una incidencia |

Un nombre puede repetirse o cambiar; no es una buena clave. Un teléfono es texto: puede tener prefijo o ceros iniciales y no vamos a sumarlo. El identificador es un dato de enlace, no una cantidad. Una tarifa admite decimales; una fecha debe poder ordenarse como fecha.

## Demostración guiada · Un cambio, un lugar

Trabaja con estos datos de entrenamiento, distintos de los de entrega:

| Aviso | Cliente | Correo | Servicio | Técnico |
| --- | --- | --- | --- | --- |
| 901 | Aula Norte | aula@example.invalid | Instalación | Técnico Z |
| 902 | Aula Norte | aula@example.invalid | Formación | Técnico Z |

1. Rodea lo que se repite. Imagina que cambia el correo: señala cuántas celdas corregirías.
2. Dibuja una ficha Clientes con id_cliente, nombre y email. Crea un único registro para Aula Norte.
3. Dibuja fichas Servicios y Tecnicos. En Incidencias conserva el número del aviso y los identificadores de las otras fichas.
4. Cambia el correo en Clientes. Los dos avisos siguen apuntando al mismo cliente.
5. Explica qué ocurriría al borrar ese cliente mientras conserva avisos.

Este proceso es una normalización básica: un dato sobre el cliente pertenece al cliente; la descripción de un aviso pertenece al aviso. No guardes una lista de servicios separados por comas ni columnas incidencia1, incidencia2 e incidencia3.

## Relaciones y límites del modelo

Cliente 1:N Incidencias significa que un cliente puede tener cero o muchas incidencias y cada incidencia pertenece a un cliente. Aplicamos también Servicio 1:N Incidencias y Técnico 1:N Incidencias. En esta unidad cada aviso tiene un servicio principal y un técnico asignado; todos son obligatorios. Es una simplificación didáctica, no una regla de todos los negocios.

Si una empresa necesita varios técnicos en el mismo aviso, aparecería una relación N:M y una tabla intermedia. Se comenta como ampliación; no se exige implementarla. Tampoco necesitamos una tabla por cliente, ni una relación directa entre todas las tablas.

La integridad referencial exige que un identificador externo exista. No permite guardar un aviso para el cliente 999 si ese cliente no existe. Restringiremos el borrado de un cliente con avisos: no activaremos eliminación en cascada. Cambiar un estado a Cerrada conserva el historial.

## Dibuja antes de pulsar

En tu diagrama muestra las cuatro entidades, todos los campos, PK, FK y tres relaciones 1:N. Añade un diccionario: campo, tipo, longitud o decimales, obligatoriedad y ejemplo. Describe dos reglas en lenguaje natural. El diagrama se revisa antes de construir tablas.

**Comprueba que lo entiendes:** ¿dónde cambiarías una tarifa?, ¿por qué dos clientes pueden tener el mismo nombre?, ¿puede existir un cliente sin avisos?, ¿puede existir un aviso sin cliente en este modelo?

## Vídeo · Reconocer tablas y relaciones

[Tablas y formularios, Mediateca de EducaMadrid](https://mediateca.educa.madrid.org/video/ojbhlth1b7qiz8l4).

<iframe src="https://mediateca.educa.madrid.org/video/ojbhlth1b7qiz8l4/fs" title="Tablas y formularios en LibreOffice Base" width="100%" height="360" loading="lazy" allowfullscreen></iframe>

Observa el paso desde tablas separadas a una relación. Pausa cuando aparezcan las claves y explica qué lado admite varios registros. Después dibuja un ejemplo propio; no copies los datos del vídeo. El profesor seleccionará un fragmento de unos 5 minutos dentro del taller.

**Ahora aplica:** [ACT-4.1](../Actividades/A1_modelo.md). Consulta también [NexoByte](../../.site-src/ejemplo/ud04.md) como ejemplo de otra empresa, sin sustituir tu diseño.
