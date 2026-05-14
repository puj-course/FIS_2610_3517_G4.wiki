### Arquitectura en Capas
Este diagrama representa la estructura de Arquitectura en Capas de la aplicación, organizada bajo el principio de separación de responsabilidades para facilitar el mantenimiento y la escalabilidad del sistema. El flujo comienza con el Usuario, quien interactúa con la Capa de Presentación desarrollada en React para visualizar datos y gestionar formularios; esta capa se comunica con la Lógica de Negocio, donde residen las reglas críticas como el cálculo de vencimientos de documentos y el control de la flota. Finalmente, la información se procesa en la Capa de Datos, la cual actualmente gestiona la persistencia de forma local mediante LocalStorage y datos simulados, asegurando que cada componente del software opere de manera independiente y organizada.

```mermaid
flowchart TD

A[Usuario / Administrador de flota]

A --> B[Capa de Presentación<br>React Interface<br>Dashboard y Formularios]

B --> C[Capa de Lógica de Negocio<br>Gestión de vehículos<br>Cálculo de vencimientos<br>Reglas del sistema]

C --> D[Capa de Datos<br>LocalStorage<br>Mock Data]
```

### Diagrama de Clases

Este diagrama de clases representa la arquitectura de software de la plataforma DriveControl, estructurada bajo un modelo de Clean Architecture y patrones de diseño avanzados. El núcleo del sistema utiliza Context API y Custom Hooks para la gestión de estados y lógica de negocio (vehículos, conductores y documentos), mientras que la capa de notificaciones se desacopla mediante un Singleton (AlertHub) que centraliza alertas transformadas por Adapters específicos. La flexibilidad del sistema se garantiza a través del patrón Strategy para el ordenamiento dinámico de alertas y un Factory para la creación de componentes de interfaz (Modales), asegurando que la aplicación sea escalable, mantenible y siga los principios de responsabilidad única y bajo acoplamiento.

```mermaid
classDiagram
    direction TB
    class App {
        +render() JSX
    }
    class AuthContext {
        +user: User
        +isAuthenticated: bool
        +login(email, password)
        +register(email, password, empresa, telefono)
        +logout()
    }
    class DocumentsContext {
        +soats: Soat[]
        +addSoat(soat)
        +removeSoat(id)
    }
    class DashboardLayout {
        +render() JSX
    }
    class HomePage
    class LoginPage
    class DashboardPage
    class VehiculosPage
    class ConductoresPage
    class DocumentosPage
    class AlertasPage
    class ValidacionRUNTPage
    class ReportesPage
    class User {
        +email: string
        +empresa: string
        +telefono: string
    }
    class Vehicle {
        +id: string
        +placa: string
        +marca: string
        +modelo: string
        +anio: number
        +conductorId: string
        +ownerEmail: string
    }
    class Conductor {
        +id: string
        +nombre: string
        +documento: string
        +categoria: string
        +fechaVencimiento: string
        +estado: string
    }
    class Soat {
        +id: string
        +vehiculoId: string
        +numeroPoliza: string
        +fechaVencimiento: string
        +estado: string
    }
    class Alert {
        +id: string
        +tipo: string
        +mensaje: string
        +diasRestantes: number
        +prioridad: string
    }
    class useVehicles {
        +vehiculos: Vehicle[]
        +addVehicle(v)
        +updateVehicle(id, data)
        +deleteVehicle(id)
        +assignConductor(vId, cId)
    }
    class useConductors {
        +conductores: Conductor[]
        +addConductor(c)
        +updateConductor(id, data)
        +deleteConductor(id)
    }
    class useAlerts {
        +alerts: Alert[]
        +criticalAlerts: Alert[]
        +warningAlerts: Alert[]
    }
    class useRUNTSimulator {
        +searchByPlaca(placa)
        +searchByVIN(vin)
    }
    class AlertHubSingleton {
        -instance: AlertHubSingleton$
        -sortStrategy: AlertSortStrategy
        +getInstance()$
        +registerSourceAlerts(key, alerts)
        +getAllAlerts() Alert[]
        +subscribe(listener)
    }
    class AlertSortStrategy {
        <<abstract>>
        +sort(alerts)* Alert[]
    }
    class PriorityAlertSortStrategy {
        +sort(alerts) Alert[]
    }
    class UrgencyAlertSortStrategy {
        +sort(alerts) Alert[]
    }
    class BaseAlertAdapter {
        <<abstract>>
        +adapt(item)* Alert
        +adaptMany(items) Alert[]
    }
    class VehicleAlertAdapter
    class ConductorAlertAdapter
    class SoatAlertAdapter
    class BaseModalFactory {
        <<abstract>>
        +canHandle(type) bool
        +createModal(type, props) JSX
    }
    class AuthModalFactory
    class FleetModalFactory
    class DateUtils {
        +calculateDaysRemaining()$
        +calculateDocumentState()$
        +getWorstState()$
    }
    App --> AuthContext : provides
    App --> DocumentsContext : provides
    App --> DashboardLayout
    App --> HomePage
    App --> LoginPage
    AuthContext --> User
    DashboardLayout --> DashboardPage
    DashboardLayout --> VehiculosPage
    DashboardLayout --> ConductoresPage
    DashboardLayout --> DocumentosPage
    DashboardLayout --> AlertasPage
    DashboardLayout --> ValidacionRUNTPage
    DashboardLayout --> ReportesPage
    Vehicle --> Conductor : conductorId
    Soat --> Vehicle : vehiculoId
    VehiculosPage ..> useVehicles
    ConductoresPage ..> useConductors
    AlertasPage ..> useAlerts
    ValidacionRUNTPage ..> useRUNTSimulator
    DashboardPage ..> useVehicles
    DashboardPage ..> useAlerts
    useVehicles --> Vehicle
    useConductors --> Conductor
    useAlerts --> Alert
    DocumentsContext --> Soat
    useVehicles ..> DateUtils
    useConductors ..> DateUtils
    AlertSortStrategy <|-- PriorityAlertSortStrategy
    AlertSortStrategy <|-- UrgencyAlertSortStrategy
    AlertHubSingleton o-- AlertSortStrategy
    BaseAlertAdapter <|-- VehicleAlertAdapter
    BaseAlertAdapter <|-- ConductorAlertAdapter
    BaseAlertAdapter <|-- SoatAlertAdapter
    VehicleAlertAdapter ..> Vehicle : adapta
    ConductorAlertAdapter ..> Conductor : adapta
    SoatAlertAdapter ..> Soat : adapta
    VehicleAlertAdapter ..> AlertHubSingleton : publica
    ConductorAlertAdapter ..> AlertHubSingleton : publica
    SoatAlertAdapter ..> AlertHubSingleton : publica
    useAlerts ..> AlertHubSingleton : consume
    BaseModalFactory <|-- AuthModalFactory
    BaseModalFactory <|-- FleetModalFactory
```

