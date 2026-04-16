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

![Diagrama de Clases](https://raw.githubusercontent.com/puj-course/FIS_2610_3517_G4/main/Docs/Arquitectura/UML/DiagramaDeClases.png)