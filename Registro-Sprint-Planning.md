## 🎯 Sprint Planning (Planificación del Sprint 1)

* **Fecha:** 11 de Agosto de 2026
* **Asistentes:** Todo el equipo (Mateo Salazar, Laura Ortiz, Valentina Carrillo, Alejandro Rodríguez, Santiago Cadena)
* **Duración:** 60 minutos

🎯 1. Objetivo del Sprint (Sprint Goal)
Establecer las bases conceptuales, operativas, de diseño UI/UX y arquitectónicas del proyecto CareStock, delimitando el alcance funcional para la gestión en mostrador (Jefe de Farmacia y Auxiliar), definiendo la paleta visual institucional y seleccionando el esquema de persistencia de datos bajo Oracle Database para garantizar el cumplimiento normativo (Resolución 1403 de 2007) y la trazabilidad de lotes (FEFO).

---

📊 2. Capacidad del Equipo y Resumen
* **Total de Story Points Planificados:** 14 Puntos de Historia.
* **Total de Hitos Unificados (Issues/HU) Comprometidos:** 5 Hitos Unificados (HU.1 a HU.5).
* **Estrategia de Estimación:** Uso de Tallas de Camiseta (S, M, L) asignadas a Puntos de Historia (M = 2 pts, L = 4 pts).

---

📋 3. Desglose del Sprint Backlog

| Código (Issue) | Descripción / Nombre del Hito Unificado | Responsable (Assignee) | Prioridad | Tamaño / Estimación | Etiquetas (Labels) |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **HU.1 (#1)** | Casos de Uso y Asignación de Roles | Laura Sofía Ortiz | `High` | **L (4 pts)** | `Requirements`, `Documentation`, `Priority: High`, `Size: L` |
| **HU.2 (#2)** | Inicio de Planteamiento de Interfaz y Paleta de Colores | Valentina Carrillo | `Medium` | **M (2 pts)** | `UI/UX`, `Design`, `Priority: Medium`, `Size: M` |
| **HU.3 (#3)** | Evaluación Arquitectónica de Datos (BD vs API) | Alejandro Rodríguez, Santiago Cadena | `High` | **M (2 pts)** | `Architecture`, `Database`, `Priority: High`, `Size: M` |
| **HU.4 (#4)** | Investigación de Integración e Inspección de Código | Alejandro Rodríguez, Santiago Cadena | `High` | **M (2 pts)** | `Backend`, `Research`, `Priority: High`, `Size: M` |
| **HU.5 (#5)** | Análisis de Requerimientos y Delimitación de Alcance | Mateo Salazar Bogotá | `High` | **L (4 pts)** | `Product Backlog`, `Requirements`, `Management`, `Priority: High`, `Size: L` |

---

🔍 4. Detalle y Criterios de Aceptación por Hito Unificado

 📌 HU.1 (#1) – Casos de Uso y Asignación de Roles
* **Descripción:** Plantear los casos de uso detallados para los actores del sistema (Jefe de Farmacia, Auxiliar de Farmacia y Encargado de Supervisión General), estructurando los flujos principales, alternativos, precondiciones y postcondiciones alineados con la modelación UML.
* **Criterios de Aceptación:**
  - [x] Documentación formal de los casos de uso principales (CU-01 a CU-13).
  - [x] Asignación transparente de roles y responsabilidades para cada integrante del grupo.
  - [x] Validación de la trazabilidad entre requerimientos funcionales y casos de uso.

 📌 HU.2 (#2) – Inicio de Planteamiento de Interfaz y Paleta de Colores
* **Descripción:** Definir la identidad visual del software y la navegación general, evaluando opciones cromáticas con la regla 60-30-10 y seleccionando la paleta oficial.
* **Criterios de Aceptación:**
  - [x] Selección de la paleta "Pastel Farmacéutico" (`#FDFBF7` Dominante 60%, `#A7DBD8` Secundario 30%, `#B7A6E0` Acento 10%, `#F6CEBE` Alerta Stock Bajo, `#F0ABA8` Alerta Crítica).
  - [x] Elaboración del diseño conceptual/mockup del Dashboard General.
  - [x] Estructuración del esquema de navegación por barra lateral fija.

 📌 HU.3 (#3) – Evaluación Arquitectónica de Datos (BD vs API)
* **Descripción:** Evaluar las ventajas y desventajas entre implementar una base de datos propia versus consumir una API externa para el manejo del catálogo de medicamentos.
* **Criterios de Aceptación:**
  - [x] Matriz comparativa de criterios (control, normativa, costos, disponibilidad).
  - [x] Definición de la decisión arquitectónica: Selección de Base de Datos Propia para garantizar la trazabilidad FEFO y el cumplimiento de la Resolución 1403 de 2007.

 📌 HU.4 (#4) – Investigación de Integración e Inspección de Código
* **Descripción:** Definir el stack tecnológico de persistencia y la infraestructura inicial de desarrollo.
* **Criterios de Aceptación:**
  - [x] Selección del stack: Oracle Database + SQL + JetBrains DataGrip + Docker.
  - [x] Configuración de la conectividad JDBC y versionamiento de scripts DDL/DML.
  - [x] Inspección de la estructura de código base en el repositorio de GitHub.

 📌 HU.5 (#5) – Análisis de Requerimientos y Delimitación de Alcance
* **Descripción:** Realizar el sondeo de requerimientos clave enfocado en la operación directa de mostrador para farmacias independientes e IPS pequeñas.
* **Criterios de Aceptación:**
  - [x] Delimitación de los perfiles operativos principales (Jefe de Farmacia y Auxiliar de Farmacia).
  - [x] Definición de las 7 funcionalidades núcleo: Búsqueda en tiempo real, Carga de Lotes, Despacho (FEFO), Panel Semafórico, Stock Mínimo, Autocompletado y Reportes/Auditoría.
  - [x] Formalización del Backlog del Producto en GitHub Projects.

---

 🤝 5. Acuerdos del Equipo (DoR & DoD)

* **Definition of Ready (DoR):** Un Issue se considera listo para ingresar al Sprint cuando posee descripción clara, criterios de aceptación definidos, etiqueta de prioridad, asignación de Story Points y un responsable (Assignee) asignado.
* **Definition of Done (DoD):** Una tarea se da por completada cuando los criterios de aceptación han sido verificados, la documentación o código se encuentra integrada en el repositorio oficial, se revisó en Pull Request y la tarjeta en el tablero Kanban cambió al estado *Done*.

## 🎯 Sprint Planning (Planificación del Sprint 2)


<div align="center">
  <img src="https://github.com/user-attachments/assets/68e3ea5b-17bd-4918-8dab-29feb68aa9a3" alt="Sprint Planning" width="100%" />
</div>