# Sprint Backlog – Proyecto InvenTree

---

## Sprint 1: Infraestructura y Configuracion DevOps

| Historia | Actividades / Tareas |
|----------|----------------------|
| ST-101 | - Inicializar entorno de desarrollo local<br>- Clonar repositorio oficial de InvenTree<br>- Levantar PostgreSQL como motor de base de datos<br>- Ejecutar migraciones base de Django para dejar el sistema funcional |
| ST-102 | - Containerizar el stack tecnologico con Docker<br>- Configurar Docker Compose para entorno unificado<br>- Levantar backend, base de datos y cache en un solo entorno |
| ST-103 | - Configurar pipeline CI/CD en GitHub Actions<br>- Automatizar ejecucion de pruebas unitarias<br>- Integrar analisis de calidad de codigo (linters)<br>- Validar integracion segura hacia rama principal |
| ST-104 | - Realizar analisis arquitectonico del sistema InvenTree<br>- Documentar API backend y estructura del frontend React<br>- Definir patrones de enrutamiento y serializacion |

### Entregables

| Entregables |
|-------------|
| Entorno de desarrollo local funcional |
| Base de datos PostgreSQL configurada |
| Stack Docker y Docker Compose operativo |
| Pipeline CI/CD con GitHub Actions configurado |
| Documentacion arquitectonica del sistema |

---

## Sprint 2: Configuracion Global, Seguridad y Gestion Inicial del Catalogo

| Historia | Actividades / Tareas |
|----------|----------------------|
| US-01 Dashboard Principal | - Desarrollar endpoint DRF para agregar metricas de resumen<br>- Implementar componentes de interfaz (Cards/Widgets)<br>- Añadir navegacion mediante react-router |
| US-02 Roles y Permisos | - Configurar grupos predeterminados en la base de datos<br>- Aplicar decoradores de permisos y clases base en vistas DRF<br>- Condicionar el renderizado de la barra lateral segun permisos |
| US-03 Categorias de Partes | - Definir modelo PartCategory heredando de MPTTModel<br>- Crear validadores de borrado mediante ProtectedError<br>- Implementar arbol interactivo expandible y colapsable |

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
| US-04 Registrar Parte | - Crear modelo Part y serializador API<br>- Disenar vista de detalle con pestañas<br>- Implementar subida y redimensionado de imagenes |
| US-05 Parametros de Partes | - Crear modelos PartParameterTemplate y PartParameter<br>- Desarrollar API anidada para parametros<br>- Implementar filtrado por parametros tecnicos |
| US-06 Ubicaciones | - Desarrollar modelo StockLocation<br>- Implementar generacion PDF con QR o codigo de barras<br>- Crear vista de arbol de ubicaciones |
| US-07 Ingreso de Stock | - Crear modelo StockItem asociado a Part y StockLocation<br>- Implementar validadores de cantidades negativas<br>- Crear endpoint para recepcion manual de stock |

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
| US-08 Transferencia de Stock | - Crear logica transaccional Split & Move<br>- Desarrollar modal para movimiento de stock<br>- Generar registros de tracking |
| US-09 Tracking | - Definir modelo StockItemTracking<br>- Implementar senales post_save<br>- Crear API de consulta de historial |
| US-10 Gestion de Proveedores | - Disenar CRUD de Company y Contact<br>- Mostrar estadisticas del proveedor |
| US-11 Supplier Parts | - Crear modelos SupplierPart y SupplierPriceBreak<br>- Adaptar interfaz comparativa de proveedores |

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
| US-12 Ordenes de Compra | - Crear modelos PurchaseOrder y PurchaseOrderLineItem<br>- Integrar exportacion PDF con WeasyPrint<br>- Implementar maquina de estados |
| US-13 Recepcion de Compras | - Crear endpoint receive_po<br>- Implementar validaciones contra recepciones dobles<br>- Generar trazabilidad enlazada a la orden |
| US-14 BOM | - Definir modelo BomItem<br>- Desarrollar algoritmo DAG para evitar ciclos<br>- Implementar importacion y exportacion CSV |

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
| US-15 Build Orders | - Crear modelo Build<br>- Desarrollar analisis de viabilidad de stock<br>- Implementar vista con barra de progreso |
| US-16 Asignacion de Stock | - Definir modelo BuildItem<br>- Crear validacion de sobreasignacion<br>- Desarrollar asistente de asignacion guiada |
| US-17 Completar Fabricacion | - Implementar logica transaccional Atomic Commit<br>- Registrar trazabilidad de consumo y producto final |
| US-18 Gestion de Clientes | - Extender interfaz para multiples direcciones<br>- Crear filtros API para clientes |
| US-19 Ordenes de Venta | - Definir modelos SalesOrder y SalesOrderLineItem<br>- Desarrollar interfaz de creacion y calculo de subtotales |
| US-20 Despachos | - Crear modelos SalesOrderShipment y SalesOrderAllocation<br>- Implementar validacion automatica de cierre<br>- Generar Packing Slip en PDF |
| CI/CD | - Automatizar pruebas mediante GitHub Actions<br>- Automatizar construccion de imagenes Docker |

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