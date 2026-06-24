# Sprint Backlog – Proyecto InvenTree

---

## Sprint 1: Infraestructura y Configuracion DevOps

| Historia | Actividades / Tareas |
|----------|----------------------|
| ST-101 | Realizar fork del repositorio oficial de InvenTree |
| ST-102 | Configurar PostgreSQL y ejecutar migraciones iniciales |
| ST-103 | Configurar Docker y Docker Compose |
| ST-104 | Configurar GitHub Actions para CI/CD |
| ST-105 | Elaborar documentacion arquitectonica del sistema |

### Entregables

| Entregables |
|-------------|
| Fork del repositorio |
| PostgreSQL configurado |
| Docker y Docker Compose operativos |
| GitHub Actions configurado |
| Documentacion arquitectonica |

---

## Sprint 2: Configuracion Global, Seguridad y Gestion Inicial del Catalogo

| Historia | Actividades / Tareas |
|----------|----------------------|
| US-01 Dashboard Principal | Desarrollar endpoint DRF para agregar metricas de resumen |
| US-01 Dashboard Principal | Implementar componentes de interfaz (Cards/Widgets) |
| US-01 Dashboard Principal | Añadir navegacion mediante react-router |
| US-02 Roles y Permisos | Configurar grupos predeterminados en la base de datos |
| US-02 Roles y Permisos | Aplicar decoradores de permisos y clases base en vistas DRF |
| US-02 Roles y Permisos | Condicionar el renderizado de la barra lateral segun permisos |
| US-03 Categorias de Partes | Definir modelo PartCategory heredando de MPTTModel |
| US-03 Categorias de Partes | Crear validadores de borrado mediante ProtectedError |
| US-03 Categorias de Partes | Implementar arbol interactivo expandible y colapsable |

### Entregables

| Entregables |
|-------------|
| Dashboard funcional |
| Gestion de usuarios y permisos |
| Categorias MPTT implementadas |

---

## Sprint 3: Gestion Integral del Inventario Fisico

| Historia | Actividades / Tareas |
|----------|----------------------|
| US-04 Registrar Parte | Crear modelo Part y serializador API |
| US-04 Registrar Parte | Disenar vista de detalle con pestañas |
| US-04 Registrar Parte | Implementar subida y redimensionado de imagenes |
| US-05 Parametros de Partes | Crear modelos PartParameterTemplate y PartParameter |
| US-05 Parametros de Partes | Desarrollar API anidada para parametros |
| US-05 Parametros de Partes | Implementar filtrado por parametros tecnicos |
| US-06 Ubicaciones | Desarrollar modelo StockLocation |
| US-06 Ubicaciones | Implementar generacion PDF con QR o codigo de barras |
| US-06 Ubicaciones | Crear vista de arbol de ubicaciones |
| US-07 Ingreso de Stock | Crear modelo StockItem asociado a Part y StockLocation |
| US-07 Ingreso de Stock | Implementar validadores de cantidades negativas |
| US-07 Ingreso de Stock | Crear endpoint para recepcion manual de stock |

### Entregables

| Entregables |
|-------------|
| Registro de partes operativo |
| Parametros tecnicos configurables |
| Ubicaciones jerarquicas |
| Ingreso de stock funcional |

---

## Sprint 4: Gestion de Proveedores y Abastecimiento

| Historia | Actividades / Tareas |
|----------|----------------------|
| US-08 Transferencia de Stock | Crear logica transaccional Split & Move |
| US-08 Transferencia de Stock | Desarrollar modal para movimiento de stock |
| US-08 Transferencia de Stock | Generar registros de tracking |
| US-09 Tracking | Definir modelo StockItemTracking |
| US-09 Tracking | Implementar senales post_save |
| US-09 Tracking | Crear API de consulta de historial |
| US-10 Gestion de Proveedores | Disenar CRUD de Company y Contact |
| US-10 Gestion de Proveedores | Mostrar estadisticas del proveedor |
| US-11 Supplier Parts | Crear modelos SupplierPart y SupplierPriceBreak |
| US-11 Supplier Parts | Adaptar interfaz comparativa de proveedores |

### Entregables

| Entregables |
|-------------|
| Transferencias de stock |
| Sistema de trazabilidad |
| Gestion de proveedores |
| Catalogo de partes de proveedor |

---

## Sprint 5: Manufactura y Planificacion de Produccion

| Historia | Actividades / Tareas |
|----------|----------------------|
| US-12 Ordenes de Compra | Crear modelos PurchaseOrder y PurchaseOrderLineItem |
| US-12 Ordenes de Compra | Integrar exportacion PDF con WeasyPrint |
| US-12 Ordenes de Compra | Implementar maquina de estados |
| US-13 Recepcion de Compras | Crear endpoint receive_po |
| US-13 Recepcion de Compras | Implementar validaciones contra recepciones dobles |
| US-13 Recepcion de Compras | Generar trazabilidad enlazada a la orden |
| US-14 BOM | Definir modelo BomItem |
| US-14 BOM | Desarrollar algoritmo DAG para evitar ciclos |
| US-14 BOM | Implementar importacion y exportacion CSV |

### Entregables

| Entregables |
|-------------|
| Ordenes de compra |
| Recepcion automatizada de mercancia |
| Listas de materiales (BOM) |

---

## Sprint 6: Produccion Final, Ventas y Automatizacion CI/CD

| Historia | Actividades / Tareas |
|----------|----------------------|
| US-15 Build Orders | Crear modelo Build |
| US-15 Build Orders | Desarrollar analisis de viabilidad de stock |
| US-15 Build Orders | Implementar vista con barra de progreso |
| US-16 Asignacion de Stock | Definir modelo BuildItem |
| US-16 Asignacion de Stock | Crear validacion de sobreasignacion |
| US-16 Asignacion de Stock | Desarrollar asistente de asignacion guiada |
| US-17 Completar Fabricacion | Implementar logica transaccional Atomic Commit |
| US-17 Completar Fabricacion | Registrar trazabilidad de consumo y producto final |
| US-18 Gestion de Clientes | Extender interfaz para multiples direcciones |
| US-18 Gestion de Clientes | Crear filtros API para clientes |
| US-19 Ordenes de Venta | Definir modelos SalesOrder y SalesOrderLineItem |
| US-19 Ordenes de Venta | Desarrollar interfaz de creacion y calculo de subtotales |
| US-20 Despachos | Crear modelos SalesOrderShipment y SalesOrderAllocation |
| US-20 Despachos | Implementar validacion automatica de cierre |
| US-20 Despachos | Generar Packing Slip en PDF |

### Entregables

| Entregables |
|-------------|
| Ordenes de fabricacion |
| Asignacion de stock para produccion |
| Fabricacion completada |
| Gestion de clientes |
| Ordenes de venta |
| Despachos |
| Automatizacion CI/CD completa |