### 📶 Modelo entidad-relación

Este módulo describe la estructura relacional del sistema de inventario y trazabilidad de medicamentos... (ver [Figura 1](#figura-1)).

| Entidad | Descripción |
| :--- | :--- |
| **ROLES** | Define los niveles de acceso y permisos dentro del sistema para cada usuario. |
| **USUARIOS** | Almacena las credenciales, estado y datos del personal que opera el sistema. |
| **CATEGORIAS** | Clasificación temática o terapéutica de los productos farmacéuticos. |
| **MEDICAMENTOS** | Ficha técnica principal con datos normativos (INVIMA) y umbrales de stock. |
| **UBICACIONES** | Coordenadas físicas (estante/nivel) donde se almacena la mercancía. |
| **LOTES** | Existencias reales de un producto, controlando vencimiento y cantidad disponible. |
| **LOG_MOVIMIENTOS** | Registro de auditoría que trazabiliza cada entrada, salida o ajuste. |

### Implementacion y relaciones

El modelo entidad-relación es el plano, y el DDL (`CREATE TABLE`) es la construcción real. Cada entidad del diagrama se vuelve una tabla, cada atributo una columna, cada línea de relación una `FOREIGN KEY`, y los símbolos de cardinalidad (uno-a-muchos "patas de gallo") se traducen en qué tabla lleva la FK: por ejemplo, un medicamento tiene muchos lotes, así que `id_medicamento` vive como FK en LOTES.

Hay tres tipos de cardinalidad:

- **Uno a uno (1:1):** una fila de A se relaciona con máximo una fila de B, "un usuario tiene un solo perfil biométrico".
- **Uno a muchos (1:N):** una fila de A puede relacionarse con muchas filas de B, pero cada fila de B pertenece solo a una fila de A, y se ve en la notación "pata de gallo".
- **Muchos a muchos (N:M):** varias filas de A se relacionan con varias de B.

| Relación (1 → N) | Regla de negocio que representa |
| :--- | :--- |
| **ROLES → USUARIOS** | Un rol se asigna a muchos usuarios, pero un usuario tiene un solo rol |
| **CATEGORIAS → MEDICAMENTOS** | Una categoría clasifica muchos medicamentos, cada medicamento tiene una sola categoría |
| **MEDICAMENTOS → LOTES** | Un medicamento puede tener muchos lotes en el tiempo, cada lote es de un solo medicamento |
| **UBICACIONES → LOTES** | Una ubicación física almacena varios lotes, cada lote está en un solo lugar |
| **USUARIOS → LOG_MOVIMIENTOS** | Un usuario ejecuta muchos movimientos, cada movimiento lo hizo un solo usuario |
| **LOTES → LOG_MOVIMIENTOS** | Un lote registra muchos movimientos (entradas, salidas, ajustes), cada movimiento afecta un solo lote |

## Implementación de la base de datos

Usamos MySQL (o PostgreSQL, cualquiera de los dos sirve) porque todo el modelo es relacional, con llaves foráneas bien definidas — no hay razón para meter NoSQL en esto.

La idea es crear las 7 tablas en orden: primero las que no dependen de nadie (ROLES, CATEGORIAS, UBICACIONES), después USUARIOS y MEDICAMENTOS, y al final LOTES y LOG_MOVIMIENTOS, que sí dependen de las anteriores. Cada tabla tiene su ID autoincremental como llave primaria, y las relaciones se hacen con FOREIGN KEY en la tabla que "recibe" la relación (por ejemplo, LOTES tiene el id_medicamento como FK). También le metemos restricciones básicas como NOT NULL en los campos que sí o sí deben llenarse, y UNIQUE en cosas como el código INVIMA o el usuario.

### ¿Qué tan grande es?

Es chiquita, nada del otro mundo. Estamos hablando de un inventario de farmacia normal:

| Tabla | Tamaño estimado |
|---|---|
| ROLES | 3-5 registros, prácticamente fijo |
| USUARIOS | 10-50 |
| CATEGORIAS | 10-30 |
| MEDICAMENTOS | 200-1000 |
| UBICACIONES | 50-200 |
| LOTES | Crece con el tiempo, cada compra mete un lote nuevo |
| LOG_MOVIMIENTOS | La que más crece, cada entrada/salida/ajuste queda registrado ahí |

En espacio, estamos hablando de unos pocos MB al principio, tal vez unos GB con el tiempo. No es nada que necesite particionar la base ni pensar en algo distribuido, con un servidor normal alcanza de sobra.

<a id="figura-1"></a>
<p align="center">
<details>
  <summary><b>💻 Ver Código Fuente del Diagrama (Mermaid)</b></summary>
  <br>

```mermaid
erDiagram
    ROLES ||--o{ USUARIOS : "asigna a"
    CATEGORIAS ||--o{ MEDICAMENTOS : "clasifica a"
    MEDICAMENTOS ||--o{ LOTES : "posee"
    UBICACIONES ||--o{ LOTES : "almacena en"
    USUARIOS ||--o{ LOG_MOVIMIENTOS : "ejecuta"
    LOTES ||--o{ LOG_MOVIMIENTOS : "registra cambios en"

    ROLES {
        int id_rol PK
        string nombre_rol
        string descripcion
    }

    USUARIOS {
        int id_usuario PK
        string nombre_completo
        string email
        string password_hash
        int id_rol FK
        string estado
        timestamp fecha_creacion
    }

    CATEGORIAS {
        int id_categoria PK
        string nombre_categoria
        string descripcion
    }

    MEDICAMENTOS {
        int id_medicamento PK
        string codigo_invima
        string nombre_comercial
        string principio_activo
        string concentracion
        string forma_farmaceutica
        int id_categoria FK
        int stock_minimo
        int stock_total
        string estado
    }

    UBICACIONES {
        int id_ubicacion PK
        string estante
        string nivel
        string descripcion
    }

    LOTES {
        int id_lote PK
        string numero_lote
        int id_medicamento FK
        int cantidad_actual
        date fecha_vencimiento
        int id_ubicacion FK
        string estado_lote
        timestamp fecha_ingreso
    }

    LOG_MOVIMIENTOS {
        int id_log PK
        int id_usuario FK
        int id_lote FK
        string tipo_movimiento
        int cantidad_afectada
        string detalle_cambio
        timestamp fecha_hora
    }
```

</details>
</p>

---

# Reporte de Tablas Existentes en la Base de Datos
## Proyecto CareStock - Sprint 5
### Documentación HU.32

---

## 1. Introducción

El presente reporte documenta las tablas que actualmente se encuentran creadas en la base de datos de **CareStock**, alojada en **NeonDB (PostgreSQL)** y gestionada desde la consola de Neon. Esta documentación corresponde a la historia de usuario **HU.32** y tiene como objetivo servir como referencia oficial para el equipo de desarrollo durante la fase de implementación del Sprint 5.

Es importante destacar que, aunque el esquema ya cuenta con **8 tablas creadas**, únicamente las tablas **`medicamentos`** y **`categorias`** tienen datos cargados en este momento. Las demás tablas están creadas estructuralmente, pero permanecen vacías a la espera de la implementación funcional correspondiente.

---

## 2. Información General del Entorno

| Atributo | Valor |
|----------|-------|
| **Motor de Base de Datos** | PostgreSQL (NeonDB) |
| **Proyecto en Neon** | `neondb` |
| **Rama (Branch)** | `production` |
| **Esquema** | `public` |
| **Total de tablas creadas** | 8 |
| **Tablas con datos** | 2 (`categorias`, `medicamentos`) |
| **Tablas sin datos** | 6 (`lotes`, `log_movimientos`, `roles`, `ubicaciones`, `usuarios`, entre otras pendientes) |

---

## 3. Listado de Tablas Existentes

A continuación se describen las tablas que actualmente existen en la base de datos, ordenadas alfabéticamente como aparecen en la consola de Neon.

---

### 3.1. Tabla `categorias`

**Descripción:** Almacena las categorías terapéuticas o grupos a los que pertenecen los medicamentos del catálogo (ej. Analgésicos, Antibióticos, Cardiovascular, etc.).

**Estado:** Creada y con datos cargados

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id_categoria` | integer | Identificador único de la categoría (PK) |
| `nombre_categoria` | varchar | Nombre de la categoría terapéutica |
| `descripcion` | varchar(255) | Descripción opcional de la categoría |
| `medicamentos` | referencia | Relación con la tabla `medicamentos` |

**Registros actuales:** 12 categorías cargadas:

| ID | Nombre de la categoría |
|----|------------------------|
| 1 | ANALGESICOS |
| 2 | ANTIBIOTICOS |
| 3 | CARDIOVASCULAR |
| 4 | GASTROENTEROLOGIA |
| 5 | ANTIHISTAMINICOS |
| 6 | ENDOCRINOLOGIA |
| 7 | RESPIRATORIO |
| 15 | NEUROLOGIA |
| 16 | PSIQUIATRIA |
| 17 | DERMATOLOGIA |
| 18 | OFTALMOLOGIA |
| 19 | REUMATOLOGIA |

---

### 3.2. Tabla `medicamentos`

**Descripción:** Almacena el catálogo de medicamentos disponibles en el sistema, incluyendo información comercial, principio activo, concentración y registro sanitario INVIMA.

**Estado:** Creada y con datos cargados

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id_medicamento` | integer | Identificador único del medicamento (PK) |
| `codigo_invima` | varchar | Código de registro sanitario INVIMA |
| `nombre_comercial` | varchar | Nombre comercial del medicamento |
| `principio_activo` | varchar | Principio activo del medicamento |
| `concentracion` | varchar | Concentración del medicamento |

**Registros actuales:** Más de 50 medicamentos cargados. Algunos ejemplos:

| ID | Código INVIMA | Nombre comercial | Principio activo | Concentración |
|----|---------------|------------------|------------------|---------------|
| 1 | INVIMA-2024M-001 | Acetaminofén 500mg | Paracetamol | 500 mg |
| 2 | INVIMA-2024M-002 | Amoxicilina 500mg | Amoxicilina | 500 mg |
| 3 | INVIMA-2024M-003 | Losartán 50mg | Losartán | 50 mg |
| 8 | INVIMA-2024N-004 | Engystol 75mg | Engystol | 75 mg |
| 23 | INVIMA-2024M-014 | Omeprazol 20mg | Omeprazol | 20 mg |
| 24 | INVIMA-2024M-015 | Loratadina 10mg | Loratadina | 10 mg |
| 25 | INVIMA-2024M-016 | Metformina 850mg | Metformina | 850 mg |
| 26 | INVIMA-2024M-017 | Salbutamol Inhalador | Salbutamol | 100 mcg |
| 27 | INVIMA-2024M-018 | Amlodipino 5mg | Amlodipino | 5 mg |
| 28 | INVIMA-2024M-019 | Atorvastatina 20mg | Atorvastatina | 20 mg |
| 29 | INVIMA-2024M-020 | Hidrochlorotiazide 25mg | Hidroclorotiazida | 25 mg |
| 30 | INVIMA-2024M-021 | Carvedilol 6.25mg | Carvedilol | 6.25 mg |
| 31 | INVIMA-2024M-022 | Rosuvastatina 10mg | Rosuvastatina | 10 mg |
| 32 | INVIMA-2024M-023 | Valsartán 160mg | Valsartán | 160 mg |
| 33 | INVIMA-2024M-024 | Naproxeno 500mg | Naproxeno | 500 mg |
| 34 | INVIMA-2024M-025 | Tramadol 50mg | Tramadol | 50 mg |
| 35 | INVIMA-2024M-026 | Diclofenaco 50mg | Diclofenaco Sódico | 50 mg |

---

### 3.3. Tabla `lotes`

**Descripción:** Almacena los lotes de cada medicamento, incluyendo cantidad, número de lote, fecha de vencimiento y ubicación física.

**Estado:** Creada, sin datos cargados

**Campos estimados:**
- `id_lote` (PK)
- `id_medicamento` (FK)
- `numero_lote`
- `cantidad`
- `fecha_vencimiento`
- `id_ubicacion` (FK)

---

### 3.4. Tabla `log_movimientos`

**Descripción:** Registra el historial de movimientos de inventario (entradas y salidas) para auditoría y trazabilidad de lotes.

**Estado:** Creada, sin datos cargados

**Campos estimados:**
- `id_movimiento` (PK)
- `id_lote` (FK)
- `tipo_movimiento` (entrada/salida)
- `cantidad`
- `fecha_movimiento`
- `id_usuario` (FK)

---

### 3.5. Tabla `roles`

**Descripción:** Define los roles del sistema (Jefe de Farmacia, Auxiliar, Administrador) y sus permisos asociados.

**Estado:** Creada, sin datos cargados

**Campos estimados:**
- `id_rol` (PK)
- `nombre_rol`
- `descripcion`

---

### 3.6. Tabla `ubicaciones`

**Descripción:** Almacena las ubicaciones físicas dentro de la farmacia (estantes, neveras, gavetas) donde se almacenan los medicamentos.

**Estado:** Creada, sin datos cargados

**Campos estimados:**
- `id_ubicacion` (PK)
- `nombre_ubicacion`
- `descripcion`

---

### 3.7. Tabla `usuarios`

**Descripción:** Almacena los usuarios del sistema con sus credenciales y roles asociados.

**Estado:** Creada, sin datos cargados

**Campos estimados:**
- `id_usuario` (PK)
- `nombre`
- `correo`
- `contraseña`
- `id_rol` (FK)

---

## 4. Resumen de Tablas

| # | Tabla | Estado | Tiene datos |
|---|-------|--------|-------------|
| 1 | `categorias` | Creada | Sí (12 registros) |
| 2 | `medicamentos` | Creada | Sí (50+ registros) |
| 3 | `lotes` | Creada | No |
| 4 | `log_movimientos` | Creada | No |
| 5 | `roles` | Creada | No |
| 6 | `ubicaciones` | Creada | No |
| 7 | `usuarios` | Creada | No |

> **Nota:** En la consola de Neon se visualizan 8 tablas en total; la octava corresponde a una tabla pendiente de documentar según el modelo relacional aprobado en el Sprint 4.

---

## 5. Observaciones

- El esquema de la base de datos se encuentra **completo estructuralmente**.
- Las tablas **`medicamentos`** y **`categorias`** son las únicas con datos cargados hasta el momento, ya que conforman la base del catálogo del sistema.
- Las tablas restantes (`lotes`, `log_movimientos`, `roles`, `ubicaciones`, `usuarios`) serán pobladas durante la fase de desarrollo funcional en los próximos sprints.
- La base de datos está alojada en **NeonDB** (PostgreSQL) y gestionada a través de la consola de Neon, en la rama `production`.

---

## 6. Referencias

- **HU.32** - Documentación del reporte de tablas existentes en la Wiki.
- **Sprint 5** - Inicio de la fase de desarrollo e implementación.
- **NeonDB Console** - Entorno de producción de la base de datos CareStock.

---

**Fin del reporte.**