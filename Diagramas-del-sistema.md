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

<img width="2260" height="3630" alt="image" src="https://github.com/user-attachments/assets/bf2c967e-35c0-494a-96b5-129603768241" />

