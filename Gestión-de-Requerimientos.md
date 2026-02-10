# 2. Gestión de Requerimientos

# 2.2 Inventario de Requerimientos Funcionales (01-50)

Siguiendo el modelo de gestión de datos 360°, se presentan los primeros 50 requerimientos del sistema. Cada uno debe ser gestionado como un **Issue** y categorizado mediante **Labels** en el tablero del proyecto.

### Gestión de Identidad y Datos Técnicos
| ID | Especificación del Requerimiento | Prioridad | Categoría (Label) |
| :--- | :--- | :--- | :--- |
| **RF-01** | El sistema debe registrar la placa única de cada vehículo en el repositorio. | Alta | Diseño |
| **RF-02** | El sistema debe validar que el número de chasis (VIN) tenga 17 caracteres. | Alta | Diseño |
| **RF-03** | El sistema debe almacenar el número de motor y serie de la unidad. | Alta | Diseño |
| **RF-04** | El sistema debe guardar marca, modelo y año de fabricación del activo. | Media | Diseño |
| **RF-05** | El sistema debe registrar la capacidad de carga (kg/m3) y dimensiones. | Media | Diseño |
| **RF-06** | El sistema debe permitir asignar un color distintivo al vehículo en el inventario. | Baja | Front |
| **RF-07** | El sistema debe registrar el tipo de combustible y cilindraje del motor. | Media | Diseño |
| **RF-08** | El sistema debe permitir la carga de una imagen de referencia del vehículo. | Baja | Front |
| **RF-09** | El sistema debe impedir el registro de placas duplicadas en la base de datos. | Alta | Diseño |
| **RF-10** | El sistema debe permitir la inactivación lógica de activos fuera de servicio. | Media | Diseño |
| **RF-11** | El sistema debe permitir la edición de datos técnicos por usuarios autorizados. | Alta | Diseño |
| **RF-12** | El sistema debe listar los vehículos según su estado operativo (Activo/Inactivo). | Media | Front |
| **RF-13** | El sistema debe almacenar el kilometraje inicial al momento del registro. | Alta | Diseño |
| **RF-14** | El sistema debe permitir la clasificación por tipo de vehículo (Van, Camión, Moto). | Media | Diseño |
| **RF-15** | El sistema debe registrar el país y ciudad de operación del vehículo. | Baja | Diseño |
| **RF-16** | El sistema debe guardar la fecha de la última inspección física realizada. | Media | Diseño |
| **RF-17** | El sistema debe permitir asociar un código interno de inventario a cada activo. | Baja | Diseño |
| **RF-18** | El sistema debe mostrar el historial de cambios en los datos técnicos. | Alta | Diseño |
| **RF-19** | El sistema debe validar que los campos numéricos no acepten caracteres de texto. | Alta | Diseño |
| **RF-20** | El sistema debe generar una ficha técnica resumida del vehículo en pantalla. | Media | Front |

### Control Documental y Alertas de Vigencia
| ID | Especificación del Requerimiento | Prioridad | Categoría (Label) |
| :--- | :--- | :--- | :--- |
| **RF-21** | El sistema debe registrar la fecha de vencimiento del SOAT. | Alta | Diseño |
| **RF-22** | El sistema debe registrar la fecha de vencimiento de la Tecnicomecánica. | Alta | Diseño |
| **RF-23** | El sistema debe permitir el cargue de documentos en formato PDF. | Alta | Despliegue y Documentación |
| **RF-24** | El sistema debe calcular los días restantes para el vencimiento documental. | Alta | Diseño |
| **RF-25** | El sistema debe emitir una alerta visual 30 días antes de un vencimiento. | Media | Front |
| **RF-26** | El sistema debe enviar una notificación crítica 7 días antes de un vencimiento. | Alta | Diseño |
| **RF-27** | El sistema debe bloquear la operación si un documento está vencido. | Alta | Diseño |
| **RF-28** | El sistema debe almacenar el historial de renovaciones de cada póliza. | Media | Diseño |
| **RF-29** | El sistema debe capturar el ente emisor de cada certificado cargado. | Baja | Diseño |
| **RF-30** | El sistema debe mostrar un semáforo de estado según la vigencia de datos. | Alta | Front |
| **RF-31** | El sistema debe permitir descargar los documentos cargados en cualquier momento. | Media | Despliegue y Documentación |
| **RF-32** | El sistema debe registrar la fecha de expedición de cada documento. | Media | Diseño |
| **RF-33** | El sistema debe validar que la fecha de vencimiento sea mayor a la de expedición. | Alta | Diseño |
| **RF-34** | El sistema debe permitir buscar vehículos por documentos próximos a vencer. | Alta | Front |
| **RF-35** | El sistema debe registrar el número de serie de la tarjeta de operación. | Media | Diseño |
| **RF-36** | El sistema debe permitir la carga de certificados de seguros extracontractuales. | Media | Despliegue y Documentación |
| **RF-37** | El sistema debe mostrar un contador de días de mora para documentos vencidos. | Baja | Front |
| **RF-38** | El sistema debe permitir la actualización masiva de fechas de vigencia. | Baja | Diseño |
| **RF-39** | El sistema debe registrar la resolución de la entidad que emite el permiso. | Baja | Diseño |
| **RF-40** | El sistema debe alertar si un documento cargado está duplicado en otro vehículo. | Media | Diseño |

