# 2. Gestión de Requerimientos

## 2.1 Especificación de Casos de Uso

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
| **Actores Participantes** | [cite_start]Jefe de Flota, Administrador[cite: 19, 20]. |
| **Entradas** | Placa, número de chasis (VIN), marca, modelo, capacidad de carga, tipo de motor. |
| **Salidas** | Registro exitoso en la base de datos, visualización del activo en el repositorio maestro. |
| **Requerimientos asociados** | Gestión de Datos Técnicos (RF-01 a RF-20). |
| **Pre-Condiciones** | [cite_start]El usuario debe estar autenticado con permisos de administración[cite: 15, 53]. |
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
| **Actores Participantes** | [cite_start]Administrativo de Flota[cite: 27, 28]. |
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
| **Actores Participantes** | [cite_start]Jefe de Operaciones, Auditor[cite: 27, 42]. |
| **Entradas** | Número de placa del vehículo, rango de fechas de consulta. |
| **Salidas** | Listado cronológico de conductores con fechas de inicio y entrega de responsabilidad. |
| **Requerimientos asociados** | Trazabilidad y Auditoría (RF-12, RF-85). |
| **Pre-Condiciones** | El activo debe poseer registros previos de asignación en el sistema. |
| **Post-Condiciones** | Generación de evidencia documental para procesos de control interno o auditoría externa. |