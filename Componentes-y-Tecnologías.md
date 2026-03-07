# 🧩 Componentes y Tecnologías
**SYNTIX TECH — Drive Control**

Para el desarrollo del **Producto Mínimo Viable (MVP)** de **Drive Control** en su fase actual, hemos adoptado un **stack tecnológico moderno centrado en el ecosistema de JavaScript**.  

Esta selección nos permite construir una **interfaz modular, interactiva y ágil**, ideal para validar nuestro **dashboard preventivo (semáforo de cumplimiento documental)** y sentar las bases para la futura escalabilidad del sistema.

A continuación, detallamos la **pila tecnológica** y las herramientas que estructuran nuestra solución en esta etapa **inicial/intermedia**.

---

# 💻 1. Framework y Librerías Core (Frontend)

El núcleo de nuestra interfaz de usuario está construido sobre tecnologías que favorecen la **creación de componentes reutilizables** y la **gestión eficiente del estado**.

**React (JSX)**  
Biblioteca principal para la construcción de la interfaz. Utilizamos **componentes funcionales** para dividir la aplicación en elementos independientes y reutilizables como:

- tarjetas de alerta  
- formularios de vehículos  
- indicadores de estado  

**JSX** permite integrar la estructura visual directamente con la lógica de **JavaScript**.

**React Router DOM**  
Gestor de la **navegación interna** de la aplicación. Permite movernos entre distintas vistas sin recargar la página.

Ejemplos de rutas:

- `/dashboard`
- `/vehiculos`
- `/documentos`

También facilita la implementación de **rutas protegidas**, separando el acceso público del área operativa.

**React Context API**  
Herramienta nativa de React utilizada para la **gestión del estado global**. Nos permite manejar el contexto de la sesión del usuario (por ejemplo `AuthProvider`) y distribuir datos de la flota sin necesidad de **prop drilling** (pasar propiedades manualmente por múltiples niveles).

---

# 🌐 2. Lenguajes y Formatos de Datos

**JavaScript (ES6+)**  
Lenguaje principal que da vida a toda la lógica de negocio de la plataforma, incluyendo el **algoritmo de semaforización** que calcula los días restantes para el vencimiento de documentos como:

- SOAT  
- Tecnomecánica  

**HTML5 y CSS**  
Proporcionan la **estructura semántica** y los **estilos visuales** del proyecto. Permiten que el dashboard sea intuitivo y claro, con énfasis en el contraste del sistema de semáforo:

- 🟢 Verde  
- 🟡 Amarillo  
- 🔴 Rojo  

Esto facilita la **toma rápida de decisiones**.

**JSON (JavaScript Object Notation)**  
Formato estándar utilizado para la **estructuración e intercambio de datos**.

Se utiliza para:

- construir **Mock Data**
- simular bases de datos de conductores y vehículos
- almacenar información de forma estructurada

---

# ⚙️ 3. Ecosistema de Desarrollo y Entorno Local

Para compilar y servir la aplicación React utilizamos un **entorno de desarrollo basado en módulos**.

**Node.js y npm (Node Package Manager)**  
Funcionan como el motor del entorno de trabajo.

Con **npm** podemos:

- instalar dependencias del proyecto
- gestionar scripts de ejecución
- levantar el servidor de desarrollo local

La aplicación se ejecuta normalmente en:


http://localhost:3000


Esto permite visualizar los cambios en el código **en tiempo real** durante el desarrollo.

**Web Storage API (LocalStorage)**  
Durante esta fase **inicial/intermedia**, actúa como mecanismo de **persistencia temporal de datos**.

Permite almacenar en el navegador:

- sesiones simuladas
- registros de la flota
- información temporal del sistema

Esto asegura que el **MVP sea funcional para demostraciones operativas**, sin depender aún de un backend externo.

---

# 🛠️ 4. Herramientas de Control y Colaboración

**Visual Studio Code**  
Entorno de desarrollo integrado (**IDE**) utilizado por el equipo. Facilita la escritura de código estandarizado mediante extensiones de formateo y soporte para el ecosistema **React**.

**Git y GitHub**  
Constituyen la **columna vertebral del control de versiones**.

Todo el equipo de **SYNTIX** centraliza el código fuente en el repositorio, gestionando el avance del MVP mediante:

- commits estructurados  
- manejo de ramas  
- integración progresiva de nuevas funcionalidades  

Esto asegura que las mejoras se integren de forma **limpia y controlada** dentro del entorno de desarrollo local. 