# 2. Gestión de Requerimientos

# 2.1 Lista Maestra de Requerimientos Funcionales

Esta sección contiene la especificación de los 100 requerimientos funcionales que rigen el sistema de gestión de datos de flotas. [cite_start]Cada requerimiento ha sido mapeado como un **Issue** en el tablero Kanban del proyecto para su seguimiento ágil[cite: 8, 67].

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

> [cite_start]**Nota:** Para ver la lista completa de los 100 requerimientos y su estado de ejecución, consulte el tablero de [GitHub Projects](https://github.com/tu-usuario/tu-repo/projects)[cite: 60, 114].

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