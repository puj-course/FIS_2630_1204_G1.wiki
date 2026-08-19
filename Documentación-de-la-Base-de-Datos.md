# 📶Modelo entidad-relación
Este módulo describe la estructura relacional del sistema de inventario y trazabilidad de medicamentos, diseñado para gestionar el catálogo, los lotes físicos, su ubicación y la auditoría de movimientos.

| Entidad | Descripción |
| :--- | :--- |
| **ROLES** | Define los niveles de acceso y permisos dentro del sistema para cada usuario. |
| **USUARIOS** | Almacena las credenciales, estado y datos del personal que opera el sistema. |
| **CATEGORIAS** | Clasificación temática o terapéutica de los productos farmacéuticos. |
| **MEDICAMENTOS** | Ficha técnica principal con datos normativos (INVIMA) y umbrales de stock. |
| **UBICACIONES** | Coordenadas físicas (estante/nivel) donde se almacena la mercancía. |
| **LOTES** | Existencias reales de un producto, controlando vencimiento y cantidad disponible. |
| **LOG_MOVIMIENTOS** | Registro de auditoría que trazabiliza cada entrada, salida o ajuste. |

<p align="center">
  <img width="1123" height="529" alt="Diagrama de Entidad Relación de la Base de Datos" src="https://github.com/user-attachments/assets/8948e8da-31bb-488a-a9be-c5cd6c9e20dd" />
  <br>
  <sub><b>Figura 1.</b> Modelo Entidad-Relación (DER) del sistema de inventario y trazabilidad.</sub>
</p>

<p align="center">
  <img width="1367" height="833" alt="Esquema de Base de Datos y Diccionario de Datos" src="https://github.com/user-attachments/assets/64c9f426-ecc2-4d77-97a2-81f64641b4d0" />
  <br>
  <sub><b>Figura 1.</b> Modelo Entidad-Relación (DER) del sistema de inventario y trazabilidad.</sub>
</p>