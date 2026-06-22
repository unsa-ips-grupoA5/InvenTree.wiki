# Manual de Usuario - Crear una Parte (Part)

## Objetivo

La funcionalidad **Add Part** permite registrar un nuevo producto, componente, materia prima, ensamblaje o artículo comercial dentro del sistema InvenTree.

Una parte creada podrá posteriormente:

- Ser almacenada en inventario.
- Ser comprada a proveedores.
- Ser utilizada en procesos de manufactura.
- Ser vendida a clientes.
- Formar parte de una lista de materiales (BOM).

---

# Acceso a la Funcionalidad

Desde el menú principal:

```
Parts
└── Parts
    └── Botón "+"
```

Al seleccionar el botón **+**, el sistema muestra el formulario **Add Part**.

---

# Campos del Formulario

## Category

**Obligatorio:** Sí

### Descripción

Permite seleccionar la categoría a la cual pertenecerá la parte.

### Función

Las categorías permiten organizar las partes y facilitan búsquedas, filtros y reportes.

### Ejemplos

- Electronics
- Furniture
- Paint
- Connectors

### Consideraciones

- Debe seleccionarse una categoría válida.
- No puede dejarse vacío.

---

## Name

**Obligatorio:** Sí

### Descripción

Nombre principal de la parte.

### Función

Es el identificador visual utilizado por los usuarios dentro del sistema.

### Ejemplos

- Blue Chair
- Sensor LM35
- Motor DC

---

## IPN (Internal Part Number)

**Obligatorio:** No

### Descripción

Número interno utilizado para identificar la parte.

### Función

Facilita la identificación y trazabilidad interna.

### Ejemplos

- P-001
- MAT-100
- ELEC-250

---

## Description

**Obligatorio:** No

### Descripción

Descripción detallada de la parte.

### Ejemplo

```
Chair with blue paint finish
```

### Función

Permite registrar características adicionales del producto.

---

## Revision

**Obligatorio:** No

### Descripción

Versión o revisión del producto.

### Ejemplos

- A
- B
- V1
- V2

### Función

Permite controlar cambios de diseño.

---

## Revision Of

**Obligatorio:** No

### Descripción

Indica que la parte actual es una revisión de otra parte.

### Ejemplo

```
Motor V2
Revision Of: Motor V1
```

### Función

Mantener historial de versiones.

---

## Variant Of

**Obligatorio:** No

### Descripción

Permite indicar que la parte es una variante de otra.

### Ejemplo

```
Blue Chair
Variant Of: Chair
```

### Función

Gestionar familias de productos similares.

---

## Keywords

**Obligatorio:** No

### Descripción

Palabras clave para búsqueda.

### Ejemplo

```
chair,furniture,blue
```

### Función

Mejorar la localización de productos dentro del sistema.

---

## Units

**Obligatorio:** No

### Descripción

Unidad de medida utilizada para la parte.

### Ejemplos

- pcs
- kg
- litres
- m

### Función

Controlar cantidades de inventario.

---

## Link

**Obligatorio:** No

### Descripción

Enlace externo relacionado con la parte.

### Ejemplo

```
https://fabricante.com/producto
```

### Función

Acceso rápido a documentación o catálogos.

---

## Default Location

**Obligatorio:** No

### Descripción

Ubicación predeterminada donde se almacenará la parte.

### Ejemplos

- Warehouse A
- Shelf 2
- Rack B

### Función

Facilitar la gestión del inventario.

---

## Default Expiry

**Obligatorio:** No

### Descripción

Tiempo de expiración predeterminado en días.

### Ejemplo

```
365
```

### Función

Utilizado para materiales perecederos.

---

## Minimum Stock

**Obligatorio:** No

### Descripción

Cantidad mínima recomendada.

### Ejemplo

```
10
```

### Función

Generar alertas cuando el inventario es bajo.

---

## Maximum Stock

**Obligatorio:** No

### Descripción

Cantidad máxima recomendada.

### Ejemplo

```
1000
```

### Función

Evitar sobreabastecimiento.

---

# Opciones Tipo Switch

Las siguientes opciones pueden activarse o desactivarse según las necesidades del usuario.

## Component

### Descripción

Indica que la parte puede utilizarse para construir otras partes.

### Activado

- Puede incluirse en una BOM.
- Puede utilizarse como componente de fabricación.

### Ejemplos

- Tornillo
- Sensor
- Motor

---

## Assembly

### Descripción

Indica que la parte puede fabricarse a partir de otras partes.

### Activado

- Puede tener una BOM.
- Puede utilizar órdenes de manufactura.

### Ejemplos

- Laptop
- Mesa
- Automóvil

---

## Is Template

### Descripción

Convierte la parte en una plantilla reutilizable.

### Activado

- Puede utilizarse como base para nuevas variantes.

---

## Testable

### Descripción

Permite registrar resultados de pruebas de calidad.

### Activado

- Se habilita el registro de pruebas.

### Ejemplos

- Sensores
- Fuentes de alimentación

---

## Trackable

### Descripción

Permite trazabilidad individual por unidad.

### Activado

- Cada unidad puede identificarse individualmente.

### Ejemplos

- Equipos médicos
- Equipos electrónicos

---

## Purchaseable

### Descripción

Indica que la parte puede comprarse a proveedores.

### Activado

Se habilita la sección:

- Initial Supplier
- Supplier
- SKU
- Manufacturer
- MPN

### Ejemplos

- Materia prima
- Tornillos
- Sensores

---

## Salable

### Descripción

Indica que la parte puede venderse a clientes.

### Activado

La parte podrá utilizarse en órdenes de venta.

---

## Virtual

### Descripción

Indica que la parte no existe físicamente.

### Ejemplos

- Licencias de software
- Servicios
- Suscripciones

### Activado

- No se crea inventario físico.
- No se registra stock.

---

## Locked

### Descripción

Impide modificaciones posteriores sobre la parte.

### Activado

- La parte queda bloqueada para edición.

---

## Active

### Descripción

Determina si la parte se encuentra disponible para uso.

### Activado

- Visible y utilizable por el sistema.

### Desactivado

- Oculta o deshabilitada para operaciones normales.

---

## Copy Category Parameters

### Descripción

Copia automáticamente los parámetros definidos en la categoría seleccionada.

### Activado

Los parámetros de la categoría son heredados por la nueva parte.

---

# Initial Stock

## Descripción

Permite registrar inventario inicial durante la creación de la parte.

## Campos

### Quantity

Cantidad inicial de inventario.

### Location

Ubicación donde se almacenará inicialmente el producto.

## Función

Crear automáticamente registros de inventario al guardar la parte.

---

# Initial Supplier

## Condición

Esta sección aparece únicamente cuando:

```
Purchaseable = ON
```

## Campos

- Supplier
- SKU
- Manufacturer
- MPN

## Función

Registrar desde el inicio la relación entre proveedor y producto.

---

# Botones

## Submit

Guarda la nueva parte en la base de datos.

### Flujo interno

```
Formulario
↓
POST /api/part/
↓
Backend Django
↓
Modelo Part
↓
Base de datos
```

---

## Cancel

Cancela la operación sin guardar cambios.

---

# Ejemplos de Configuración

## Producto Comprable y Vendible

```
Category: Furniture
Name: Blue Chair

Component: ON
Purchaseable: ON
Salable: ON
Active: ON

Trackable: OFF
Virtual: OFF
```

## Producto Fabricado

```
Category: Furniture
Name: Blue Table

Assembly: ON
Salable: ON
Active: ON
```

## Producto Virtual

```
Category: Software
Name: Office License

Virtual: ON
Salable: ON
Purchaseable: OFF
```