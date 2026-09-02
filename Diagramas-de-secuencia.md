# Documentación de Diagramas de Secuencia — Sprint 3
## Hito #13: Modelado de Diagramas de Secuencia para Procesos Clave
**Autoras:** Laura Ortiz, Valentina Carrillo
**Proyecto:** CareStock

---

## 1. Diagrama de Secuencia — Ingreso / Recepción de Lote

### Objetivo
Modelar la interacción entre el Auxiliar de Farmacia y el sistema al momento de registrar un nuevo lote de producto en el inventario, garantizando que solo se almacenen lotes con datos válidos (producto existente y fecha de vencimiento correcta).

### Actores y objetos participantes
- **Auxiliar de Farmacia** (actor)
- **Pantalla de Registro** (interfaz)
- **Controlador Lotes** (lógica de negocio)
- **Controlador Productos** (lógica de negocio)
- **Base de Datos Oracle** (persistencia)

### Descripción del flujo
1. El Auxiliar de Farmacia ingresa los datos del lote (producto, cantidad, lote, vencimiento, ubicación) en la Pantalla de Registro.
2. La pantalla envía la solicitud de registro al Controlador Lotes.
3. El Controlador Lotes verifica, a través del Controlador Productos, que el producto exista en la base de datos.
4. Si el producto **no existe**, el sistema muestra un mensaje de error y detiene el proceso (rama alternativa `Producto no existe`).
5. Si el producto **existe**, el Controlador Lotes valida la fecha de vencimiento ingresada.
6. Si la fecha **es inválida** (por ejemplo, anterior a la fecha actual), se muestra un mensaje de error (rama alternativa `Fecha inválida`).
7. Si la fecha **es válida**, se guarda el nuevo lote mediante un `INSERT INTO LOTES` en Oracle, se recibe la confirmación de inserción y se notifica al Auxiliar que el lote quedó registrado exitosamente.

### Reglas de negocio representadas
- No se permite registrar lotes de productos que no estén previamente dados de alta en el catálogo.
- No se permite registrar lotes con fecha de vencimiento inválida, como control de integridad previo a la restricción `CHECK` definida en la base de datos (Hito #11).

---

## 2. Diagrama de Secuencia — Despacho con Regla FEFO (First Expired, First Out)

### Objetivo
Modelar el proceso de despacho de medicamentos aplicando la política **FEFO**, que prioriza la salida de los lotes con fecha de vencimiento más próxima, e incorporar la clasificación semafórica de vencimiento en la selección.

### Actores y objetos participantes
- **Auxiliar de Farmacia** (actor)
- **Pantalla de Despacho** (interfaz)
- **Controlador Despacho** (lógica de negocio)
- **Controlador Lotes** (lógica de negocio)
- **Base de Datos Oracle** (persistencia)

### Descripción del flujo
1. El Auxiliar de Farmacia selecciona el medicamento e ingresa la cantidad a despachar.
2. La Pantalla de Despacho solicita al Controlador Despacho los lotes disponibles del medicamento.
3. El Controlador Lotes consulta en Oracle los lotes ordenados ascendentemente por fecha de vencimiento (`ORDER BY fecha_vencimiento ASC`), aplicando la regla FEFO.
4. Se retorna el lote seleccionado (el más próximo a vencer) y se clasifica según semáforo (Rojo, Amarillo, Verde).
5. **Validación de stock del lote (`alt`):**
   - Si el **stock del lote seleccionado es insuficiente**, el sistema busca automáticamente el siguiente lote disponible según FEFO.
   - Si el **stock es suficiente**, se valida contra la cantidad solicitada.
6. **Validación de stock total (`alt`):**
   - Si el **stock total es insuficiente**, se muestra un mensaje de error y se detiene el despacho.
   - Si el **stock es suficiente**, se descuenta la cantidad del lote (`UPDATE LOTES SET cantidad = cantidad - X`), se registra el movimiento de salida (`INSERT INTO MOVIMIENTOS`) y se confirma el despacho al Auxiliar.

### Reglas de negocio representadas
- Priorización estricta por fecha de vencimiento más próxima (FEFO).
- Manejo de casos límite: lote individual insuficiente vs. stock total insuficiente en todos los lotes del producto.
- Trazabilidad de cada salida mediante el registro en la tabla de movimientos.

---

## 3. Diagrama de Secuencia — Evaluación y Notificación Semafórica de Alertas

### Objetivo
Modelar dos escenarios relacionados con el sistema de alertas de vencimiento: (a) la evaluación automática y programada del inventario, y (b) la consulta manual del panel de alertas por parte del Jefe de Farmacia.

### Actores y objetos participantes
- **Sistema (Tarea Programada)** (actor/disparador automático)
- **Jefe de Farmacia** (actor)
- **Módulo de Alertas** (lógica de negocio)
- **Controlador Alertas** (lógica de negocio)
- **Controlador Lotes** (lógica de negocio)
- **Base de Datos Oracle** (persistencia)
- **Pantalla de Alertas** (interfaz)

### Descripción del flujo
**a) Evaluación automática (proceso programado):**
1. El sistema ejecuta la tarea programada de evaluación (por ejemplo, cada 24 horas).
2. El Módulo de Alertas solicita al Controlador Lotes la evaluación de todos los lotes vigentes.
3. El Controlador Lotes consulta en Oracle los lotes con fecha de vencimiento próxima o vencida.
4. Se retornan los lotes junto con sus fechas de vencimiento.
5. El Módulo de Alertas clasifica cada lote según la regla semafórica:
   - **Rojo:** vence en ≤ 10 días.
   - **Amarillo:** vence entre 11 y 30 días.
   - **Verde:** vence en > 30 días.