### Trazabilidad de Actores y Auditoría
| ID | Especificación del Requerimiento | Prioridad | Categoría (Label) |
| :--- | :--- | :--- | :--- |
| **RF-41** | El sistema debe registrar el conductor responsable de cada vehículo. | Alta | Diseño |
| **RF-42** | El sistema debe guardar fecha y hora de inicio de cada asignación. | Media | Diseño |
| **RF-43** | El sistema debe almacenar la fecha y hora de entrega del activo. | Media | Diseño |
| **RF-44** | El sistema debe generar un log inmutable de cambios en la hoja de vida. | Alta | Diseño |
| **RF-45** | El sistema debe registrar el kilometraje reportado en cada relevo. | Media | Diseño |
| **RF-46** | El sistema debe permitir la búsqueda de conductores por placa histórica. | Alta | Front |
| **RF-47** | El sistema debe asociar cada registro al usuario que realizó la acción. | Alta | Diseño |
| **RF-48** | El sistema debe generar reportes en PDF de la hoja de vida consolidada. | Media | Despliegue y Documentación |
| **RF-49** | El sistema debe permitir filtrar la flota por sedes operativas. | Media | Front |
| **RF-50** | El sistema debe validar la vigencia de la licencia del conductor asignado. | Alta | Diseño |

### Gestión de Mantenimiento e Integridad Técnica
| ID | Especificación del Requerimiento | Prioridad | Categoría (Label) |
| :--- | :--- | :--- | :--- |
| **RF-51** | El sistema debe registrar la fecha y el tipo de mantenimiento (preventivo/correctivo) realizado. | Alta | Diseño |
| **RF-52** | El sistema debe almacenar el kilometraje del vehículo al momento de la intervención técnica. | Alta | Diseño |
| **RF-53** | El sistema debe guardar el nombre del centro de servicio que realizó el mantenimiento. | Media | Diseño |
| **RF-54** | El sistema debe permitir adjuntar facturas o certificados de garantía en formato PDF. | Media | Despliegue y Documentación |
| **RF-55** | El sistema debe listar los repuestos instalados con su respectivo número de parte. | Media | Diseño |
| **RF-56** | El sistema debe registrar la fecha estimada para la próxima revisión técnica. | Alta | Diseño |
| **RF-57** | El sistema debe almacenar el costo total de la intervención para historial financiero. | Baja | Diseño |
| **RF-58** | El sistema debe permitir registrar observaciones técnicas sobre el estado del activo. | Media | Front |
| **RF-59** | El sistema debe validar que la fecha de mantenimiento no sea posterior a la actual. | Alta | Diseño |
| **RF-60** | El sistema debe generar un historial de intervenciones por vehículo en orden cronológico. | Alta | Diseño |

