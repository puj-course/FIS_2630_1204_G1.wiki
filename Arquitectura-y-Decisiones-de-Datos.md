## 📊 Evaluación Arquitectónica: Base de Datos Propia vs. API Externa (HU.3)

| Criterio | Base de Datos Propia (Seleccionada) | API Externa |
| :--- | :--- | :--- |
| **Control de datos** | **Total**, propio del equipo | Limitado al proveedor externo |
| **Cumplimiento normativo** | **Alto**, auditable y trazable en Colombia | Depende de la adaptación del proveedor |
| **Velocidad de implementación** | Más lenta (carga manual/semimanual de catálogo) | Rápida (catálogo ya poblado) |
| **Disponibilidad** | **Garantizada**, sin dependencia de terceros | Sujeta a disponibilidad y latencia externa |
| **Costos recurrentes** | **Bajos** (infraestructura propia) | Posibles tarifas por consumo por petición |

**Decisión Tomada:** Se optó por construir una **Base de Datos Propia**, priorizando la soberanía de los datos, la disponibilidad continua en mostrador, el control estricto del criterio FEFO y la trazabilidad requerida por la normativa sanitaria colombiana.

---

## 🛠️ Stack Técnico de Persistencia (HU.4)

* **Motor de Base de Datos:** `Oracle Database`
  * Elección empresarial con soporte para transacciones robustas, control de accesos estricto y triggers PL/SQL para la generación automática de alertas semafóricas.
* **Entorno de Administración (IDE):** `JetBrains DataGrip`
  * Gestión de conectividad vía JDBC, depuración de scripts DDL/DML, ingeniería inversa para diagramas Entidad-Relación y versionado de scripts en el repositorio.
* **Infraestructura:** `Docker Container`
  * Despliegue estandarizado del motor Oracle para garantizar un entorno idéntico entre desarrollo y pruebas.