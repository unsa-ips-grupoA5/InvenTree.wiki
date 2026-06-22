# Manual de Usuario - Crear una Categoría de Parte (Part Category)

## Objetivo

La funcionalidad **New Part Category** permite crear categorías para organizar las partes dentro del sistema InvenTree.

Las categorías facilitan:

- La clasificación de productos.
- La navegación del catálogo.
- La aplicación de parámetros comunes.
- La generación de reportes.
- La organización jerárquica de componentes y productos.

---

# Acceso a la Funcionalidad

Desde el menú principal:

```text
Parts
 └── Part Categories
      └── Botón "+"
```

Al seleccionar el botón **+**, el sistema muestra el formulario **New Part Category**.

---

# Campos del Formulario

## Parent Category

**Obligatorio:** No

### Descripción

Permite seleccionar una categoría padre para crear una estructura jerárquica.

### Función

Organiza las categorías en forma de árbol.

### Ejemplo

```text
Electronics
 ├── Sensors
 ├── Connectors
 └── Microcontrollers
```

En este caso:

```text
Sensors
```

tendría como categoría padre:

```text
Electronics
```

### Consideraciones

- Si no se selecciona una categoría padre, la nueva categoría se crea en el nivel raíz.
- Puede utilizarse para construir estructuras complejas de clasificación.

---

## Name

**Obligatorio:** Sí

### Descripción

Nombre de la categoría.

### Función

Identifica la categoría dentro del sistema.

### Ejemplos

```text
Electronics
Furniture
Paint
Connectors
```

### Restricciones

- No puede quedar vacío.
- Debe ser descriptivo y representativo de los elementos que contendrá.

---

## Description

**Obligatorio:** No

### Descripción

Información adicional sobre la categoría.

### Función

Permite documentar el propósito o contenido de la categoría.

### Ejemplo

```text
Electronic components used in industrial automation systems.
```

---

## Default Location

**Obligatorio:** No

### Descripción

Ubicación predeterminada para las partes creadas dentro de esta categoría.

### Función

Cuando se cree una nueva parte perteneciente a esta categoría, el sistema podrá sugerir automáticamente esta ubicación.

### Ejemplos

```text
Warehouse A
Shelf B
Rack 3
```

### Beneficio

Reduce errores y agiliza la gestión de inventario.

---

## Default Keywords

**Obligatorio:** No

### Descripción

Palabras clave que serán heredadas por las partes creadas dentro de esta categoría.

### Función

Facilitar búsquedas y filtrados posteriores.

### Ejemplo

```text
electronics,sensor,industrial
```

### Beneficio

Permite clasificar automáticamente nuevas partes.

---

# Opciones Tipo Switch

Las siguientes opciones pueden activarse o desactivarse según las necesidades de la organización.

---

## Structural

### Descripción

Indica que la categoría será utilizada únicamente para organizar otras categorías.

### Activado

```text
Structural = ON
```

### Comportamiento

Las partes NO pueden asignarse directamente a esta categoría.

Únicamente podrán asignarse a sus categorías hijas.

### Ejemplo

```text
Electronics
 ├── Sensors
 ├── Connectors
 └── Displays
```

Si:

```text
Electronics
```

es estructural:

- No se podrá crear una parte dentro de Electronics.
- Sí se podrá crear una parte dentro de Sensors.
- Sí se podrá crear una parte dentro de Connectors.

### Cuándo utilizarlo

Cuando la categoría sirva únicamente para organización.

---

### Desactivado

```text
Structural = OFF
```

Las partes podrán asignarse directamente a esta categoría.

Ejemplo:

```text
Paint
```

Podrá contener productos sin necesidad de subcategorías.

---

# Icon

**Obligatorio:** No

### Descripción

Permite asociar un icono visual a la categoría.

### Función

Facilita la identificación visual dentro del sistema.

### Ejemplos

- Icono de electrónica.
- Icono de muebles.
- Icono de herramientas.

### Consideraciones

- Es completamente opcional.
- No afecta el funcionamiento de la categoría.

---

# Keep Form Open

## Descripción

Permite mantener abierto el formulario después de guardar la categoría.

### Activado

```text
Keep Form Open = ON
```

El formulario permanece abierto para registrar múltiples categorías consecutivamente.

### Desactivado

```text
Keep Form Open = OFF
```

El formulario se cierra después del registro exitoso.

---

# Botones

## Submit

Guarda la nueva categoría en la base de datos.

### Flujo interno

```text
Formulario
↓
POST /api/part/category/
↓
Backend Django
↓
PartCategory
↓
Base de Datos
```

### Resultado

La categoría queda disponible para asignar nuevas partes.

---

## Cancel

Cancela la operación.

### Resultado

No se guarda ninguna información.

---

# Ejemplos de Uso

## Ejemplo 1: Categoría Raíz

```text
Name: Electronics

Parent Category: Vacío
Structural: ON
```

Resultado:

```text
Electronics
```

se convierte en una categoría principal utilizada para organizar otras categorías.

---

## Ejemplo 2: Subcategoría

```text
Parent Category: Electronics
Name: Sensors
Structural: OFF
```

Resultado:

```text
Electronics
 └── Sensors
```

Las partes podrán registrarse directamente en Sensors.

---

## Ejemplo 3: Categoría Operativa

```text
Name: Paint

Structural: OFF
```

Resultado:

```text
Paint
```

Las partes podrán asignarse directamente a esta categoría.

---

# Recomendaciones

- Utilizar categorías estructurales para organizar grandes cantidades de productos.
- Evitar estructuras excesivamente profundas.
- Definir ubicaciones predeterminadas cuando sea posible.
- Utilizar palabras clave para mejorar las búsquedas.
- Mantener una nomenclatura consistente en todas las categorías.

---

# Resumen

| Campo | Obligatorio | Descripción |
|---------|---------|---------|
| Parent Category | No | Categoría padre |
| Name | Sí | Nombre de la categoría |
| Description | No | Descripción adicional |
| Default Location | No | Ubicación predeterminada |
| Default Keywords | No | Palabras clave heredadas |
| Structural | No | Categoría solo organizativa |
| Icon | No | Icono visual |
| Keep Form Open | No | Mantener formulario abierto |