### Seguridad, Acceso y Control de Usuario
| ID | Especificación del Requerimiento | Prioridad | Categoría (Label) |
| :--- | :--- | :--- | :--- |
| **RF-61** | El sistema debe requerir autenticación mediante usuario y contraseña para el acceso. | Alta | Diseño |
| **RF-62** | El sistema debe asignar permisos de lectura o escritura según el rol del integrante. | Alta | Diseño |
| **RF-63** | El sistema debe registrar un log de auditoría con el ID del usuario que crea o modifica datos. | Alta | Diseño |
| **RF-64** | El sistema debe cifrar las contraseñas de los usuarios en la base de datos. | Alta | Diseño |
| **RF-65** | El sistema debe cerrar la sesión del usuario tras 30 minutos de inactividad detectada. | Media | Diseño |
| **RF-66** | El sistema debe bloquear el acceso tras cinco intentos fallidos de inicio de sesión. | Media | Diseño |
| **RF-67** | El sistema debe registrar la dirección IP desde la cual se realizan cambios críticos. | Baja | Diseño |
| **RF-68** | El sistema debe permitir la recuperación de acceso mediante validación por correo. | Media | Front |
| **RF-69** | El sistema debe impedir la eliminación física de registros; solo permite inactivación lógica. | Alta | Diseño |
| **RF-70** | El sistema debe validar la complejidad de la contraseña según estándares de seguridad. | Baja | Diseño |

### Generación de Reportes e Integración de Datos
| ID | Especificación del Requerimiento | Prioridad | Categoría (Label) |
| :--- | :--- | :--- | :--- |
| **RF-71** | El sistema debe generar un reporte de disponibilidad operativa de la flota en tiempo real. | Alta | Front |
| **RF-72** | El sistema debe permitir la exportación de la base de datos de vehículos a formato CSV. | Media | Despliegue y Documentación |
| **RF-73** | El sistema debe visualizar gráficas de distribución de la flota por modelo y año. | Baja | Front |
| **RF-74** | El sistema debe listar vehículos con documentos próximos a vencer en los siguientes 30 días. | Alta | Diseño |
| **RF-75** | El sistema debe permitir la descarga masiva de las fotos de activos por grupo operativo. | Baja | Despliegue y Documentación |
| **RF-76** | El sistema debe mostrar el conteo total de vehículos activos en el panel principal. | Media | Front |
| **RF-77** | El sistema debe permitir filtrar los registros por tipo de combustible utilizado. | Media | Front |
| **RF-78** | El sistema debe generar un resumen de costos de mantenimiento por semestre. | Baja | Diseño |
| **RF-79** | El sistema debe visualizar el tiempo promedio de asignación de un conductor a un activo. | Baja | Diseño |
| **RF-80** | El sistema debe incluir la firma digital del responsable en los reportes de hoja de vida. | Media | Despliegue y Documentación |

### Administración y Calidad del Sistema
| ID | Especificación del Requerimiento | Prioridad | Categoría (Label) |
| :--- | :--- | :--- | :--- |
| **RF-81** | El sistema debe permitir al administrador crear y editar perfiles de sedes operativas. | Alta | Diseño |
| **RF-82** | El sistema debe permitir la creación de grupos lógicos para organizar la flota. | Media | Diseño |
| **RF-83** | El sistema debe permitir la carga masiva de conductores mediante plantillas estandarizadas. | Media | Despliegue y Documentación |
| **RF-84** | El sistema debe permitir configurar los parámetros globales de las alertas de vigencia. | Alta | Diseño |
| **RF-85** | El sistema debe mostrar un log con los errores de carga documental reportados. | Media | Diseño |
| **RF-86** | El sistema debe permitir la personalización del logo corporativo en los reportes PDF. | Baja | Front |
| **RF-87** | El sistema debe validar que los correos electrónicos tengan un formato estándar (RFC 5322). | Alta | Diseño |
| **RF-88** | El sistema debe permitir la asignación de múltiples supervisores a un mismo grupo de flota. | Media | Diseño |
| **RF-89** | El sistema debe registrar la fecha y hora de la última copia de seguridad de los datos. | Alta | Despliegue y Documentación |
| **RF-90** | El sistema debe permitir la visualización de los términos de la licencia MIT en el perfil. | Baja | Front |
| **RF-91** | El sistema debe impedir el ingreso de caracteres especiales en el campo de la placa. | Alta | Diseño |
| **RF-92** | El sistema debe convertir a mayúsculas todos los registros de texto técnico automáticamente. | Baja | Front |
| **RF-93** | El sistema debe validar que el número de motor tenga la longitud definida por fabricante. | Media | Diseño |
| **RF-94** | El sistema debe confirmar mediante un modal antes de realizar cambios irreversibles. | Media | Front |
| **RF-95** | El sistema debe mostrar mensajes de error cuando falla la conexión con el repositorio. | Alta | Diseño |
| **RF-96** | El sistema debe permitir la búsqueda predictiva de vehículos por placa o VIN. | Media | Front |
| **RF-97** | El sistema debe cargar la interfaz principal en menos de 2 segundos (rendimiento). | Media | Front |
| **RF-98** | El sistema debe ser compatible con los navegadores Chrome, Firefox y Safari. | Alta | Pruebas |
| **RF-99** | El sistema debe mantener la integridad referencial al inactivar un conductor o sede. | Alta | Diseño |
| **RF-100** | El sistema debe mostrar la versión actual del software en el pie de página. | Baja | Front |


