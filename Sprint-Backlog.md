# Sprint Backlog – Proyecto InvenTree

---

## Sprint 1: Infraestructura y Configuración DevOps

**Fecha:** 13/05/2026 - 26/05/2026

### Objetivo
Preparar la infraestructura necesaria para el despliegue y desarrollo del sistema.

### Historias y tareas

- **ST-101:** Realizar fork del repositorio oficial de InvenTree  
- **ST-102:** Configurar PostgreSQL y ejecutar migraciones iniciales  
- **ST-103:** Configurar Docker y Docker Compose  
- **ST-104:** Configurar GitHub Actions para CI/CD  
- **ST-105:** Elaborar documentación arquitectónica del sistema  

### Entregables

- Fork del repositorio  
- PostgreSQL configurado  
- Docker y Docker Compose operativos  
- GitHub Actions configurado  
- Documentación arquitectónica  

---

## Sprint 2: Configuración Global, Seguridad y Gestión Inicial del Catálogo

**Fecha:** 27/05/2026 - 09/06/2026

### Objetivo
Implementar el dashboard principal, la gestión de permisos y la estructura jerárquica de categorías.

### Historias y tareas

- **US-01 Dashboard Principal**
  - Desarrollar endpoint DRF para agregar métricas de resumen
  - Implementar componentes de interfaz (Cards/Widgets)
  - Añadir navegación mediante react-router

- **US-02 Roles y Permisos**
  - Configurar grupos predeterminados en la base de datos
  - Aplicar decoradores de permisos y clases base en vistas DRF
  - Condicionar el renderizado de la barra lateral según permisos

- **US-03 Categorías de Partes**
  - Definir modelo PartCategory heredando de MPTTModel
  - Crear validadores de borrado mediante ProtectedError
  - Implementar árbol interactivo expandible y colapsable  

### Entregables

- Dashboard funcional  
- Gestión de usuarios y permisos  
- Categorías MPTT implementadas  

---

## Sprint 3: Gestión Integral del Inventario Físico

**Fecha:** 10/06/2026 - 23/06/2026

### Objetivo
Implementar catálogo de partes, parámetros técnicos y gestión básica de inventario.

### Historias y tareas

- **US-04 Registrar Parte**
  - Crear modelo Part y serializador API
  - Diseñar vista de detalle con pestañas
  - Implementar subida y redimensionado de imágenes

- **US-05 Parámetros de Partes**
  - Crear modelos PartParameterTemplate y PartParameter
  - Desarrollar API anidada para parámetros
  - Implementar filtrado por parámetros técnicos

- **US-06 Ubicaciones**
  - Desarrollar modelo StockLocation
  - Implementar generación PDF con QR o código de barras
  - Crear vista de árbol de ubicaciones

- **US-07 Ingreso de Stock**
  - Crear modelo StockItem asociado a Part y StockLocation
  - Implementar validadores de cantidades negativas
  - Crear endpoint para recepción manual de stock  

### Entregables

- Registro de partes operativo  
- Parámetros técnicos configurables  
- Ubicaciones jerárquicas  
- Ingreso de stock funcional  

---

## Sprint 4: Gestión de Proveedores y Abastecimiento

**Fecha:** 24/06/2026 - 07/07/2026

### Objetivo
Implementar movimientos de inventario, trazabilidad y gestión de proveedores.

### Historias y tareas

- **US-08 Transferencia de Stock**
  - Crear lógica transaccional Split & Move
  - Desarrollar modal para movimiento de stock
  - Generar registros de tracking

- **US-09 Tracking**
  - Definir modelo StockItemTracking
  - Implementar señales post_save
  - Crear API de consulta de historial

- **US-10 Gestión de Proveedores**
  - Diseñar CRUD de Company y Contact
  - Mostrar estadísticas del proveedor

- **US-11 Supplier Parts**
  - Crear modelos SupplierPart y SupplierPriceBreak
  - Adaptar interfaz comparativa de proveedores  

### Entregables

- Transferencias de stock  
- Sistema de trazabilidad  
- Gestión de proveedores  
- Catálogo de partes de proveedor  

---

## Sprint 5: Manufactura y Planificación de Producción

**Fecha:** 08/07/2026 - 21/07/2026

### Objetivo
Implementar compras y listas de materiales para producción.

### Historias y tareas

- **US-12 Órdenes de Compra**
  - Crear modelos PurchaseOrder y PurchaseOrderLineItem
  - Integrar exportación PDF con WeasyPrint
  - Implementar máquina de estados

- **US-13 Recepción de Compras**
  - Crear endpoint receive_po
  - Implementar validaciones contra recepciones dobles
  - Generar trazabilidad enlazada a la orden

- **US-14 BOM**
  - Definir modelo BomItem
  - Desarrollar algoritmo DAG para evitar ciclos
  - Implementar importación y exportación CSV  

### Entregables

- Órdenes de compra  
- Recepción automatizada de mercancía  
- Listas de materiales (BOM)  

---

## Sprint 6: Producción Final, Ventas y Automatización CI/CD

**Fecha:** 22/07/2026 - 04/08/2026

### Objetivo
Completar manufactura, ventas y automatización del ciclo de entrega.

### Historias y tareas

- **US-15 Build Orders**
  - Crear modelo Build
  - Desarrollar análisis de viabilidad de stock
  - Implementar vista con barra de progreso

- **US-16 Asignación de Stock**
  - Definir modelo BuildItem
  - Crear validación de sobreasignación
  - Desarrollar asistente de asignación guiada

- **US-17 Completar Fabricación**
  - Implementar lógica transaccional Atomic Commit
  - Registrar trazabilidad de consumo y producto final

- **US-18 Gestión de Clientes**
  - Extender interfaz para múltiples direcciones
  - Crear filtros API para clientes

- **US-19 Órdenes de Venta**
  - Definir modelos SalesOrder y SalesOrderLineItem
  - Desarrollar interfaz de creación y cálculo de subtotales

- **US-20 Despachos**
  - Crear modelos SalesOrderShipment y SalesOrderAllocation
  - Implementar validación automática de cierre
  - Generar Packing Slip en PDF

- **CI/CD**
  - Automatizar pruebas mediante GitHub Actions
  - Automatizar construcción de imágenes Docker  

### Entregables

- Órdenes de fabricación  
- Asignación de stock para producción  
- Fabricación completada  
- Gestión de clientes  
- Órdenes de venta  
- Despachos  
- Automatización CI/CD completa  