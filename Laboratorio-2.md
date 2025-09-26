# Nombre del laboratorio 

## Objetivo de la práctica:
Al finalizar la práctica, serás capaz de:
- Crear roles dinámicos.
- Crear roles estáticos.
- Probar los roles localmente.
- Probar los roles en el servicio de Power BI.

## Objetivo Visual 
Crear un diagrama o imagen que resuma las actividades a realizar, un ejemplo es la siguiente imagen. 

![Actividades](./imgs/Lab2-0.png)

## Duración aproximada:
- 20 minutos.

## Instrucciones 
### Aplicar seguridad de nivel de fila de forma dinámica.

En esta tarea, aplicará seguridad de nivel de fila para asegurarse de que los vendedores solo puedan ver las ventas realizadas en sus regiones asignadas.

Accede a los datos que contiene tu modelo y revisa las tablas y la información que contienen, específicamente observa las tablas de **Vendedor**, **Vendedor desempeño**, **Vendedor-Region**, **Ventas**. Como podrás observar la información de las ventas involucra a multiples regiones por cada vendedor y la información es visible por cualquier persona, debemos corregir eso.

Aplica la seguridad a nivel de fila de forma dinámica para filtrar la información de la tabla **Vendedor desempeño** para que, en función del usuario conectado, se vea solamente la información correspondiente a dicho usuario exclusivamente.

### Aplicar seguridad de nivel de fila de forma estática.


Ahora le piden generar tres roles: **Norteamérica**, **Europa** y **Pacifico**. Dichos roles deberán ser generados mediante roles estáticos donde cada rol podrá ver única y exclusivamente la información de dicho territorio. 

Al final deberás tener un total de 4 roles generados.

![Actividades](./imgs/Lab2-1.png)

### Probar los roles de forma local.
Valida tus resultados en la **Vista de datos** y la **Vista de informe** usa como referencia los datos del usuario Michael Blythe para comparar tus resultados con los de la imagen de referencia.

![Actividades](./imgs/Lab2-2.png)

> Recuerda que Michael Blythe está asignado a tres regiones de ventas: Noreste de EE. UU., Centro de EE. UU. y Sudeste de EE. UU.

![Actividades](./imgs/Lab2-3.png)

Prueba los valores con otros usuarios distintos.

### Probar los roles de forma online.

Publique el modelo semántico, para ello inicie sesión dentro de la aplicación de Power BI Desktop Ahora con la cuenta que se le fue asignada para la realización de este laboratorio.

Una vez publicado el informe en el servicio de Power BI, inicie sesión en la pagina de Power BI de nuevo con las credenciales que se le fueron asignadas.

Una vez dentro del servicio en la area de trabajo donde subió el contenido, verifique los ajustes de seguridad del modelo semántico, en dicho apartado deberán salir le los roles que se definieron en el Power BI Desktop, valide la funcionalidad de los roles con sus compañeros de curso, asigne alguno de los correos de sus compañeros como visores del contenido de la area de trabajo y, posteriormente corrobore con ayuda de su compañero que información es la que puede ver.

La información dependerá de los roles seleccionados, la siguiente imagen es solamente ilustrativa para mostrar la comparativa de ambos lados pero no necesariamente son los datos que ustedes verán.

![Actividades](./imgs/Lab2-4.png)

