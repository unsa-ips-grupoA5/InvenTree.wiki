# Manual de Usuario - Crear una Ubicación de Inventario (Stock Location)

## Objetivo

La funcionalidad **Add Stock Location** permite crear ubicaciones donde se almacenarán los productos dentro del sistema InvenTree.

Las ubicaciones pueden representar:

- Almacenes.
- Áreas de producción.
- Estanterías.
- Laboratorios.
- Depósitos externos.
- Zonas de recepción.
- Zonas de despacho.

Las ubicaciones se organizan de forma jerárquica, permitiendo construir una estructura de almacenamiento similar a la realidad física de la empresa.

---

# Acceso a la Funcionalidad

Desde el menú principal:

```text
Stock
 └── Stock Locations
      └── Botón "+"
```

Al seleccionar el botón **+**, el sistema muestra el formulario **Add Stock Location**.

---

# Campos del Formulario

## Parent Location

**Obligatorio:** No

### Descripción

Permite seleccionar una ubicación padre.

### Función

Construye la estructura jerárquica de ubicaciones.

### Ejemplo

```text
Warehouse
 ├── Shelf A
 ├── Shelf B
 └── Shelf C
```

Si se crea:

```text
Shelf A
```

su ubicación padre sería:

```text
Warehouse
```

### Consideraciones

- Si se deja vacío, la ubicación se crea en el nivel principal.
- Puede utilizarse para construir estructuras complejas de almacenamiento.

---

## Name

**Obligatorio:** Sí

### Descripción

Nombre de la ubicación.

### Función

Identifica la ubicación dentro del sistema.

### Ejemplos

```text
Warehouse A
Shelf B
Electronics Lab
Production Area
```

### Restricciones

- No puede quedar vacío.
- Debe ser único dentro de la misma ubicación padre.

---

## Description

**Obligatorio:** No

### Descripción

Información adicional sobre la ubicación.

### Función

Permite documentar el propósito de la ubicación.

### Ejemplos

```text
Main warehouse for finished products.
```

```text
Storage area for electronic components.
```

---

# Opciones Tipo Switch

Las siguientes opciones pueden activarse o desactivarse según las necesidades de la organización.

---

## Structural

### Descripción

Indica que la ubicación servirá únicamente para organizar otras ubicaciones.

### Activado

```text
Structural = ON
```

### Comportamiento

No se podrán almacenar productos directamente en esta ubicación.

Sin embargo, sí podrán almacenarse en sus ubicaciones hijas.

### Ejemplo

```text
Warehouse
 ├── Shelf A
 ├── Shelf B
 └── Shelf C
```

Si:

```text
Warehouse
```

es estructural:

- No se puede guardar inventario directamente en Warehouse.
- Sí se puede guardar inventario en Shelf A.
- Sí se puede guardar inventario en Shelf B.

### Cuándo utilizarlo

Cuando la ubicación represente únicamente una agrupación lógica.

---

### Desactivado

```text
Structural = OFF
```

La ubicación podrá contener inventario directamente.

Ejemplo:

```text
Shelf A
```

podrá almacenar productos.

---

## External

### Descripción

Indica que la ubicación se encuentra fuera de las instalaciones principales de la organización.

### Activado

```text
External = ON
```

### Ejemplos

```text
Proveedor
Almacén tercerizado
Sucursal remota
Cliente
Centro logístico externo
```

### Función

Permite distinguir ubicaciones externas de las ubicaciones internas.

### Beneficios

- Mejor control logístico.
- Mejor trazabilidad.
- Mayor claridad en reportes.

---

### Desactivado

```text
External = OFF
```

La ubicación se considera parte de las instalaciones internas de la organización.

Ejemplos:

```text
Warehouse
Production Area
Electronics Lab
```

---

# Icon

**Obligatorio:** No

### Descripción

Permite asignar un icono visual a la ubicación.

### Función

Facilita la identificación visual dentro del árbol de ubicaciones.

