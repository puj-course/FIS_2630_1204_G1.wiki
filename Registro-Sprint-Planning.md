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

**Fecha:** 18 de Agosto de 2026  
**Duración:** 60 minutos  
**Asistentes:** Todo el equipo (*Mateo Salazar, Laura Ortiz, Valentina Carrillo, Alejandro Rodríguez, Santiago Cadena*)

---

## 🎯 1. Objetivo del Sprint (Sprint Goal)
Avanzar en la definición funcional y técnica del sistema **CareStock**, documentando los requerimientos funcionales detallados para los módulos de inventario, alertas y reportes, definiendo el modelo relacional de la base de datos a partir del MER existente, investigando la implementación técnica en Oracle Database y realizando el seguimiento del avance del sprint para garantizar el cumplimiento de los entregables.

---

## 📊 2. Capacidad del Equipo y Resumen

| Indicador | Valor |
| :--- | :--- |
| **Total de Story Points Planificados** | `14 Puntos de Historia` |
| **Total de Hitos Unificados Comprometidos** | `5 Hitos Unificados (HU.6 a HU.10)` |
| **Estrategia de Estimación** | Tallas de Camiseta (S, M, L) asignadas a Puntos de Historia (`M = 2 pts`, `L = 4 pts`) |

---

## 📑 3. Desglose del Sprint Backlog

| Código (Issue) | Descripción / Nombre del Hito Unificado | Responsable (Assignee) | Prioridad | Tamaño / Estimación | Etiquetas (Labels) |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **`HU.6 (#6)`** | Documentación de Requerimientos Funcionales - Módulo de Inventario y Alertas | Laura Ortiz, Valentina Carrillo | `High` | **L** *(4 pts)* | `Requirements`, `Documentation`, `UI/UX`, `Priority: High`, `Size: L` |
| **`HU.7 (#7)`** | Documentación de Requerimientos Funcionales - Módulo de Despacho y Reportes | Laura Ortiz, Valentina Carrillo | `High` | **L** *(4 pts)* | `Requirements`, `Documentation`, `UI/UX`, `Priority: High`, `Size: L` |
| **`HU.8 (#8)`** | Definición del Modelo Relacional a partir del MER | Mateo Salazar | `High` | **M** *(2 pts)* | `Database`, `Design`, `Priority: High`, `Size: M` |
| **`HU.9 (#9)`** | Investigación de Implementación en Oracle Database | Alejandro Rodríguez, Santiago Cadena | `High` | **M** *(2 pts)* | `Database`, `Backend`, `Research`, `Priority: High`, `Size: M` |
| **`HU.10 (#10)`** | Seguimiento de Tareas y Coordinación del Sprint | Laura Ortiz | `Medium` | **M** *(2 pts)* | `Management`, `Documentation`, `Priority: Medium`, `Size: M` |

---

## 🔍 4. Detalle y Criterios de Aceptación por Hito Unificado

### 🔹 HU.6 (#6) – Documentación de Requerimientos Funcionales: Módulo de Inventario y Alertas
* **Descripción:** Documentar de manera detallada los requerimientos funcionales del sistema enfocados en los módulos de gestión de inventario (entradas, lotes, stock) y sistema de alertas (vencimiento y stock mínimo), especificando flujos, reglas de negocio y validaciones necesarias para la operación del Jefe de Farmacia y el Auxiliar.
* **Criterios de Aceptación:**
  - [ ] Documentación detallada de los requerimientos funcionales para el módulo de inventario (registro de entradas, carga de lotes, gestión de stock mínimo).
  - [ ] Documentación detallada de los requerimientos funcionales para el módulo de alertas (cálculo de vencimiento a 30/60 días, panel semafórico, notificaciones).
  - [ ] Especificación de reglas de negocio y validaciones por cada funcionalidad.
  - [ ] Vinculación de los requerimientos con las historias de usuario definidas en el Sprint 1.
  - [ ] Revisión y validación de los requerimientos con el Product Owner.

---

### 🔹 HU.7 (#7) – Documentación de Requerimientos Funcionales: Módulo de Despacho y Reportes
* **Descripción:** Documentar los requerimientos funcionales del sistema enfocados en los módulos de despacho de medicamentos (con lógica FEFO) y generación de reportes (historial de movimientos, productos agotados, mermas por vencimiento), especificando flujos, reglas de negocio y formatos de salida.
* **Criterios de Aceptación:**
  - [ ] Documentación detallada de los requerimientos funcionales para el módulo de despacho (lógica FEFO, sugerencia de lote, descuento de inventario).
  - [ ] Documentación detallada de los requerimientos funcionales para el módulo de reportes (tipos de reporte, filtros, formatos PDF/Excel).
  - [ ] Especificación de reglas de negocio y validaciones por cada funcionalidad.
  - [ ] Vinculación de los requerimientos con las historias de usuario definidas en el Sprint 1.
  - [ ] Revisión y validación de los requerimientos con el Product Owner.

