# Manual de Usuario - Agregar un Ítem de Inventario (Add Stock Item)

## Objetivo

La funcionalidad **Add Stock Item** permite registrar existencias físicas de un producto dentro del inventario de InvenTree.

Un **Stock Item** representa una cantidad específica de un producto almacenada en una ubicación determinada.

Esta funcionalidad permite:

- Registrar nuevo inventario.
- Asignar productos a ubicaciones físicas.
- Gestionar números de serie.
- Registrar lotes de fabricación.
- Controlar fechas de vencimiento.
- Registrar costos de compra.
- Asociar proveedores.
- Mantener trazabilidad completa del inventario.

---

# Acceso a la Funcionalidad

Desde el menú principal:

```text
Stock
 └── Stock Items
      └── Botón "+"
```

Al seleccionar el botón **+**, el sistema muestra el formulario **Add Stock Item**.

---

# Campos del Formulario

## Part

**Obligatorio:** Sí

### Descripción

Permite seleccionar el producto que se desea registrar en el inventario.

### Función

Define qué artículo físico será almacenado.

### Ejemplos

```text
Resistor 10KΩ
Arduino Uno
Motor DC 12V
Cable USB
```

### Consideraciones

- Solo se pueden seleccionar productos existentes en el sistema.
- Es el campo principal del registro.
- Sin un producto seleccionado no es posible crear el stock.

---

## Supplier Part

**Obligatorio:** No

### Descripción

Permite asociar el inventario a una referencia específica del proveedor.

### Función

Mantener trazabilidad respecto al proveedor que suministró el producto.

### Ejemplo

```text
Proveedor: DigiKey
Código: 296-12345-ND
```

### Beneficios

- Facilita futuras compras.
- Permite identificar el origen del inventario.
- Mejora la trazabilidad de adquisiciones.

---

## Use Pack Size

**Obligatorio:** No

### Descripción

Indica que la cantidad ingresada será interpretada como paquetes completos y no como unidades individuales.

### Activado

```text
Use Pack Size = ON
```

### Ejemplo

Si el proveedor vende:

```text
1 paquete = 100 resistencias
```

y se registra:

```text
Cantidad = 5
```

el sistema interpretará:

```text
5 paquetes = 500 resistencias
```

según la configuración del producto.

### Desactivado

```text
Use Pack Size = OFF
```

La cantidad se registra como unidades individuales.

---

## Stock Location

**Obligatorio:** Sí

### Descripción

Ubicación donde se almacenará físicamente el inventario.

### Función

Permite saber dónde se encuentra cada artículo.

### Ejemplos

```text
Warehouse
Shelf A
Electronics Lab
Storage Room B
```

### Importancia

Toda existencia debe estar asociada a una ubicación válida.

---

## Stock Quantity

**Obligatorio:** Sí

### Descripción

Cantidad inicial de unidades que ingresarán al inventario.

### Función

Define el stock disponible al momento del registro.

### Ejemplos

```text
1
10
50
250
1000
```

### Restricciones

- Debe ser un número válido.
- No puede ser negativo.
- Generalmente debe ser mayor que cero.

---

## Serial Numbers

**Obligatorio:** No

### Descripción

Permite registrar números de serie individuales.

### Función

Identificar unidades únicas dentro del inventario.

### Cuándo utilizarlo

Cuando cada producto posee un identificador único.

### Ejemplos

```text
SN001
SN002
SN003
```

o

```text
ABC123456
ABC123457
ABC123458
```

### Beneficios

- Mayor trazabilidad.
- Seguimiento individual.
- Control de garantía.
- Gestión de equipos únicos.

### Nota

La cantidad de números de serie debe coincidir con la cantidad registrada cuando el producto requiera serialización.

---

## Batch Code

**Obligatorio:** No

### Descripción

Código de lote asociado al inventario.

### Función

Permite agrupar artículos producidos o adquiridos en la misma partida.

### Ejemplos

```text
LOT-2026-001
BATCH-15A
FAB20260622
```

### Beneficios

- Facilita retiros de productos.
- Mejora la trazabilidad.
- Permite identificar lotes defectuosos.

---

## Stock Status

**Obligatorio:** No

### Descripción

Estado actual del inventario.

### Función

Indica la condición operativa del artículo almacenado.

### Valores comunes

```text
OK
```

Inventario disponible para uso normal.

```text
Damaged
```

Producto dañado.

```text
Lost
```

Producto extraviado.

```text
Quarantined
```

Producto retenido para revisión.

### Recomendación

Para inventario nuevo normalmente se utiliza:

```text
OK
```

---

## Expiry Date

**Obligatorio:** No

### Descripción

Fecha de vencimiento del producto.

### Función

Permite controlar productos con vida útil limitada.

### Casos típicos

- Medicamentos.
- Reactivos químicos.
- Alimentos.
- Adhesivos industriales.
- Baterías.

### Beneficio

Facilita el control de productos próximos a vencer.

---

## Purchase Price

**Obligatorio:** No

### Descripción

Costo de compra del inventario registrado.

### Función

Permite conocer el valor económico del stock.

### Ejemplos

```text
5.50
125.00
2500.75
```

