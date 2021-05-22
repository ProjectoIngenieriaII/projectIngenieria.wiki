A partir de las herramientas de trabajo expuestas en los sprint (Ver sprint 1) se creará un software que satisfaga las necesidades del cliente. Este software debe permitir reservar un turno para variedades que se pueden aplicar a vehículos auto motriz.
El aplicativo definido por las partes interesadas debe ser un aplicativo de escritorio (portable).

Para el desarrollo del aplicativo se utilizará el lenguaje de programación JAVA (versión 8 Update 111) y el entorno de desarrollo NetBeans (versión 8.2) y adicionalmente, una conexión a base de datos MySQL (versión 8.0) para conservar la integridad de la información. 

Se desarrollarán los mockups de las interfaces gráficas de cada ventana navegable. Adicional se facilitará al usuario los casos de uso, clases y secuencia que permitirán al usuario entender la navegación y estructura del aplicativo.
Con referencia al diagrama de GANNT el “Team” desarrollará el aplicativo según las fechas definidas y lo representado por el diagrama. Las tareas serán repartidas y se llevará seguimiento en el tablero creado en GitHub. Este tablero contendrá las tarjetas con los pendientes y lo puesto en marcha (en proceso).

El equipo de trabajo está conformado por:
•	Jairo Vargas.
•	Daniel Quitian.
•	Duván Cifuentes.
•	Jhon González.

**Funcionalidades del Software**
El aplicativo debe cumplir con las siguientes funcionalidades. 
•	F1 Parametrización de ingreso.
•	F2 Parametrización de sucursales.
•	F3 Parametrización de áreas.
•	F4 Parametrización de tipo de servicio.

**F1 Parametrización de ingreso.**
Para el ingreso al sistema el usuario debe acceder al dispositivo contenedor del software e ingresar en un campo numérico sus datos personales (cédula) y accediendo al siguiente contenedor del software con el botón de “Ingresar”. 
El sistema deberá validar en base de datos el dato ingresado por el usuario y si este existe darle paso al siguiente contenedor, de lo contrario mostrará en pantalla un mensaje de error de datos ingresados.

**F2 Parametrización de sucursales**
En este contenedor el cliente deberá escoger una sucursal de una lista desplegable que muestra el sistema, trayéndola de la base de datos.

**F3 Parametrización de Áreas**
En este contenedor el cliente deberá escoger un área de una lista desplegable que muestra el sistema, trayéndola de la base de datos según el parámetro de sucursal previamente seleccionado.

**F4 Parametrización de Tipo de Servicio**
En este contenedor el cliente deberá escoger un tipo de servicio de una lista desplegable que muestra el sistema, trayéndola de la base de datos según los parámetros de sucursal y de área previamente seleccionadas.

**Reglas de Negocio**

Las reglas de negocio que debe cumplir el software serán las siguientes:
•	Los turnos reservados por otros usuarios no serán visibles para el cliente que actualmente realiza la reserva.
•	Si dos usuarios están reservando el mismo turno, se dará prioridad a quien realice la reserva primero (verificación contra base de datos).
•	Sólo se puede tomar un servicio por usuario en un mismo día (según disponibilidad).
•	Sólo es permitido reservar un turno con un tiempo estimado de antelación (4 horas).
•	Los turnos no son transferibles, es decir, no se pueden ceder a otro usuario.
•	Un turno sólo se podrá cancelar con un tiempo estimado de antelación (12 horas).