### Ejemplos

- Icono de almacén.
- Icono de laboratorio.
- Icono de fábrica.
- Icono de estantería.

### Consideraciones

- No afecta la funcionalidad.
- Es únicamente visual.

---

# Location Type

**Obligatorio:** No

### Descripción

Permite clasificar la ubicación según su tipo.

### Función

Mejorar la organización y clasificación de las ubicaciones.

### Ejemplos

```text
Warehouse
Room
Shelf
Drawer
Production Area
Laboratory
```

### Beneficios

- Facilita filtrados.
- Facilita reportes.
- Mejora la organización visual.

### Nota Técnica

En el sistema, un tipo de ubicación puede definir:

- Nombre.
- Descripción.
- Icono predeterminado.

Cuando una ubicación no tiene icono propio, puede heredar el icono definido por su tipo.

---

# Keep Form Open

## Descripción

Permite mantener abierto el formulario después de guardar la ubicación.

### Activado

```text
Keep Form Open = ON
```

El formulario permanece abierto para registrar varias ubicaciones consecutivamente.

### Desactivado

```text
Keep Form Open = OFF
```

El formulario se cierra automáticamente después del registro exitoso.

---

# Botones

## Submit

Guarda la nueva ubicación en la base de datos.

### Flujo Interno

```text
Formulario
↓
POST /api/stock/location/
↓
Backend Django
↓
StockLocation
↓
Base de Datos
```

### Resultado

La ubicación queda disponible para:

- Almacenar inventario.
- Organizar otras ubicaciones.
- Ser utilizada en movimientos de stock.

---

## Cancel

Cancela la operación.

### Resultado

No se guarda ninguna información.

---

# Ejemplos de Uso

## Ejemplo 1: Crear un Almacén Principal

```text
Name: Warehouse
Structural: ON
External: OFF
```

Resultado:

```text
Warehouse
```

La ubicación servirá como contenedor para otras ubicaciones.

---

## Ejemplo 2: Crear una Estantería

```text
Parent Location: Warehouse
Name: Shelf A
Structural: OFF
External: OFF
```

Resultado:

```text
Warehouse
 └── Shelf A
```

Los productos podrán almacenarse directamente en Shelf A.

---

## Ejemplo 3: Crear un Almacén Externo

```text
Name: External Storage
Structural: OFF
External: ON
```

Resultado:

```text
External Storage
```

La ubicación será identificada como almacenamiento externo.

---

## Ejemplo 4: Crear una Zona de Producción

```text
Name: Assembly Area
Location Type: Production Area
Structural: OFF
External: OFF
```

Resultado:

La ubicación quedará clasificada como área de producción.

---

# Recomendaciones

- Utilizar ubicaciones estructurales para representar almacenes generales.
- Utilizar ubicaciones no estructurales para almacenar inventario.
- Marcar como externas únicamente las ubicaciones fuera del control físico directo de la organización.
- Definir tipos de ubicación para mantener una estructura consistente.
- Utilizar iconos para facilitar la navegación visual.

---

# Resumen

| Campo | Obligatorio | Descripción |
|---------|---------|---------|
| Parent Location | No | Ubicación padre |
| Name | Sí | Nombre de la ubicación |
| Description | No | Descripción adicional |
| Structural | No | Solo organiza ubicaciones hijas |
| External | No | Ubicación externa |
| Icon | No | Icono visual |
| Location Type | No | Clasificación de la ubicación |
| Keep Form Open | No | Mantener formulario abierto |

---

# Casos de Uso Típicos

```text
Factory
 ├── Raw Materials
 ├── Production Area
 ├── Quality Control
 └── Finished Goods
```

```text
Warehouse
 ├── Shelf A
 ├── Shelf B
 └── Shelf C
```

```text
Company
 ├── Main Warehouse
 ├── Branch Warehouse
 └── External Storage
```

Estas estructuras permiten representar con precisión la organización física del inventario dentro de InvenTree.