### Beneficios

- Valoración del inventario.
- Reportes financieros.
- Análisis de costos.

---

## Currency

**Obligatorio:** No

### Descripción

Moneda asociada al precio de compra.

### Función

Indica la unidad monetaria utilizada para el costo registrado.

### Ejemplos

```text
USD - US Dollar
EUR - Euro
PEN - Sol Peruano
```

### Recomendación

Debe coincidir con la moneda utilizada durante la compra.

---

## Packaging

**Obligatorio:** No

### Descripción

Describe el tipo de empaque en el que se almacena el inventario.

### Función

Brindar información logística adicional.

### Ejemplos

```text
Caja
Bolsa
Bobina
Bandeja
Paquete
```

### Beneficios

- Facilita almacenamiento.
- Mejora la organización física.
- Ayuda en procesos logísticos.

---

## External Link

**Obligatorio:** No

### Descripción

Permite asociar un enlace externo relacionado con el inventario.

### Función

Almacenar referencias adicionales.

### Ejemplos

```text
https://proveedor.com/producto
```

```text
https://fabricante.com/documentacion
```

### Usos comunes

- Ficha técnica.
- Manual del fabricante.
- Página del proveedor.

---

## Owner

**Obligatorio:** No

### Descripción

Permite asignar un propietario al inventario.

### Función

Identificar quién es responsable o propietario de los artículos.

### Ejemplos

```text
Departamento de Electrónica
Laboratorio
Producción
Cliente
```

### Beneficios

- Mejor control administrativo.
- Mayor trazabilidad interna.
- Gestión de activos compartidos.

---

# Opciones Tipo Switch

## Delete on Deplete

### Descripción

Determina qué ocurrirá cuando la cantidad disponible llegue a cero.

### Activado

```text
Delete on Deplete = ON
```

### Comportamiento

Cuando el stock se consuma completamente:

```text
Cantidad = 0
```

el registro será eliminado automáticamente.

### Cuándo utilizarlo

Para consumibles de bajo valor donde no se necesita conservar historial del ítem vacío.

### Ejemplos

```text
Tornillos
Etiquetas
Material descartable
```

---

### Desactivado

```text
Delete on Deplete = OFF
```

El registro permanecerá en el sistema aunque la cantidad llegue a cero.

### Beneficio

Permite conservar historial y trazabilidad del inventario.

---

## Keep Form Open

### Descripción

Mantiene abierto el formulario después de guardar.

### Activado

```text
Keep Form Open = ON
```

Permite registrar múltiples entradas consecutivas.

### Desactivado

```text
Keep Form Open = OFF
```

El formulario se cierra automáticamente después del registro exitoso.

---

# Botones

## Submit

Guarda el nuevo ítem de inventario.

### Resultado

El inventario queda disponible para:

- Movimientos de stock.
- Consumo.
- Transferencias.
- Conteos físicos.
- Reportes.

---

## Cancel

Cancela la operación.

### Resultado

No se guarda ninguna información.

---

# Ejemplo Completo de Registro

```text
Part: Arduino Uno

Supplier Part: Arduino UNO Rev3

Stock Location: Electronics Shelf

Stock Quantity: 25

Batch Code: LOT-2026-001

Stock Status: OK

Purchase Price: 18.50

Currency: USD - US Dollar

Packaging: Caja

Delete on Deplete: OFF
```

### Resultado

```text
25 unidades de Arduino Uno quedan registradas
en la ubicación Electronics Shelf y estarán
disponibles para producción, pruebas o venta.
```

---

# Recomendaciones

- Verificar siempre que el producto seleccionado sea el correcto.
- Registrar números de serie cuando el producto los posea.
- Utilizar códigos de lote para mejorar la trazabilidad.
- Registrar fechas de vencimiento en productos perecederos.
- Registrar el precio de compra cuando se requieran reportes financieros.
- Utilizar ubicaciones de inventario correctamente definidas.
- Mantener la opción Delete on Deplete desactivada cuando se necesite conservar historial.

---

# Resumen

| Campo | Obligatorio | Descripción |
|---------|---------|---------|
| Part | Sí | Producto a registrar |
| Supplier Part | No | Referencia del proveedor |
| Use Pack Size | No | Utilizar tamaño de paquete |
| Stock Location | Sí | Ubicación física |
| Stock Quantity | Sí | Cantidad inicial |
| Serial Numbers | No | Números de serie |
| Batch Code | No | Código de lote |
| Stock Status | No | Estado del inventario |
| Expiry Date | No | Fecha de vencimiento |
| Purchase Price | No | Precio de compra |
| Currency | No | Moneda |
| Packaging | No | Tipo de empaque |
| External Link | No | Enlace externo |
| Owner | No | Propietario |
| Delete on Deplete | No | Eliminar al agotarse |
| Keep Form Open | No | Mantener formulario abierto |

---

# Conclusión

La funcionalidad **Add Stock Item** es el mecanismo principal para ingresar existencias al inventario de InvenTree. Su uso adecuado permite mantener un control preciso de cantidades, ubicaciones, lotes, costos, números de serie y estados de los productos, garantizando una gestión eficiente y una trazabilidad completa del inventario.