### Diagrama de Componentes 

Este diagrama ilustra la arquitectura Full-Stack estructurada en tres capas de la plataforma DriveControl. El Frontend (React) se divide internamente de forma modular: la interfaz (UI) captura las acciones del usuario y las delega a los gestores de lógica de negocio (Core), los cuales a su vez utilizan un cliente HTTP centralizado (Axios) en la capa de datos para enviar la información fuera del navegador. Estas peticiones llegan a un Backend (Node.js/Express), que actúa como el único intermediario seguro y autorizado para procesar las operaciones y conectarse de forma definitiva con la base de datos en la nube MongoDB Atlas, garantizando así la persistencia real, la seguridad y la sincronización de los datos de la flota en cualquier dispositivo.

```mermaid 
graph TB
    subgraph Frontend ["DriveControl App (React Frontend)"]
        direction TB
        subgraph UI ["Interfaz de Usuario (UI)"]
            DSH[Dashboard Semáforo]
            CRUD[Vistas de Gestión/CRUD]
        end

        subgraph Core ["Lógica de Negocio"]
            GF[Gestor de Flota]
            GD[Gestor Documental]
            MA[Motor de Alertas]
        end

        subgraph DataAccess ["Capa de Datos"]
            API_C[API Client / Axios]
            SIO[Servicio de Integración Mock]
        end
    end

    subgraph Backend ["Backend Services (Node.js/Express)"]
        SRV[Servidor de API]
        AUTH[Auth Service]
    end

    subgraph Cloud ["Infraestructura de Datos"]
        DB[(MongoDB Atlas)]
        EXT[API Oficial Mock]
    end

    %% Relaciones UI a Core
    DSH --> MA
    CRUD --> GF
    CRUD --> GD

    %% Relaciones Core a DataAccess (Hacia la API)
    GF --> API_C
    GD --> API_C
    MA --> API_C

    %% Conexión a Base de Datos Real
    API_C ==> SRV
    SRV ==> DB
    SIO -.-> EXT

```

### Diagrama de despliegue 