---

### 🔹 HU.8 (#8) – Definición del Modelo Relacional a partir del MER
* **Descripción:** A partir del Modelo Entidad-Relación (MER) diseñado en el Sprint 1, elaborar el modelo relacional definitivo, definiendo tablas, atributos, tipos de datos, claves primarias, claves foráneas y restricciones de integridad referencial que serán implementadas en Oracle Database.
* **Criterios de Aceptación:**
  - [ ] Definición completa del modelo relacional con todas las tablas necesarias (`usuarios`, `roles`, `productos`, `lotes`, `movimientos`, `alertas`, `configuraciones`, `proveedores`).
  - [ ] Especificación de atributos, tipos de datos y restricciones (`PK`, `FK`, `NOT NULL`, `CHECK`) para cada tabla.
  - [ ] Diagrama del modelo relacional documentado y approved por el equipo técnico.
  - [ ] Script DDL inicial con la estructura definida.
  - [ ] Validación del modelo con los casos de uso y requerimientos funcionales.

---

### 🔹 HU.9 (#9) – Investigación de Implementación en Oracle Database
* **Descripción:** Investigar y documentar la implementación técnica de la base de datos en Oracle Database, definiendo la configuración del entorno de desarrollo, las herramientas de conexión, los scripts de creación de tablas y las consideraciones de rendimiento y seguridad para el sistema CareStock.
* **Criterios de Aceptación:**
  - [ ] Documentación de la configuración del entorno Oracle Database (versión, requisitos, instalación).
  - [ ] Definición de la estrategia de conexión JDBC y herramientas de administración (DataGrip, SQL Developer, Docker).
  - [ ] Elaboración de los scripts DDL completos para la creación de todas las tablas y restricciones.
  - [ ] Elaboración de scripts DML básicos para la población inicial de datos (catálogo de medicamentos, roles, usuarios de prueba).
  - [ ] Documentación de buenas prácticas de seguridad (encriptación, usuarios y permisos) en Oracle.
  - [ ] Inspección y versionamiento de los scripts en el repositorio de GitHub.

---

### 🔹 HU.10 (#10) – Seguimiento de Tareas y Coordinación del Sprint
* **Descripción:** Realizar el seguimiento activo de las tareas asignadas durante el Sprint 2, garantizando que el equipo avance según lo planificado, identificando y resolviendo impedimentos, facilitando las ceremonias Scrum y actualizando el tablero de trabajo en GitHub Projects.
* **Criterios de Aceptación:**
  - [ ] Facilitación de las ceremonias Scrum (Daily Standups, Sprint Review, Sprint Retrospective).
  - [ ] Actualización diaria del tablero de trabajo en GitHub Projects.
  - [ ] Identificación y gestión de impedimentos que afecten el avance del equipo.
  - [ ] Seguimiento del cumplimiento de los criterios de aceptación de cada HU.
  - [ ] Reporte de avance del sprint al Product Owner.
  - [ ] Documentación de lecciones aprendidas y ajustes para sprints futuros.

---

## 🤝 5. Acuerdos del Equipo (DoR & DoD)

### 📌 Definition of Ready (DoR)
Un Issue se considera listo para ingresar al Sprint cuando posee:
1. Descripción clara.
2. Criterios de aceptación definidos.
3. Etiqueta de prioridad.
4. Asignación de Story Points.
5. Un responsable (*Assignee*) asignado.

### 🏁 Definition of Done (DoD)
Una tarea se da por completada cuando:
1. Los criterios de aceptación han sido verificados.
2. La documentación o código se encuentra integrada en el repositorio oficial.
3. Se revisó mediante **Pull Request**.
4. La tarjeta en el tablero Kanban cambió al estado **Done**.

---

## 📌 6. Notas Adicionales

| Aspecto | Detalle |
| :--- | :--- |
| **Dependencias** | La definición del modelo relacional (`HU.8`) depende del MER desarrollado en el Sprint 1. |
| **Colaboraciones** | **Laura** y **Valentina** trabajarán de manera conjunta en los requerimientos funcionales (`HU.6` y `HU.7`). **Alejandro** y **Santiago** investigarán la implementación en Oracle (`HU.9`) en paralelo con la definición del modelo por parte de **Mateo** (`HU.8`). |
| **Entregable clave** | Al finalizar el Sprint 2, se debe contar con el modelo relacional definitivo y los scripts DDL listos para ser implementados en el Sprint 3. |