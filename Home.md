# 🏥 CareStock — Wiki del Proyecto
Bienvenido a la Wiki oficial de **CareStock**, el sistema SaaS de gestión y control de inventarios hospitalarios y farmacéuticos. Toda la documentación técnica, arquitectónica y de gestión ágil se encuentra versionada directamente en el repositorio principal para garantizar trazabilidad.

---

## 📌 Navegación Rápida por el Repositorio

A continuación se detalla la estructura y contenido de cada sección del repositorio:

### 🏛️ 1. Arquitectura y Diseño (`/docs/architecture/`)
Espacio dedicado a la especificación técnica, modelos UML y proyecciones de escalabilidad del sistema.
* **[Diagrama de Componentes y Visión Futura](https://github.com/puj-course/FIS_2630_1204_G1/blob/main/docs/architecture/ARQUITECTURA_FUTURA.md):** Especificación C4Context para la transición de la arquitectura monolítica a microservicios.
* **[Diagrama de Despliegue e Infraestructura](https://github.com/puj-course/FIS_2630_1204_G1/blob/main/docs/architecture/DIAGRAMA_DESPLIEGUE.md):** Mapeo de nodos en la nube, orquestación con Docker/K8s, balanceo de carga, Redis y Neon PostgreSQL.
* [Diagrama de Clases](https://github.com/puj-course/FIS_2630_1204_G1/blob/main/docs/architecture/Docpoo.md): Modelo estático del sistema que define la estructura principal, incluyendo las clases, sus atributos, métodos y las relaciones de asociación, herencia o dependencia entre ellas. 
* [Diagrama entidad relacion base de datos](https://github.com/puj-course/FIS_2630_1204_G1/blob/main/docs/architecture/DocBase.md): Modelo conceptual y lógico que representa la estructura de almacenamiento de los datos del sistema, detallando las entidades, sus atributos y las relaciones de cardinalidad entre ellas.

---

### 🔄 2. Gestión Ágil y Proceso (`/docs/scrum/`)
Registro inmutable de la metodología de desarrollo, reuniones y seguimiento del backlog.
* **[Historias de Usuario y Backlog](https://github.com/orgs/puj-course/projects/94:** Backlog inicial bajo el formato INVEST, criterios de aceptación e integración con catálogo INVIMA.
* **[Evidencia de Rituales de los Sprints](https://github.com/puj-course/FIS_2630_1204_G1/tree/main/docs/scrum/SprintPlaning):** Registros de Sprint Planning,Sprint Review y Retrospectiva avalada por el QA Lead.

---

### 💻 3. Código Fuente y Prototipo (`/src/`)
Contiene la implementación real del primer incremento funcional.
* **[Código Fuente Java](https://github.com/puj-course/FIS_2630_1204_G1/tree/main/src/main/java/com/carestock):** Módulos del sistema (Controladores, Vistas en JavaFX, Modelos y DAO de persistencia JDBC).
---

## 🚀 Guía de Inicio Rápido (Quick Start)

Para clonar, compilar y ejecutar el prototipo de CareStock en tu entorno local, consulta la sección de instalación en la página principal:
👉 **[Ver Instrucciones de Ejecución en el README.md](https://github.com/puj-course/FIS_2630_1204_G1/blob/main/README.md)**