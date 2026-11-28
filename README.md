# 📊 Diagnóstico Financiero B2B (PYME / Fintech) — SQL & Python

Análisis integral de facturación neta, recaudación efectiva, rentabilidad por segmento/producto, crecimiento mensual (**MoM**) y antigüedad de cartera (**Aging / Morosidad**) sobre una base de datos relacional modelada en **DuckDB** e integrada con **Python 3.13**.

---

## 🎯 Objetivo del Proyecto

Simular y auditar la salud financiera y el flujo de caja de una empresa B2B chilena entre enero y noviembre de 2026 (400 facturas emitidas a 25 clientes de distintos segmentos y rubros), respondiendo a preguntas críticas de negocio:

1. **Presión sobre el flujo de caja:** ¿Cuánto del monto facturado está efectivamente cobrado frente a lo pendiente o vencido?
2. **Rentabilidad real:** ¿Qué líneas de servicio aportan mayor margen bruto en pesos vs. mayor margen porcentual?
3. **Dinámica de crecimiento:** ¿Cómo varía la facturación mes a mes (*Month-over-Month*)?
4. **Riesgo de incobrabilidad:** ¿Qué tramos de atraso y qué clientes concentran la mayor deuda vencida?

---

## 🗄️ Arquitectura de Datos (Modelo Relacional)

La base de datos (`pyme_finanzas.duckdb`) está estructurada en tres tablas relacionales pobladas mediante datos sintéticos reproducibles (`NumPy` / `Pandas`):

* **`clientes` (25 registros):** `cliente_id`, `razon_social`, `rubro` (*Retail, Logística, Salud, Construcción, Servicios TI*), `segmento` (*Pyme, Mediana, Corporativo*) y `dias_credito` (15, 30, 45 o 60 días).
* **`productos` (6 registros):** `producto_id`, `nombre`, `categoria` (*Suscripción, Soporte, Implementación, Consultoría*), `precio_neto` y `costo_neto` en CLP.
* **`facturas` (400 registros):** `factura_id`, llaves foráneas (`cliente_id`, `producto_id`), fechas de emisión/vencimiento/pago, `cantidad`, `descuento_pct`, `monto_neto`, `costo_total`, `monto_pagado` y `estado` (*Pagada, Pendiente, Vencida*).

---

## 🛠️ Stack Tecnológico y Habilidades Aplicadas

* **Motor SQL:** DuckDB (`duckdb` en Python).
* **Consultas SQL Avanzadas:**
  * Cruces relacionales múltiples (`JOIN`) entre hechos y dimensiones.
  * Expresiones de Tabla Común (**CTEs**) y **Funciones de Ventana** (`LAG()`, `SUM() OVER()`) para cálculos de variación MoM y participación acumulada (Pareto de deuda).
  * Clasificación condicional (`CASE WHEN`) para tramos de morosidad y manejo de fechas (`strftime`, aritmética de fechas).
* **Python & Visualización:** `Pandas`, `NumPy` y `Matplotlib` (gráficos comparativos y corrección de ordenamiento lógico mediante columnas auxiliares).

---

## 📈 Principales Hallazgos y Conclusiones Ejecutivas

* **Estado de Cartera:** De un total de **400 facturas** ($642,17 MM CLP netos), **276 están pagadas** ($433,72 MM), **15 pendientes** ($30,75 MM) y **109 vencidas** ($177,70 MM CLP).
* **Brecha Facturación vs. Recaudo:** Existen meses con fuertes picos de emisión (como febrero con $77,97 MM y noviembre con $80,67 MM CLP), donde la recaudación del mismo período queda rezagada por los plazos de crédito otorgados, exigiendo control activo de capital de trabajo.
* **Mix de Rentabilidad:** La categoría **Suscripción** lidera en eficiencia con márgenes brutos porcentuales cercanos al **70,5% – 71,1%**, mientras que **Consultoría** aporta el mayor volumen bruto total en pesos ($102,90 MM en el segmento Pyme), aunque con mayor exposición a descuentos.
* **Concentración de Mora (+60 días):** El **83,8% del monto vencido** ($148,85 MM CLP distribuidos en 91 facturas) supera los 60 días de atraso (promedio de 185,1 días). Además, los **10 principales clientes deudores concentran el 64,0%** de toda la cartera vencida.

### 💡 Recomendaciones de Negocio
1. **Priorizar cobranza focalizada** sobre el Top 10 de clientes morosos (liderados por *Empresa Chile 04 SpA*, *12 SpA* y *10 SpA*).
2. **Implementar alertas preventivas** antes de los 30 días de vencimiento para frenar el paso de facturas hacia el tramo crítico de +60 días.
3. **Auditar la política de descuentos** en Implementación y Consultoría Corporativa para proteger el margen neto.

---

## 🚀 Cómo ejecutar este proyecto

1. Clona este repositorio:
   ```bash
   git clone https://github.com/A-F-ops/Analisis-pyme-finanzas-duckdb
   ```
2. Instala las dependencias necesarias:
   ```bash
   pip install duckdb pandas numpy matplotlib jupyter
   ```
3. Abre el cuaderno en Jupyter Notebook o JupyterLab y ejecuta las celdas en orden secuencial.