Este diagrama describe la arquitectura de despliegue del sistema DriveControl, mostrando cómo se distribuye la aplicación entre el navegador del usuario, el servidor de alojamiento y los servicios simulados. El modelo está diseñado para ofrecer una ejecución ágil del lado del cliente, manteniendo la persistencia local y preparando la base para futuras conexiones con servicios externos. 

graph TD
    subgraph Internet ["Acceso Externo (Navegador Usuario)"]
        USR((Usuario/Admin))
    end

    subgraph Docker_Host ["Servidor de Producción / Localhost (Docker Engine)"]
        
        subgraph Docker_Network ["Red Interna Virtual (Bridge: drivecontrol-network)"]
            
            subgraph Contenedor_Web ["Contenedor: Web (Frontend)"]
                NGINX[Servidor Nginx]
                React_App[Build de React/Vite]
                NGINX --- React_App
            end

            subgraph Contenedor_API ["Contenedor: Backend (API)"]
                NodeJS[Entorno Node.js]
                Express_App[Servidor Express]
                NodeJS --- Express_App
            end

            subgraph Contenedor_DB ["Contenedor: Database (Opcional Local)"]
                Mongo_Image[Imagen MongoDB]
                Mongo_Data[(Volumen: mongodb_data)]
                Mongo_Image --- Mongo_Data
            end
        end
    end

    subgraph Cloud_Services ["Servicios en la Nube (Externos)"]
        Atlas[(MongoDB Atlas Cloud)]
        Twilio_API[API de Twilio - SMS]
        Discord_WH[Webhook de Discord]
    end

    %% Conexiones de Red y Mapeo de Puertos
    USR ==>|Puerto 80:80| NGINX
    React_App -.->|Peticiones API| Express_App
    
    %% Conexiones Salientes del Backend
    Express_App ==>|Puerto 27017| Atlas
    Express_App ==>|HTTPS / POST| Twilio_API
    Express_App ==>|HTTPS / POST| Discord_WH
    
    %% Relación con el contenedor local si se usa para pruebas
    %% Express_App -.->|Conexión Local| Mongo_Image

    style Docker_Host fill:#f9f9f9,stroke:#333,stroke-width:2px
    style Docker_Network fill:#e1f5fe,stroke:#01579b,stroke-dasharray: 5 5
    style Contenedor_Web fill:#fff9c4,stroke:#fbc02d
    style Contenedor_API fill:#c8e6c9,stroke:#388e3c
    style Cloud_Services fill:#f3e5f5,stroke:#7b1fa2

### Diagrama de Data Base

Este documento describe la arquitectura de la base de datos para el sistema de gestión de flotas. El modelo está diseñado para garantizar la integridad referencial entre usuarios, conductores, vehículos y sus respectivos estados legales.

A continuación se presenta la visualización del modelo utilizando Mermaid:

```mermaid
erDiagram
    USUARIO {
        ObjectId _id PK
        string email
        string password
        string empresa
        string telefono
        string role
    }

    CONDUCTOR {
        ObjectId _id PK
        string ownerEmail FK
        string nombre
        string documento
        string telefono
        string categoria
        string fechaVencimiento
    }

    VEHICULO {
        ObjectId _id PK
        string conductorId FK
        string ownerEmail FK
        string placa
        string marca
        string modelo
        number anio
        string tipo
    }

    SOAT {
        ObjectId _id PK
        string vehiculoId FK
        string numeroPoliza
        string fechaInicio
        string fechaVencimiento
    }

    HISTORIAL_VALIDACION {
        ObjectId _id PK
        string placa FK
        string usuarioEmail FK
        string timestamp
        object resultadoRUNT
        string notas
        string ip
    }

    ALERTA {
        ObjectId _id PK
        string vehiculoId FK
        string conductorId FK
        string tipo
        string entidad
        string mensaje
        number diasRestantes
        string prioridad
        string fecha
        string sourceKey
    }

    USUARIO ||--o{ CONDUCTOR : "posee"
    USUARIO ||--o{ VEHICULO : "posee"
    USUARIO ||--o{ HISTORIAL_VALIDACION : "genera"
    CONDUCTOR }o--o| VEHICULO : "asignado a"
    VEHICULO ||--o| SOAT : "tiene"
    VEHICULO ||--o{ HISTORIAL_VALIDACION : "referenciado en"
    VEHICULO ||--o{ ALERTA : "genera"
    CONDUCTOR ||--o{ ALERTA : "genera"

