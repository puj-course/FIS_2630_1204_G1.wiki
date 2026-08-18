# 01. Visión del Proyecto y Delimitación del Alcance

## Contexto del Sistema
CareStock nace para resolver las necesidades operativas de la gestión directa del mostrador en **farmacias independientes e IPS pequeñas**, garantizando trazabilidad de lotes, control de existencias y cumplimiento normativo en salud (Resolución 1403 de 2007 en Colombia).

---

## Actores del Sistema

| Actor | Rol y Descripción |
| :--- | :--- |
| **Jefe de Farmacia** | Usuario administrativo encargado de la supervisión general, aprobación de pedidos de reabastecimiento, gestión de proveedores y parametrización de alertas. |
| **Auxiliar de Farmacia** | Usuario operativo del día a día del mostrador, encargado de registrar entradas de lotes, realizar búsquedas en tiempo real y gestionar salidas/despachos de medicamentos. |
| **Encargado de Supervisión General (Admin)** | Usuario con visibilidad transversal sobre las operaciones, aprobación final de pedidos de compra y administración de usuarios/permisos. |

---

## ⚙️ Matriz de Funcionalidades Principales

* **Búsqueda y Consulta en Tiempo Real:** Filtrado y verificación instantánea de disponibilidad, lote y ubicación física.
* **Registro de Entradas y Carga de Lotes:** Registro de nuevos productos o reabastecimientos ingresando cantidad, lote, fecha de vencimiento y ubicación.
* **Registro de Salidas / Despacho:** Descuento de unidades vendidas o entregadas sugiriendo automáticamente el lote más próximo a vencer (criterio FEFO).
* **Panel de Alertas Semafóricas:** Indicadores visuales (rojo, amarillo, verde) para identificar rápida y preventivamente medicamentos próximos a vencer (30/60 días).
* **Parametrización de Stock Mínimo:** Definición de umbrales para advertencias automáticas de compra.
* **Autocompletado de Catálogo Base:** Conexión con base de datos propia para cargar automáticamente concentración y registro sanitario al seleccionar un producto.
* **Generación de Reportes e Historiales:** Consolidación de información sobre agotados, mermas por vencimiento e historial de movimientos para auditorías.