3. Arquitectura y Diseño

**Hemos diseñado dos estructuras para el sistema:**

**Arquitectura en Capas**

Usuario
   │
   ▼
Capa de Presentación
(React / Interfaz Web)
   │
   ▼
Capa de Lógica de Negocio
(JavaScript / React Hooks / Services)
   │
   ▼
Capa de Datos
(LocalStorage / Mock Data)


**Diagrama de Componentes **

                Drive Control System
                       │
 ┌─────────────────────┼─────────────────────┐
 │                     │                     │
 ▼                     ▼                     ▼
Autenticación     Gestión de Vehículos   Gestión Documental
 │                     │                     │
 ▼                     ▼                     ▼
Control de sesión     CRUD Vehículos      Registro SOAT
Protección de rutas   Búsqueda por placa  Cálculo de estado
                                           (vigente / vencer / vencido)

                       │
                       ▼
                  Dashboard
            - Semáforo documental
            - Contadores de estado
            - Lista de vehículos en riesgo
