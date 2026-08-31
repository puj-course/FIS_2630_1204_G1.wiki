Puedes arreglar este codigo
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

<a id="figura-1"></a>
```mermaid
erDiagram
    ROLES ||--o{ USUARIOS : "asigna a"
    CATEGORIAS ||--o{ MEDICAMENTOS : "clasifica a"
    MEDICAMENTOS ||--o{ LOTES : "posee"
    UBICACIONES ||--o{ LOTES : "almacena en"
    USUARIOS ||--o{ LOG_MOVIMIENTOS : "ejecuta"
    LOTES ||--o{ LOG_MOVIMIENTOS : "registra cambios en"

    ROLES {
        NUMBER id_rol PK
        VARCHAR2 nombre_rol
        VARCHAR2 descripcion
    }

    USUARIOS {
        NUMBER id_usuario PK
        VARCHAR2 nombre_completo
        VARCHAR2 email
        VARCHAR2 password_hash
        NUMBER id_rol FK
        VARCHAR2 estado
        TIMESTAMP fecha_creacion
    }

    CATEGORIAS {
        NUMBER id_categoria PK
        VARCHAR2 nombre_categoria
        VARCHAR2 descripcion
    }

    MEDICAMENTOS {
        NUMBER id_medicamento PK
        VARCHAR2 codigo_invima
        VARCHAR2 nombre_comercial
        VARCHAR2 principio_activo
        VARCHAR2 concentracion
        VARCHAR2 forma_farmaceutica
        NUMBER id_categoria FK
        NUMBER stock_minimo
        NUMBER stock_total
        VARCHAR2 estado
    }

    UBICACIONES {
        NUMBER id_ubicacion PK
        VARCHAR2 estante
        VARCHAR2 nivel
        VARCHAR2 descripcion
    }

    LOTES {
        NUMBER id_lote PK
        VARCHAR2 numero_lote
        NUMBER id_medicamento FK
        NUMBER cantidad_actual
        DATE fecha_vencimiento
        NUMBER id_ubicacion FK
        VARCHAR2 estado_lote
        TIMESTAMP fecha_ingreso
    }

    LOG_MOVIMIENTOS {
        NUMBER id_log PK
        NUMBER id_usuario FK
        NUMBER id_lote FK
        VARCHAR2 tipo_movimiento
        NUMBER cantidad_afectada
        VARCHAR2 detalle_cambio
        TIMESTAMP fecha_hora
    }
```
<p align="center">
  <sub><b>Figura 1.</b> Modelo Entidad-Relación del sistema de inventario y trazabilidad.</sub>
</p>

###  Implementacion y relaciones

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