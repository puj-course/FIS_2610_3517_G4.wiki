El sistema se diseñó siguiendo una arquitectura modular, la cual separa las diferentes responsabilidades del sistema en componentes independientes. Esto permite mejorar la mantenibilidad del proyecto, facilitar la escalabilidad y hacer más sencillo el desarrollo colaborativo.

La aplicación permite gestionar la información relacionada con los vehículos y procesar las operaciones principales definidas en los requerimientos del sistema.

La arquitectura busca principalmente:

* Separar responsabilidades entre los distintos módulos.

* Facilitar el mantenimiento del código.

* Permitir la extensión futura del sistema.

* Mejorar la organización del proyecto.

Además, el sistema se organiza en tres capas principales:

**Capa de presentación**

Esta capa se encarga de la interacción directa con el usuario. Está implementada principalmente mediante componentes de React, los cuales permiten construir interfaces dinámicas y reutilizables.

Sus responsabilidades incluyen:

Mostrar información al usuario.

Recibir datos ingresados por el usuario.

Gestionar la navegación dentro de la aplicación.

Enviar solicitudes o acciones hacia la lógica del sistema.

Esta capa permite que el usuario pueda visualizar el estado de sus vehículos de una manera clara, rápida y confiable.

**Capa de lógica de negocio**

Esta capa contiene las reglas y operaciones principales del sistema. Aunque en aplicaciones web modernas como las desarrolladas con React y JavaScript esta lógica no se encuentra en una única clase centralizada, sí está integrada en diversas partes del código, de las cuales destacamos.

* Hooks 

* Funciones de servicio

* Manejo de estados

* Validaciones de datos

Las responsabilidades principales de esta capa incluyen:

Procesar las operaciones del sistema.

Validar los datos ingresados por el usuario.

Gestionar el flujo de información entre la interfaz y la capa de datos.

Esta capa permite coordinar adecuadamente la interacción entre el usuario y la funcionalidad del sistema.

**Capa de datos**

Esta capa se encarga del almacenamiento y recuperación de la información utilizada por la aplicación.

Sus responsabilidades incluyen:

Leer y escribir información.

Gestionar estructuras de datos.

Mantener la persistencia de los datos.

Esto permite que el usuario pueda guardar, modificar o eliminar vehículos, y que la información permanezca disponible incluso después de cerrar la aplicación.