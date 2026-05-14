# Documentación de Métricas y Calidad de Software - DriveControl

Esta sección detalla la implementación y análisis de las métricas de calidad del repositorio, cumpliendo con los estándares de excelencia técnica definidos en la rúbrica del proyecto.

## 1. Métricas de Calidad de Implementación Propia
Se han implementado métricas específicas directamente en el código fuente (`apps/web/src/utils/qualityMetrics.js`) que validan la lógica de negocio y la salud operativa del sistema, independientes de herramientas externas.

### A. Índice de Criticidad de Alertas (ICA)
* **Qué mide:** Calcula el porcentaje de alertas en estado "Crítico" o "Vencido" sobre el total de alertas activas en el sistema.
* **Fundamentación Técnica:** Utiliza un reductor sobre el arreglo de alertas adaptadas para segregar prioridades operativas.
* **Interpretación:** * **0% - 15% (Verde):** Operación óptima.
    * **16% - 40% (Amarillo):** Riesgo moderado; requiere atención administrativa.
    * **>40% (Rojo):** Desempeño deficiente. Implica que casi la mitad de la flota tiene impedimentos legales o técnicos para circular.
* **Impacto:** Garantiza la continuidad legal de la flota de transporte.

### B. Densidad de Documentación Pendiente (DDP)
* **Qué mide:** La relación entre vehículos registrados y documentos (SOAT/RTM) faltantes o no cargados.
* **Interpretación:** Un resultado de **0.5** indica que, en promedio, a cada vehículo le falta el 50% de su documentación obligatoria.
* **Impacto:** Identifica brechas en la integridad de los datos necesarios para la gestión de riesgos.

### C. Eficiencia de Validación RUNT (EVR)
* **Qué mide:** Métrica de rendimiento que calcula el tiempo de respuesta y la tasa de éxito de las simulaciones de validación contra el servicio externo (simulado).
* **Interpretación:** Una tasa de éxito < 90% indica inestabilidad en la integración o datos de entrada mal formateados.
* **Impacto:** Afecta directamente la experiencia del usuario (UX) y la confiabilidad del proceso de registro.

---

## 2. Métricas de Calidad SonarQube
Implementadas mediante el análisis estático en el pipeline de CI/CD configurado en `.github/workflows/sonarcloud.yml`.

### A. Cobertura de Código (Code Coverage)
* **Qué mide:** El porcentaje de líneas de código probadas por la suite de Vitest (específicamente los tests en `src/__tests__`).
* **Interpretación:** * **80%+:** Excelente. Casi toda la lógica está protegida contra regresiones.
    * **50%:** Deficiente. La mitad del sistema es una "caja negra" ante cambios.
* **Impacto:** Define la estabilidad del software ante mantenimientos futuros.

### B. Calificación de Mantenibilidad (Technical Debt Ratio)
* **Qué mide:** La relación entre el costo de desarrollo y el costo de corregir "Code Smells".
* **Interpretación:** * **Rating A:** Código limpio y modular.
    * **Rating B:** Presencia de funciones demasiado largas o lógica duplicada que dificulta la evolución del producto.
* **Impacto:** Afecta la agilidad del equipo de desarrollo y el tiempo de entrega de nuevas funciones (Time-to-Market).
