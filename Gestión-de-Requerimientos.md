# 2. Gestión de Requerimientos

# 2.1 Lista Maestra de Requerimientos Funcionales

Esta sección contiene la especificación de los 100 requerimientos funcionales que rigen el sistema de gestión de datos de flotas. Cada requerimiento ha sido mapeado como un **Issue** en el tablero Kanban del proyecto para su seguimiento ágil.

| ID | Categoría | Especificación del Requerimiento | Prioridad |
| :--- | :--- | :--- | :--- |
| **RF-01** | Datos Técnicos | El sistema debe registrar la placa única de cada vehículo en el repositorio maestro. | Alta |
| **RF-02** | Datos Técnicos | El sistema debe almacenar el número de identificación vehicular (VIN) de 17 caracteres. | Alta |
| **RF-03** | Datos Técnicos | El sistema debe guardar el número de motor y chasis de cada activo. | Alta |
| **RF-04** | Datos Técnicos | El sistema debe registrar la marca, modelo y año de fabricación del vehículo. | Media |
| **RF-05** | Datos Técnicos | El sistema debe almacenar la capacidad de carga máxima en toneladas o metros cúbicos. | Media |
| **RF-06** | Datos Técnicos | El sistema debe guardar el tipo de combustible y cilindraje del motor. | Media |
| **RF-07** | Datos Técnicos | El sistema debe registrar la fecha de ingreso del vehículo a la organización. | Baja |
| **RF-08** | Datos Técnicos | El sistema debe permitir la carga de una fotografía de referencia del activo. | Baja |
| **RF-09** | Datos Técnicos | El sistema debe validar que no existan duplicados de placas en la base de datos. | Alta |
| **RF-10** | Datos Técnicos | El sistema debe permitir la inactivación lógica de vehículos fuera de servicio. | Media |

### Control Documental y Vigencias
| ID | Categoría | Especificación del Requerimiento | Prioridad |
| :--- | :--- | :--- | :--- |
| **RF-21** | Documentación | El sistema debe almacenar la fecha de vencimiento del SOAT de cada vehículo. | Alta |
| **RF-22** | Documentación | El sistema debe guardar la fecha de vencimiento de la Revisión Tecnicomecánica. | Alta |
| **RF-23** | Documentación | El sistema debe permitir el cargue de documentos en formato PDF para soporte legal. | Alta |
| **RF-24** | Documentación | El sistema debe calcular automáticamente los días restantes para el vencimiento de un documento. | Alta |
| **RF-25** | Documentación | El sistema debe emitir una alerta preventiva cuando resten 30 días para un vencimiento. | Media |
| **RF-26** | Documentación | El sistema debe enviar una notificación crítica cuando resten 7 días para el vencimiento. | Alta |
| **RF-27** | Documentación | El sistema debe bloquear la asignación de un vehículo si tiene documentos vencidos. | Alta |
| **RF-28** | Documentación | El sistema debe registrar el historial de renovaciones de cada póliza de seguro. | Media |
| **RF-29** | Documentación | El sistema debe almacenar los metadatos del ente emisor de cada certificado. | Baja |
| **RF-30** | Documentación | El sistema debe visualizar un semáforo de estado basado en la vigencia documental. | Alta |

### Trazabilidad y Gestión Operativa
| ID | Categoría | Especificación del Requerimiento | Prioridad |
| :--- | :--- | :--- | :--- |
| **RF-41** | Trazabilidad | El sistema debe registrar el nombre del conductor asignado a un vehículo específico. | Alta |
| **RF-42** | Trazabilidad | El sistema debe guardar la fecha y hora de inicio de cada asignación de activo. | Media |
| **RF-43** | Trazabilidad | El sistema debe almacenar la fecha y hora de finalización de la responsabilidad del conductor. | Media |
| **RF-44** | Trazabilidad | El sistema debe mantener un log inmutable de todos los cambios realizados en la hoja de vida. | Alta |
| **RF-45** | Trazabilidad | El sistema debe capturar el kilometraje reportado en cada entrega de vehículo. | Media |
| **RF-46** | Trazabilidad | El sistema debe permitir la consulta histórica de conductores por número de placa. | Alta |
| **RF-47** | Trazabilidad | El sistema debe asociar cada registro al usuario administrativo que realizó la acción. | Alta |
| **RF-48** | Trazabilidad | El sistema debe generar un reporte consolidado de la hoja de vida digital en formato PDF. | Media |
| **RF-49** | Trazabilidad | El sistema debe permitir filtrar el inventario de la flota por sede o grupo operativo. | Media |
| **RF-50** | Trazabilidad | El sistema debe validar que un conductor tenga licencia vigente antes de la asignación. | Alta |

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