6. Se guarda la clasificación resultante en la base de datos y se confirma la actualización.
7. Se envía una notificación al Jefe de Farmacia informando el estado del inventario.

**b) Consulta manual del panel de alertas:**
1. El Jefe de Farmacia accede al panel de alertas.
2. La Pantalla de Alertas solicita al Controlador Alertas los lotes clasificados.
3. El Controlador Alertas consulta en Oracle las clasificaciones vigentes.
4. Se retorna el panel semafórico con los lotes agrupados por color de alerta.

### Reglas de negocio representadas
- Automatización de la evaluación de vencimientos sin intervención manual (mensaje disparado por tarea programada, de naturaleza asíncrona).
- Clasificación semafórica estandarizada con los mismos umbrales usados en el proceso de despacho FEFO, garantizando consistencia entre módulos.
- Separación clara entre el proceso batch de evaluación y la consulta interactiva del usuario.

---

## Notas de Trazabilidad
Los tres diagramas se derivan de las especificaciones funcionales documentadas en el Sprint 2 (Hitos #6 y #7) y son consistentes con el modelo relacional aprobado en la Hito #8, implementado físicamente en Oracle en el Hito #11. Los objetos y controladores representados en los diagramas corresponden directamente a las clases definidas en el Diagrama de Clases del Hito #12 (`Producto`, `Lote`, `Movimiento`, `Alerta`), y a sus métodos clave (`crearLote()`, `despacharFEFO()`, `evaluarVencimientos()`).

### Diagramas

<img width="1159" height="904" alt="1Fundamentos" src="https://github.com/user-attachments/assets/1ac75696-a3cc-45ab-bfc5-c81952574f81" />
<img width="1192" height="916" alt="2Fundamentos" src="https://github.com/user-attachments/assets/503a63b5-9689-448d-ba7c-b0bdd3a76d23" />
<img width="1600" height="809" alt="3Fundamentos" src="https://github.com/user-attachments/assets/e9d06431-8ede-4556-b9b4-ab0b85203008" />

Lo hicimos entre Valentina y Laura, sin embargo, lo subo yo ya que mi compañera no tiene acceso al repositorio

Valentina: Ya tengo acceso al repositorio, subimos los diagramas las dos


