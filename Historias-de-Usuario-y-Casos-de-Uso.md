## 📋 Casos de Uso Detallados (Selección)

### CU-01: Gestión de Inventario General
* **Actor:** Jefe de Farmacia
* **Descripción:** Visualizar el estado completo del inventario, incluyendo cantidades, lotes, fechas de vencimiento y ubicaciones físicas.
* **Precondición:** Usuario autenticado con permisos de administración.
* **Flujo Principal:** 1. Acceder al módulo de inventario → 2. Mostrar listado completo → 3. Aplicar filtros → 4. Presentar resultados en tiempo real.
* **Postcondición:** Visibilidad completa del inventario.

### CU-06: Registro de Entrada de Nuevos Lotes
* **Actor:** Auxiliar de Farmacia
* **Descripción:** Registrar la entrada de nuevos productos o reabastecimientos ingresando cantidad, número de lote, vencimiento y ubicación.
* **Precondición:** Producto existente en el catálogo base (o creación en flujo alternativo).
* **Flujo Principal:** 1. Acceder a entradas → 2. Buscar producto por nombre/principio activo → 3. Autocompletar datos técnicos → 4. Ingresar lote, vencimiento, cantidad y ubicación → 5. Confirmar y actualizar inventario.
* **Postcondición:** Inventario actualizado con el nuevo lote.

### CU-08: Despacho de Medicamentos (Criterio FEFO)
* **Actor:** Auxiliar de Farmacia
* **Descripción:** Registrar salida sugiriendo automáticamente el lote más próximo a vencer para priorizar su entrega.
* **Precondición:** Producto con stock disponible.
* **Flujo Principal:** 1. Acceder a despacho → 2. Buscar medicamento → 3. El sistema sugiere el lote más próximo a vencer → 4. Confirmar cantidad → 5. Descontar del inventario.
* **Postcondición:** Inventario actualizado con la salida.