## 2.2 Especificación de Casos de Uso

A continuación se detallan los Casos de Uso del sistema bajo el formato técnico de especificación requerido.

---

### [CU-001] Registro de Activo Vehicular

| Campo | Descripción |
| :--- | :--- |
| **Proyecto** | SYNTIX TECH — Drive Control |
| **Fecha** | 10-Feb-2026 |
| **Autor** | Equipo SYNTIX TECH |
| **Versión** | 1.0 |
| **Id Caso de Uso** | CU-001 |
| **Nombre** | Registro de Activo Vehicular |
| **Objetivo en contexto** | Crear una hoja de vida digital única para centralizar los datos técnicos de un vehículo nuevo en el inventario de la flota. |
| **Actores Participantes** | Jefe de Flota, Administrador. |
| **Entradas** | Placa, número de chasis (VIN), marca, modelo, capacidad de carga, tipo de motor. |
| **Salidas** | Registro exitoso en la base de datos, visualización del activo en el repositorio maestro. |
| **Requerimientos asociados** | Gestión de Datos Técnicos (RF-01 a RF-20). |
| **Pre-Condiciones** | El usuario debe estar autenticado con permisos de administración. |
| **Post-Condiciones** | El vehículo queda habilitado para la carga de documentos legales y asignación de conductores. |

---

### [CU-002] Actualización de Documentación Legal

| Campo | Descripción |
| :--- | :--- |
| **Proyecto** | SYNTIX TECH — Drive Control |
| **Fecha** | 10-Feb-2026 |
| **Autor** | Equipo SYNTIX TECH |
| **Versión** | 1.0 |
| **Id Caso de Uso** | CU-002 |
| **Nombre** | Actualización de Documentación Legal |
| **Objetivo en contexto** | Cargar archivos digitales (SOAT, Tecnicomecánica) y registrar sus metadatos de vigencia para asegurar la integridad documental. |
| **Actores Participantes** | Administrativo de Flota. |
| **Entradas** | Archivo en formato PDF, fecha de expedición, fecha de vencimiento, ente emisor. |
| **Salidas** | Documento almacenado en el repositorio, actualización del estado de vigencia en el dashboard. |
| **Requerimientos asociados** | Control Documental y Alertas (RF-21 a RF-40). |
| **Pre-Condiciones** | El vehículo debe existir en la base de datos. El archivo debe cumplir el formato estándar (PDF). |
| **Post-Condiciones** | El sistema actualiza automáticamente los indicadores de cumplimiento normativo del activo. |

---

### [CU-003] Consulta de Historial de Asignaciones

| Campo | Descripción |
| :--- | :--- |
| **Proyecto** | SYNTIX TECH — Drive Control |
| **Fecha** | 10-Feb-2026 |
| **Autor** | Equipo SYNTIX TECH |
| **Versión** | 1.0 |
| **Id Caso de Uso** | CU-003 |
| **Nombre** | Consulta de Historial de Asignaciones |
| **Objetivo en contexto** | Recuperar la traza histórica e inmutable de conductores responsables asociados a un vehículo específico. |
| **Actores Participantes** | Jefe de Operaciones, Auditor. |
| **Entradas** | Número de placa del vehículo, rango de fechas de consulta. |
| **Salidas** | Listado cronológico de conductores con fechas de inicio y entrega de responsabilidad. |
| **Requerimientos asociados** | Trazabilidad y Auditoría (RF-12, RF-85). |
| **Pre-Condiciones** | El activo debe poseer registros previos de asignación en el sistema. |
| **Post-Condiciones** | Generación de evidencia documental para procesos de control interno o auditoría externa. |