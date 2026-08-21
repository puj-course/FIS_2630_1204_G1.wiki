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

