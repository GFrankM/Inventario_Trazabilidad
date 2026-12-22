# Sistema de Control de Inventario y Trazabilidad (Microsoft Access)

Base de datos relacional en Microsoft Access para controlar el stock de productos por lote, registrar entradas y salidas, y rastrear el recorrido de cada lote desde el proveedor hasta su destino.

![Menú principal](imagenes/menu_principal.png)

## Problema

En un almacén es común no saber con certeza:

- Cuánto stock queda de cada producto y de cada lote.
- Qué productos están por debajo del stock mínimo y hay que reponer.
- Qué lotes están por vencer o ya vencieron.
- De qué proveedor llegó un lote y a dónde salió (trazabilidad).

## Solución

Un sistema en Access con tablas relacionadas, consultas que calculan el stock, un formulario para registrar movimientos, dos informes de alerta y un menú de navegación.

## Modelo de datos

![Relaciones](imagenes/relaciones.png)

| Tabla | Descripción |
|---|---|
| **Productos** | Catálogo con categoría, unidad de medida y stock mínimo. |
| **Proveedores** | Datos de cada proveedor. |
| **Lotes** | Cada ingreso de mercadería: producto, proveedor, fechas de ingreso y vencimiento, y cantidad inicial. |
| **Movimientos** | Entradas y salidas de cada lote, con fecha, cantidad y destino. |

Relaciones uno a muchos con integridad referencial: Productos → Lotes, Proveedores → Lotes y Lotes → Movimientos.

## Funcionalidades

**Consultas**

- `qry_StockPorLote`: stock actual de cada lote (cantidad inicial + entradas − salidas).
- `qry_BajoMinimo`: productos cuyo stock total está por debajo del mínimo.
- `qry_PorVencer`: lotes con stock que vencen en los próximos 30 días o ya vencieron.
- `qry_Trazabilidad`: historial completo de un lote (proveedor, fecha de ingreso y cada movimiento con su destino). Pide el número de lote al ejecutarse.

![Trazabilidad del lote 1](imagenes/trazabilidad_lote1.png)

**Formulario**

- `frm_RegistrarMovimiento`: registro de entradas y salidas con lista desplegable de lotes (muestra producto y stock), tipo de movimiento restringido a Entrada o Salida y fecha automática. Está en modo de solo entrada de datos para proteger los registros existentes.

**Informes**

- `rpt_ProductosBajoMinimo`: productos que hay que reponer.
- `rpt_LotesPorVencer`: lotes por vencer o vencidos (los días negativos indican producto vencido en almacén).

![Informe de productos bajo el mínimo](imagenes/informe_bajo_minimo.png)
![Informe de lotes por vencer](imagenes/informe_por_vencer.png)

**Menú principal**

- `frm_Menu`: panel con botones para abrir el formulario, las consultas y los informes. Se abre automáticamente al iniciar la base de datos.

## Datos de prueba

Los datos son ficticios y se cargaron desde `Datos_Inventario.xlsx`:

- 12 productos (abarrotes, lácteos, enlatados, bebidas y limpieza).
- 4 proveedores.
- 16 lotes.
- 43 movimientos de entrada y salida.

Casos incluidos a propósito para probar las alertas:

- 4 productos por debajo del stock mínimo: Avena en hojuelas, Harina de trigo, Fideos spaghetti y Atún en conserva.
- Un lote ya vencido y otros dos próximos a vencer (resultado calculado con la fecha del 19/12/2026).

## Aprendizajes

- Diseño de bases de datos relacionales y uso de claves e integridad referencial.
- SQL en Access: uniones, agrupaciones, `LEFT JOIN`, `HAVING` y parámetros.
- Control de calidad de datos: validación de campos, listas restringidas y protección de registros.
- Importación de datos desde Excel y resolución de errores de importación.

## Posibles mejoras

- Validar que una salida no supere el stock disponible.
- Agregar usuarios y roles.
- Conectar la base con Power BI para un dashboard de inventario.

## Herramientas

Microsoft Access · SQL · Excel

## Archivos

- `Inventario_Trazabilidad.accdb`: base de datos.
- `Datos_Inventario.xlsx`: datos de prueba.
- `imagenes/`: capturas de pantalla.

## Autor

**Frank Augusto Giraldo Márquez**
Chimbote, Áncash, Perú
frank.giraldo1098@gmail.com
