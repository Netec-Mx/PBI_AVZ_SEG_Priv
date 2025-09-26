# Creación de tablas calendarios

## Objetivo de la práctica:
Al finalizar la práctica, serás capaz de:
- Crear tablas de calendarios usando CALENDARAUTO
- Crear tablas de calendario usando CALENDAR.
- Crear tablas de calendario totales o parciales.

## Objetivo Visual 

![Actividades](./imgs/Lab1-0.png)

## Duración aproximada:
- 30 minutos.

## Instrucciones 

### Creación de una tabla de calendario con CALENDARAUTO.

Para este escenario nombra a la tabla creada como CalendarioA

Le acaban de solicitar generar una tabla de fechas usando todos los valores disponibles desde el valor mas antiguo hasta el valor mas reciente, dicha tabla deberá actualizarse de forma automática sin necesidad de tener que cambiar los valores de la formula conforme se actualicen los datos. Le comentan que la empresa no sigue un calendario fiscal que coincide con el año natural, por lo que deberá considerar que el año fiscal termina en septiembre para la programación de esta tabla.

A dicha tabla le comentan que debe agregar las siguientes columnas:

* Año(Año fiscal): una columna que, dependiendo si el mes es posterior o anterior a septiembre, deberá devolver el años fiscal correspondiente. La columna debe poner un texto "AF" mas el año fiscal correspondiente, ejemplo: "**AF2025**".

* Trimestre: parecido a la columna Año, deberá devolver en que trimestre se encuentra actualmente la empresa, considerando que de octubre a diciembre es el primer trimestre. El contenido de esta columna debe ser el año fiscal + "Q"#trimestre, ejemplo: "**AF2025 T1**".

* Mes: una columna donde devuelve el año natural + el nombre del mes resumido, ejemplo "**2025 jul**".

* Mes#: una columna parecida a mes, pero cuya función será almacenar un valor numérico para ordenar la columna mes de forma distinta a la alfabética.

> Recuerda que dependiendo el tipo de dato, Power Bi lo ordena de forma predeterminada, por ejemplo para los textos los ordena de forma alfabética, es decir primero tendríamos abril, agosto, diciembre, etcetera en lugar de enero, febrero, marzo.

![Resultado actividad 1](./imgs/Lab1-1.png)

### Creación de una tabla de calendario con CALENDAR.
Para este escenario nombra a la tabla creada como CalendarioB

Le acaban de solicitar generar una tabla de fechas usando todos los valores disponibles desde el año 2004 hasta el valor mas reciente, dicha tabla deberá actualizarse de forma automática sin necesidad de tener que cambiar los valores de la formula conforme se actualicen los datos. En este caso la empresa no le comenta ningún requerimiento especial para el manejo de fechas  por lo que puede asumir que la tabla maneja un calendario natural.

A dicha tabla le piden que el código para generarla incluya desde un inicio la información para agregar las columnas adicionales que se agregaron en CalendarioA.

> Recuerda que si deseas agregar la información de columnas adicionales a una tabla plasmándolo directamente en el código se puede usar la función ADDCOLUMS. Considera que para este ejercicio podrás agregar muchas de las expresiones mediante código, pero para la expresión de trimestre será necesario hacerlo de forma manual.

![Resultado actividad 2](./imgs/Lab1-2.png)

### Creación de una tabla de calendario Parcial.

Para este escenario nombra a la tabla creada como CalendarioC

Le acaban de solicitar generar una tabla de fechas usando solamente los valores donde hay algún registro disponible, omitiendo las fechas donde no se registró actividad. Dicha tabla no necesita tener nada de información adicional.

![Resultado actividad 3](./imgs/Lab1-3.png)