### Arquitectura en Capas

```mermaid
flowchart TD

A[Usuario / Administrador de flota]

A --> B[Capa de Presentación<br>React Interface<br>Dashboard y Formularios]

B --> C[Capa de Lógica de Negocio<br>Gestión de vehículos<br>Cálculo de vencimientos<br>Reglas del sistema]

C --> D[Capa de Datos<br>LocalStorage<br>Mock Data]
```


### Diagrama de Componentes

```mermaid
flowchart TD

A[Drive Control System]

A --> B[Autenticación]
A --> C[Gestión de Vehículos]
A --> D[Gestión Documental]
A --> E[Dashboard]

B --> B1[Control de sesión]
B --> B2[Protección de rutas]

C --> C1[CRUD de vehículos]
C --> C2[Búsqueda por placa]

D --> D1[Registro SOAT]
D --> D2[Cálculo de estado<br>Vigente / Por vencer / Vencido]

E --> E1[Indicadores tipo semáforo]
E --> E2[Contadores de estado]
E --> E3[Lista de vehículos en riesgo]
```

Interfaz de Usuario (UI): Contiene los módulos encargados de la visualización, como el Dashboard de cumplimiento tipo semáforo y los formularios para la gestión de vehículos (CRUD).

Lógica de Negocio (Core): Es el motor del sistema que procesa las reglas de seguimiento documental, calcula el estado de las alertas basadas en fechas de vencimiento y gestiona la asociación entre vehículos y conductores.

Capa de Acceso a Datos: Actúa como intermediario para persistir la información en el LocalStorage del navegador y maneja la simulación de integración (mock) para la validación de placas

### Diagrama de Clases

[Ver Diagrama de Clases](https://github.com/puj-course/FIS_2610_3517_G4/blob/main/Docs/Arquitectura/UML/DiagramaDeClases.pdf)

### Diagrama de Componentes 

```mermaid 

graph TB
    subgraph Frontend ["DriveControl App (Frontend)"]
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
            RL[Repositorio Local]
            SIO[Servicio de Integración Mock]
        end
    end

    subgraph Infrastructure ["Almacenamiento e Integraciones"]
        LS[(LocalStorage API)]
        EXT[API Oficial Mock]
    end

    %% Relaciones UI a Core
    DSH --> MA
    CRUD --> GF
    CRUD --> GD

    %% Relaciones Core a DataAccess
    GF --> RL
    GD --> RL
    MA --> RL
    GF --> SIO

    %% Relaciones DataAccess a Infraestructura
    RL --> LS
    SIO -.-> EXT
```

### Diagrama de despliegue 

```mermaid 
graph TD
    subgraph ServerNode ["Servidor de Alojamiento (GitHub Pages)"]
        direction TB
        Files["Archivos Estáticos<br/>(HTML, CSS, JS, Assets)"]
    end

    subgraph ClientNode ["Dispositivo del Usuario (Navegador)"]
        subgraph Browser ["Entorno del Navegador"]
            App["Ejecución JS (DriveControl)"]
            subgraph BrowserStorage ["Memoria Persistente"]
                LocalDB[(LocalStorage - JSON)]
            end
        end
    end

    subgraph External ["Servicios Externos"]
        MockAPI[Mock Server / Data]
    end

    %% Conexiones
    ServerNode -- "HTTPS / Descarga" --> ClientNode
    App -- "Persistencia Sincrónica" --> LocalDB
    App -. "Fetch (Simulado)" .-> MockAPI

    style ServerNode fill:#f9f,stroke:#333,stroke-width:2px
    style ClientNode fill:#bbf,stroke:#333,stroke-width:2px
    style External fill:#dfd,stroke:#333,stroke-dasharray: 5 5

```

Servidor de Alojamiento: Representa el lugar donde residen los archivos estáticos (HTML, CSS y JavaScript) del repositorio de GitHub, listos para ser servidos al usuario.

Nodo del Cliente (Navegador): Es donde ocurre toda la ejecución real. Al ser una aplicación basada en JavaScript Vanilla, el navegador procesa la lógica y utiliza su propio almacenamiento interno para guardar los datos de la flota.

Servicios Externos: Incluye la infraestructura de red necesaria para las simulaciones de consulta por placa, conectando la aplicación con fuentes de datos externas ficticias (mocks).

### Diagrama de Data Base

Este documento describe la arquitectura de la base de datos para el sistema de gestión de flotas. El modelo está diseñado para garantizar la integridad referencial entre usuarios, conductores, vehículos y sus respectivos estados legales.

## 1. Diagrama de Entidad-Relación (ER)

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

