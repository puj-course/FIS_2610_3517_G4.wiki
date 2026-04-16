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
