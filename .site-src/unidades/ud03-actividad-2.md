# ACT-3.2 · ¿Qué hay que reponer?

**Duración: 10 horas, incluyendo explicación y práctica. RA3. Evidencia individual y posterior integración por parejas.**

## Encargo

La empresa quiere localizar productos escasos sin contar y calcular todo a mano. Continúa tu libro individual añadiendo Inventario.

## Antes de empezar

Consulta los datos comunes y la teoría correspondiente. No necesitas inventar una empresa nueva ni pagar ninguna herramienta. Se admite Calc o Excel en el entorno acordado por el profesor.

### Cómo aprender el procedimiento

[Inventario explicado con dos productos de entrenamiento](ud03-teoria-inventario.md): cálculo, límites, validación, filtro, búsqueda y CSV. La entrega utiliza los seis productos de los datos comunes.

## Ejemplo visual

![Inventario ficticio con tres productos, alertas de reposición y una búsqueda de precio por código.](../assets/images/ud03/ejemplo_ACT_3_2_inventario.png)

Fíjate en que «REPONER» aparece también cuando el stock coincide con el mínimo. Si filtras por ese aviso, verás solo los productos que necesitan reposición. En tu libro, trabaja con los seis productos de los datos comunes.

## Trabajo paso a paso

1. Copia la tabla de seis productos desde los datos comunes, con encabezados en A1:H1.
2. Añade I: Stock, J: Valor y K: Aviso. Calcula y copia las fórmulas de la teoría.
3. Valida cantidades enteras no negativas y categorías de una lista.
4. Aplica una alerta de formato condicional sin eliminar el aviso escrito.
5. Ordena la tabla completa por producto. Comprueba que cada código conserva sus datos.
6. Filtra los productos que necesitan reposición y después muestra todos.
7. Calcula el valor total del inventario y el número de avisos mediante CONTAR.SI.
8. Escribe un código en M2 y busca el precio en N2 con BUSCARV exacta; prueba uno válido y otro inexistente.
9. Exporta una copia de los datos como CSV, vuelve a abrirla y revisa códigos, acentos y números. Conserva el libro principal.
10. Añade fecha de revisión y una etiqueta que una código y producto. Documenta tres pruebas del límite de stock.

## Entrega

Libro actualizado, CSV de intercambio y registro de pruebas. Nombre: ACT-3.2_Apellido_Nombre. El CSV no sustituye al editable.

Utiliza ODS en Calc, XLSX en Excel sin macros y XLSM para la copia con macros de Excel. No entregues solo capturas.

## Rúbrica individual · 10 puntos

| Criterio | Puntos | Qué se comprueba |
| --- | ---: | --- |
| Datos y ordenación | 1 | Incluye los seis productos y conserva sus datos al ordenar. |
| Stock, valor y aviso | 2 | Calcula stock y valor. Avisa de reposición cuando el stock está por debajo del mínimo o coincide con él. |
| Validación y alerta visual | 1,5 | Valida cantidades y categorías. Aplica formato condicional y conserva el aviso escrito. |
| Filtro y resumen | 1,5 | Filtra las reposiciones, vuelve a mostrar todos los productos y calcula el valor total y el número de avisos. |
| Búsqueda exacta | 1,5 | Busca el precio por código y prueba un código válido y otro inexistente. |
| CSV y entrega | 1 | Entrega el editable y un CSV reabierto y comprobado. |
| Registro de revisión | 1,5 | Añade fecha y etiqueta de código y producto. Documenta los tres casos del límite de stock. |

En cada criterio, aplica el 100 % si está completo y comprobado, el 75 % si funciona con un error menor, el 50 % si es parcial o tiene un error relevante, el 25 % si hay un intento con escasa funcionalidad y el 0 % si falta evidencia. En la devolución se indica la puntuación y el fallo concreto de cada criterio afectado. Un mismo fallo se descuenta una sola vez.

## Organización del tiempo

Cinco tramos de 2 h: tabla y fórmulas; funciones y alertas; validación y filtros; búsqueda e intercambio; pruebas y revisión.

## Ayuda y ampliación

Apoyo: resolver primero dos productos junto al profesor. Ampliación opcional: calcular unidades necesarias para llegar al mínimo; no se exige gestionar movimientos diarios.

## Antes de entregar

Abre de nuevo el archivo, cambia una entrada y verifica el resultado. El nombre de empresa debe coincidir con UD02. Usa la rúbrica individual de esta actividad para revisar qué evidencias has incluido.

[Datos comunes](ud03-datos.md) · [Rúbrica](ud03-evaluacion.md) · [Volver a UD03](ud3.md).
