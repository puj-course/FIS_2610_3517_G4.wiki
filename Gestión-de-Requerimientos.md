# 2. Gestión de Requerimientos
# 2.1 Product Backlog: Historias de Usuario (User Stories)

En esta sección se documenta el **Product Backlog** del proyecto **SYNTIX TECH — Drive Control**, estructurado mediante Historias de Usuario. Cada historia sigue el formato estándar: *"Como [rol], quiero [acción], para [beneficio]"*, permitiendo centrar el desarrollo en el valor entregado al usuario final.

## 2.3.1 Inventario de Historias de Usuario

| ID | Historia de Usuario | Prioridad | Label |
| :--- | :--- | :--- | :--- |
| **HU-01** | **Como** Usuario, **quiero** iniciar sesión con credenciales cifradas **para** acceder de forma segura a mis datos. | Alta | Diseño |
| **HU-02** | **Como** Administrador, **quiero** asignar roles (Admin/Operador) **para** controlar los permisos de edición en el sistema. | Alta | Diseño |
| **HU-03** | **Como** Usuario, **quiero** que la sesión se cierre por inactividad **para** proteger la información en equipos compartidos. | Media | Diseño |
| **HU-04** | **Como** Operador, **quiero** registrar la placa de un vehículo **para** crear su identidad única en la base de datos. | Alta | Diseño |
| **HU-05** | **Como** Analista, **quiero** validar que el VIN tenga 17 caracteres **para** asegurar el cumplimiento del estándar internacional. | Alta | Diseño |
| **HU-06** | **Como** Jefe de Flota, **quiero** guardar marca, modelo y combustible **para** tener la ficha técnica completa del activo. | Media | Diseño |
| **HU-07** | **Como** Auditor, **quiero** registrar el kilometraje inicial **para** tener una base de comparación del desgaste futuro. | Alta | Diseño |
| **HU-08** | **Como** Administrador, **quiero** editar datos técnicos de vehículos **para** corregir errores de digitación en el inventario. | Alta | Diseño |
| **HU-09** | **Como** Operador, **quiero** filtrar vehículos por estado (Activo/Inactivo) **para** saber qué unidades están disponibles. | Media | Front |
| **HU-10** | **Como** Gerente, **quiero** inactivar registros en lugar de borrarlos **para** mantener el historial histórico de la flota. | Alta | Diseño |
| **HU-11** | **Como** Usuario, **quiero** buscar vehículos por placa o VIN **para** encontrar la información de un activo rápidamente. | Media | Front |
| **HU-12** | **Como** Jefe de Flota, **quiero** registrar vencimientos de SOAT y Tecno **para** evitar multas por documentos caducados. | Alta | Diseño |
| **HU-13** | **Como** Operador, **quiero** cargar el PDF de los documentos **para** tener un respaldo digital verificable. | Alta | Despliegue y Doc. |
| **HU-14** | **Como** Auditor, **quiero** descargar los documentos cargados **para** presentarlos ante inspecciones de tránsito. | Media | Despliegue y Doc. |
| **HU-15** | **Como** Usuario, **quiero** ver los días restantes de vigencia **para** anticipar la renovación de los trámites legales. | Alta | Diseño |
| **HU-16** | **Como** Operador, **quiero** ver un semáforo de vigencia (V/A/R) **para** identificar visualmente alertas de documentos. | Alta | Front |
| **HU-17** | **Como** Jefe de Flota, **quiero** recibir alertas 30 días antes del vencimiento **para** programar los pagos de renovación. | Media | Front |
| **HU-18** | **Como** Administrador, **quiero** que el sistema bloquee vehículos vencidos **para** mitigar riesgos legales. | Alta | Diseño |
| **HU-19** | **Como** Despachador, **quiero** asignar un conductor a cada vehículo **para** saber quién es el responsable de la unidad. | Alta | Diseño |
| **HU-20** | **Como** Analista, **quiero** validar la licencia del conductor **para** asegurar que está habilitado legalmente. | Alta | Diseño |
| **HU-21** | **Como** Auditor, **quiero** ver la fecha y hora de inicio de cada viaje **para** llevar un control de tiempos operativos. | Media | Diseño |
| **HU-22** | **Como** Operador, **quiero** registrar el kilometraje en cada entrega **para** calcular el consumo por ruta. | Alta | Diseño |
| **HU-23** | **Como** Jefe de Taller, **quiero** registrar datos de mantenimiento **para** saber cuándo se reparó el vehículo. | Alta | Diseño |
| **HU-24** | **Como** Analista, **quiero** guardar el kilometraje de entrada a taller **para** controlar los ciclos preventivos. | Alta | Diseño |
| **HU-25** | **Como** Contador, **quiero** adjuntar facturas de taller en PDF **para** legalizar los gastos de mantenimiento. | Media | Despliegue y Doc. |
| **HU-26** | **Como** Administrador, **quiero** un log inmutable de cambios **para** saber quién modificó la hoja de vida. | Alta | Diseño |
| **HU-27** | **Como** Usuario, **quiero** ver el ID del responsable de cada cambio **para** garantizar la transparencia. | Alta | Diseño |
| **HU-28** | **Como** Gerente, **quiero** exportar la hoja de vida en PDF **para** compartir el estado técnico con socios. | Media | Despliegue y Doc. |
| **HU-29** | **Como** Jefe de Flota, **quiero** ver un resumen total en el panel **para** tomar decisiones estratégicas. | Media | Front |
| **HU-30** | **Como** Usuario, **quiero** recibir mensajes de error si el servidor falla **para** saber que la acción no se procesó. | Alta | Diseño |

---
*Este backlog ha sido priorizado según el modelo de Gestión 360° para el laboratorio de Fundamentos de Ingeniería de Software.*