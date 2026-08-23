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

🎯 1. Objetivo del Sprint (Sprint Goal)
Avanzar en la definición funcional y técnica del sistema **CareStock**, documentando los requerimientos funcionales detallados para los módulos de inventario, alertas y reportes, definiendo el modelo relacional de la base de datos a partir del MER existente, investigando la implementación técnica en Oracle Database y realizando el seguimiento del avance del sprint para garantizar el cumplimiento de los entregables.

---

 📊 2. Capacidad del Equipo y Resumen

| Indicador | Valor |
| :--- | :--- |
| **Total de Story Points Planificados** | `14 Puntos de Historia` |
| **Total de Hitos Unificados Comprometidos** | `5 Hitos Unificados (HU.6 a HU.10)` |
| **Estrategia de Estimación** | Tallas de Camiseta (S, M, L) asignadas a Puntos de Historia (`M = 2 pts`, `L = 4 pts`) |

---

📑 3. Desglose del Sprint Backlog

| Código (Issue) | Descripción / Nombre del Hito Unificado | Responsable (Assignee) | Prioridad | Tamaño / Estimación | Etiquetas (Labels) |
| :--- | :--- | :--- | :---: | :---: | :--- |
| ** (#6)`** | Documentación de Requerimientos Funcionales - Módulo de Inventario y Alertas | Laura Ortiz, Valentina Carrillo | `High` | **L** *(4 pts)* | `Requirements`, `Documentation`, `UI/UX`, `Priority: High`, `Size: L` |
| ** (#7)`** | Documentación de Requerimientos Funcionales - Módulo de Despacho y Reportes | Laura Ortiz, Valentina Carrillo | `High` | **L** *(4 pts)* | `Requirements`, `Documentation`, `UI/UX`, `Priority: High`, `Size: L` |
| **(#8)`** | Definición del Modelo Relacional a partir del MER | Mateo Salazar | `High` | **M** *(2 pts)* | `Database`, `Design`, `Priority: High`, `Size: M` |
| **(#9)`** | Investigación de Implementación en Oracle Database | Alejandro Rodríguez, Santiago Cadena | `High` | **M** *(2 pts)* | `Database`, `Backend`, `Research`, `Priority: High`, `Size: M` |
| **(#10)`** | Seguimiento de Tareas y Coordinación del Sprint | Laura Ortiz | `Medium` | **M** *(2 pts)* | `Management`, `Documentation`, `Priority: Medium`, `Size: M` |

---

 🔍 4. Detalle y Criterios de Aceptación por Hito Unificado

 🔹  (#6) – Documentación de Requerimientos Funcionales: Módulo de Inventario y Alertas
* **Descripción:** Documentar de manera detallada los requerimientos funcionales del sistema enfocados en los módulos de gestión de inventario (entradas, lotes, stock) y sistema de alertas (vencimiento y stock mínimo), especificando flujos, reglas de negocio y validaciones necesarias para la operación del Jefe de Farmacia y el Auxiliar.
* **Criterios de Aceptación:**
  - [ ] Documentación detallada de los requerimientos funcionales para el módulo de inventario (registro de entradas, carga de lotes, gestión de stock mínimo).
  - [ ] Documentación detallada de los requerimientos funcionales para el módulo de alertas (cálculo de vencimiento a 30/60 días, panel semafórico, notificaciones).
  - [ ] Especificación de reglas de negocio y validaciones por cada funcionalidad.
  - [ ] Vinculación de los requerimientos con las historias de usuario definidas en el Sprint 1.
  - [ ] Revisión y validación de los requerimientos con el Product Owner.

---

 🔹(#7) – Documentación de Requerimientos Funcionales: Módulo de Despacho y Reportes
* **Descripción:** Documentar los requerimientos funcionales del sistema enfocados en los módulos de despacho de medicamentos (con lógica FEFO) y generación de reportes (historial de movimientos, productos agotados, mermas por vencimiento), especificando flujos, reglas de negocio y formatos de salida.
* **Criterios de Aceptación:**
  - [ ] Documentación detallada de los requerimientos funcionales para el módulo de despacho (lógica FEFO, sugerencia de lote, descuento de inventario).
  - [ ] Documentación detallada de los requerimientos funcionales para el módulo de reportes (tipos de reporte, filtros, formatos PDF/Excel).
  - [ ] Especificación de reglas de negocio y validaciones por cada funcionalidad.
  - [ ] Vinculación de los requerimientos con las historias de usuario definidas en el Sprint 1.
  - [ ] Revisión y validación de los requerimientos con el Product Owner.

---

 🔹(#8) – Definición del Modelo Relacional a partir del MER
* **Descripción:** A partir del Modelo Entidad-Relación (MER) diseñado en el Sprint 1, elaborar el modelo relacional definitivo, definiendo tablas, atributos, tipos de datos, claves primarias, claves foráneas y restricciones de integridad referencial que serán implementadas en Oracle Database.
* **Criterios de Aceptación:**
  - [ ] Definición completa del modelo relacional con todas las tablas necesarias (`usuarios`, `roles`, `productos`, `lotes`, `movimientos`, `alertas`, `configuraciones`, `proveedores`).
  - [ ] Especificación de atributos, tipos de datos y restricciones (`PK`, `FK`, `NOT NULL`, `CHECK`) para cada tabla.
  - [ ] Diagrama del modelo relacional documentado y approved por el equipo técnico.
  - [ ] Script DDL inicial con la estructura definida.
  - [ ] Validación del modelo con los casos de uso y requerimientos funcionales.

---

 🔹(#9) – Investigación de Implementación en Oracle Database
* **Descripción:** Investigar y documentar la implementación técnica de la base de datos en Oracle Database, definiendo la configuración del entorno de desarrollo, las herramientas de conexión, los scripts de creación de tablas y las consideraciones de rendimiento y seguridad para el sistema CareStock.
* **Criterios de Aceptación:**
  - [ ] Documentación de la configuración del entorno Oracle Database (versión, requisitos, instalación).
  - [ ] Definición de la estrategia de conexión JDBC y herramientas de administración (DataGrip, SQL Developer, Docker).
  - [ ] Elaboración de los scripts DDL completos para la creación de todas las tablas y restricciones.
  - [ ] Elaboración de scripts DML básicos para la población inicial de datos (catálogo de medicamentos, roles, usuarios de prueba).
  - [ ] Documentación de buenas prácticas de seguridad (encriptación, usuarios y permisos) en Oracle.
  - [ ] Inspección y versionamiento de los scripts en el repositorio de GitHub.

---

 🔹(#10) – Seguimiento de Tareas y Coordinación del Sprint
* **Descripción:** Realizar el seguimiento activo de las tareas asignadas durante el Sprint 2, garantizando que el equipo avance según lo planificado, identificando y resolviendo impedimentos, facilitando las ceremonias Scrum y actualizando el tablero de trabajo en GitHub Projects.
* **Criterios de Aceptación:**
  - [ ] Facilitación de las ceremonias Scrum (Daily Standups, Sprint Review, Sprint Retrospective).
  - [ ] Actualización diaria del tablero de trabajo en GitHub Projects.
  - [ ] Identificación y gestión de impedimentos que afecten el avance del equipo.
  - [ ] Seguimiento del cumplimiento de los criterios de aceptación de cada HU.
  - [ ] Reporte de avance del sprint al Product Owner.
  - [ ] Documentación de lecciones aprendidas y ajustes para sprints futuros.

---

 📌 5. Notas Adicionales

| Aspecto | Detalle |
| :--- | :--- |
| **Dependencias** | La definición del modelo relacional (`HU.8`) depende del MER desarrollado en el Sprint 1. |
| **Colaboraciones** | **Laura** y **Valentina** trabajarán de manera conjunta en los requerimientos funcionales (`#6` y `#7`). **Alejandro** y **Santiago** investigarán la implementación en Oracle (`#9`) en paralelo con la definición del modelo por parte de **Mateo** (`#9`). |
| **Entregable clave** | Al finalizar el Sprint 2, se debe contar con el modelo relacional definitivo y los scripts DDL listos para ser implementados en el Sprint 3. |

## 🎯 Sprint Planning (Planificación del Sprint 3)

* **Fecha:** 24 de Agosto de 2026
* **Duración:** 60 minutos
* **Asistentes:** Todo el equipo (Mateo Salazar, Laura Ortiz, Valentina Carrillo, Alejandro Rodríguez, Santiago Cadena)

---

 🎯 1. Objetivo del Sprint (Sprint Goal)

Construir e implementar la base de datos en Oracle Database ejecutando los scripts DDL y DML para el esquema relacional de CareStock, diseñar el diagrama de clases del dominio del sistema y elaborar los diagramas de secuencia para los flujos operativos principales (despacho FEFO, ingreso de lotes y emisión de alertas), garantizando la integridad de la arquitectura y la coordinación efectiva del equipo.

---

 📊 2. Capacidad del Equipo y Resumen

| Indicador | Valor |
| :--- | :--- |
| **Total de Story Points Planificados** | 14 Puntos de Historia |
| **Total de Hitos Unificados Comprometidos** | 5 Hitos Unificados (HU.11 a HU.15) |
| **Estrategia de Estimación** | Tallas de Camiseta (S, M, L) asignadas a Puntos de Historia (S = 1 pt, M = 2 pts, L = 4 pts) |

---

 📑 3. Desglose del Sprint Backlog

| Código (Issue) | Descripción / Nombre del Hito Unificado | Responsable (Assignee) | Prioridad | Tamaño / Estimación | Etiquetas (Labels) |
| :---: | :--- | :--- | :---: | :---: | :--- |
| **#11** | Construcción e Implementación Física de la BD en Oracle | Alejandro Rodríguez, Santiago Cadena | High | L (4 pts) | `Database`, `Backend`, `Oracle`, `Priority: High`, `Size: L` |
| **#12** | Elaboración del Diagrama de Clases del Sistema CareStock | Mateo Salazar | High | M (2 pts) | `Architecture`, `UML`, `Design`, `Priority: High`, `Size: M` |
| **#13** | Modelado de Diagramas de Secuencia para Procesos Clave | Laura Ortiz, Valentina Carrillo | High | L (4 pts) | `UML`, `Documentation`, `Design`, `Priority: High`, `Size: L` |
| **#14** | Población Inicial de Datos (DML) y Validaciones de Integridad | Santiago Cadena, Alejandro Rodríguez | Medium | M (2 pts) | `Database`, `Testing`, `Priority: Medium`, `Size: M` |
| **#15** | Seguimiento de Tareas y Coordinación del Sprint 3 | Laura Ortiz | Medium | M (2 pts) | `Management`, `Documentation`, `Priority: Medium`, `Size: M` |

---

 🔍 4. Detalle y Criterios de Aceptación por Hito Unificado

 🔹 (#11) – Construcción e Implementación Física de la BD en Oracle

* **Descripción:** Ejecutar los scripts DDL para la creación física del esquema relacional en Oracle Database, configurando tablas, claves primarias (PK), claves foráneas (FK), secuencias, triggers para autoincrementables y restricciones de integridad (`CHECK`, `UNIQUE`, `NOT NULL`).
* **Criterios de Aceptación:**
  - [ ] Ejecución exitosa de los scripts DDL en la instancia de Oracle Database (local/Docker/Cloud).
  - [ ] Creación de todas las tablas principales (`USUARIOS`, `ROLES`, `PRODUCTOS`, `LOTES`, `MOVIMIENTOS`, `ALERTAS`, `PROVEEDORES`).
  - [ ] Implementación de claves primarias, foráneas y restricciones de integridad relacional.
  - [ ] Creación de secuencias o triggers requeridos para la generación de IDs automáticos.
  - [ ] Verificación de consultas de prueba iniciales de infraestructura sin errores DDL.

---

 🔹 (#12) – Elaboración del Diagrama de Clases del Sistema CareStock

* **Descripción:** Diseñar el primer diagrama de clases orientado a objetos a partir del modelo relacional y las historias de usuario, identificando las entidades de dominio, atributos, métodos principales, relaciones (asociación, agregación, composición e herencia) y multiplicidad.
* **Criterios de Aceptación:**
  - [ ] Diagrama de clases elaborado en herramienta UML (StarUML, Draw.io o PlantUML).
  - [ ] Representación de clases principales (`Producto`, `Lote`, `Movimiento`, `Alerta`, `Usuario`, `Rol`, `Proveedor`).
  - [ ] Definición explícita de visibilidad de atributos (`private`, `public`, `protected`), tipos de datos y métodos clave (`crearLote()`, `despacharFEFO()`, `evaluarVencimientos()`).
  - [ ] Definición clara de multiplicidades y relaciones entre clases.
  - [ ] Revisión y validación del diagrama con el equipo técnico de desarrollo.

---

 🔹 (#13) – Modelado de Diagramas de Secuencia para Procesos Clave

* **Descripción:** Diseñar los diagramas de secuencia UML para modelar la interacción temporal entre los actores, la interfaz gráfica, los controladores y la base de datos en las tres funcionalidades prioritarias: Registro/Carga de Lote, Despacho FEFO y Notificación/Generación de Alertas.
* **Criterios de Aceptación:**
  - [ ] Elaboración del diagrama de secuencia para el flujo de Ingreso/Recepción de Lote.
  - [ ] Elaboración del diagrama de secuencia para el flujo de Despacho con Regla FEFO (First Expired, First Out).
  - [ ] Elaboración del diagrama de secuencia para el flujo de Evaluación y Notificación Semafórica de Alertas.
  - [ ] Inclusión de actores (Jefe de Farmacia, Auxiliar de Farmacia), objetos del sistema, mensajes síncronos/asíncronos y respuestas.
  - [ ] Documentación explicativa de cada diagrama adjunta en la Wiki del repositorio.

---

 🔹 (#14) – Población Inicial de Datos (DML) y Validaciones de Integridad

* **Descripción:** Desarrollar los scripts DML para la inserción de datos semilla (*seed data*) necesarios para la operación inicial del sistema (roles de sistema, catálogo básico de medicamentos, parámetros de alertas y usuarios de prueba), realizando pruebas de integridad de datos.
* **Criterios de Aceptación:**
  - [ ] Script DML con datos maestro (roles Jefe de Farmacia, Auxiliar, datos de prueba).
  - [ ] Script DML con catálogo inicial de medicamentos (tipos de presentación, concentraciones, lotes de prueba con fechas futuras y próximas a vencer).
  - [ ] Pruebas de inserción y validación de restricciones (`CHECK` de fechas, FK vigentes).
  - [ ] Versionamiento de los archivos `.sql` en la carpeta oficial del repositorio GitHub.

---

🔹 (#15) – Seguimiento de Tareas y Coordinación del Sprint 3

* **Descripción:** Realizar la facilitación de reuniones diarias (*Daily Standups*), actualización continua de tareas en GitHub Projects, resolución de bloqueos técnicos y preparación del entregable para la revisión del Sprint.
* **Criterios de Aceptación:**
  - [ ] Realización y registro de las sesiones de Daily Standup.
  - [ ] Tablero de GitHub Projects actualizado en tiempo real.
  - [ ] Identificación, registro y gestión activa de bloqueos técnicos.
  - [ ] Preparación y revisión de entregables previos a la Demo del Sprint 3.

---

 📌 5. Notas Adicionales

| Aspecto | Detalle |
| :--- | :--- |
| **Dependencias** | Los diagramas de secuencia (#13) y de clases (#12) toman como base las especificaciones funcionales documentadas en el Sprint 2 (#6 y #7). La creación de la BD (#11) utiliza el modelo relacional aprobado en la HU.8. |
| **Colaboraciones** | Alejandro y Santiago trabajarán de la mano en los scripts Oracle (#11 y #14). Mateo liderará la arquitectura estática con el diagrama de clases (#12), mientras Laura y Valentina definen el comportamiento dinámico con los diagramas de secuencia (#13). |
| **Entregables clave** | Al finalizar el Sprint 3, se contará con la base de datos funcional en Oracle con datos semilla, el diagrama de clases del sistema y 3 diagramas de secuencia clave listos para iniciar la fase de desarrollo/codificación en el Sprint 4. |

