## 🎨 Paleta Oficial: "Pastel Farmacéutico" 

Se implementó la **regla del 60-30-10** orientada a entornos hospitalarios/farmacéuticos para reducir el fatiga visual durante jornadas laborales extensas:

| Rol | Color / Hex | Aplicación en la Interfaz |
| :--- | :--- | :--- |
| **Dominante (60%)** | `#FDFBF7` | Fondo general de la aplicación y contenedores de tarjetas. |
| **Secundario (30%)** | `#A7D8D8` (Menta Pastel) | Barra de navegación lateral fija y encabezados principales. |
| **Acento (10%)** | `#B7A6E0` (Lavanda Pastel) | Botones primarios, acciones principales y resaltados. |
| **Alerta — Stock Bajo** | `#F6CE8E` (Durazno Pastel) | Indicadores semafóricos de reabastecimiento próximo. |
| **Alerta — Crítico** | `#F0A8A8` (Coral Pastel) | Indicadores semafóricos de producto agotado o vencido. |

---
<p align="center">
  <img width="1400" height="730" alt="Estructura e Interfaz del Sistema CareStock" src="https://github.com/user-attachments/assets/d3fc23ca-10fe-4d79-b06b-24ed56ec4e74" />
  <br>
  <sub><b>Figura 1:</b> Vista general de la interfaz y módulos principales del sistema.</sub>
</p>

## 🖥️ Estructura y Módulos de la Interfaz

1. **Dashboard General:** Indicadores clave (KPIs) con total de existencias, productos próximos a vencer y accesos directos.
2. **Módulo de Inventario:** Listado detallado filtrable por lote, fecha de vencimiento, categoría y proveedor.
3. **Módulo de Alertas:** Vista consolidada del inventario crítico (semaforización).
4. **Módulo de Movimientos:** Historial y registro de entradas y salidas de stock.
5. **Módulo de Reportes:** Generación de reportes descargables para auditorías e inventario.