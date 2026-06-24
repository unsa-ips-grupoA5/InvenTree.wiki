# Road Sprint del Proyecto InvenTree
---
# Product Backlog - Proyecto InvenTree ERP

| ID | Historia de Usuario | Prioridad | Criterios de Aceptación |
|----|---------------------|-----------|-------------------------|
| ST-101 | Como integrante del equipo, quiero realizar el fork del repositorio oficial de InvenTree para trabajar sobre una copia propia del proyecto. | Alta | El repositorio debe estar disponible en la cuenta del equipo. Se debe mantener el historial completo del proyecto original. |
| ST-102 | Como integrante del equipo, quiero configurar PostgreSQL para almacenar correctamente toda la información del sistema. | Alta | La base de datos debe conectarse exitosamente con InvenTree. Las migraciones deben ejecutarse sin errores. |
| ST-103 | Como integrante del equipo, quiero desplegar InvenTree mediante Docker y Docker Compose para facilitar la instalación y ejecución del sistema. | Alta | Todos los contenedores deben ejecutarse correctamente. El sistema debe ser accesible desde el navegador. |
| ST-104 | Como integrante del equipo, quiero configurar GitHub Actions para automatizar pruebas y validaciones del proyecto. | Alta | El workflow debe ejecutarse automáticamente ante cada push o pull request. Los resultados deben mostrarse en GitHub Actions. |
| US-01 | Como usuario del sistema, quiero visualizar un dashboard principal para obtener rápidamente información relevante del inventario y operaciones. | Media | El sistema debe mostrar un panel inicial tras iniciar sesión. Deben visualizarse métricas de stock, órdenes de compra y fabricación. Los widgets deben permitir navegación a las vistas relacionadas. |
| US-02 | Como administrador, quiero gestionar roles y permisos para controlar el acceso de los usuarios a los distintos módulos del sistema. | Alta | Debe existir un panel de administración de usuarios y grupos. Los permisos deben ser granulares. Los usuarios sin permisos no deben visualizar ni acceder a módulos restringidos. |
| US-03 | Como administrador de inventario, quiero crear una jerarquía de categorías para organizar adecuadamente las partes y componentes. | Alta | Debe permitirse crear categorías raíz y subcategorías. Los nombres deben ser únicos dentro de su nivel. No debe permitirse eliminar categorías con dependencias asociadas. |
| US-04 | Como jefe de almacén, quiero definir ubicaciones jerárquicas para representar físicamente la distribución del inventario. | Alta | Debe soportar estructuras jerárquicas ilimitadas. Cada ubicación debe mostrar el stock contenido. Debe permitir generar etiquetas QR. |
| US-05 | Como operario de almacén, quiero registrar el ingreso de stock para reflejar la disponibilidad real de productos en el sistema. | Alta | Debe seleccionarse una parte, cantidad y ubicación. Debe soportar números de serie o lote. El stock disponible debe actualizarse automáticamente. |
| US-06 | Como operario de almacén, quiero transferir stock entre ubicaciones para mantener actualizado el estado físico del inventario. | Alta | Debe permitir mover uno o varios ítems. Debe especificarse una ubicación destino. Debe soportar movimientos parciales de stock. |
| US-07 | Como auditor, quiero consultar la trazabilidad e historial de movimientos de stock para garantizar el seguimiento de cada artículo. | Media | Debe existir una pestaña de seguimiento. Debe registrarse fecha, usuario y acción realizada. El historial no debe poder modificarse por usuarios comunes. |
| US-08 | Como encargado de compras, quiero registrar proveedores para administrar adecuadamente las fuentes de abastecimiento. | Alta | Debe registrarse información de contacto. Debe identificarse la empresa como proveedor. Debe soportar múltiples contactos asociados. |
| US-09 | Como encargado de compras, quiero asociar partes con proveedores para gestionar catálogos y precios de suministro. | Alta | Debe relacionarse una parte con uno o varios proveedores. Debe almacenarse SKU, enlace y precios escalonados. |
| US-10 | Como comprador, quiero generar órdenes de compra para formalizar la adquisición de materiales y productos. | Alta | Debe asociarse a un proveedor. Debe permitir agregar líneas de compra. Debe calcular automáticamente el importe total y generar PDF. |
| US-11 | Como operario de almacén, quiero recibir órdenes de compra para actualizar automáticamente el inventario recibido. | Alta | Deben visualizarse las líneas pendientes de recepción. Debe permitirse recepción parcial o total. El stock debe crearse automáticamente al confirmar la recepción. |
| US-12 | Como ingeniero de producción, quiero definir listas de materiales (BOM) para especificar los componentes requeridos en cada ensamblaje. | Alta | Debe permitir agregar múltiples componentes. Debe registrar cantidades requeridas. Debe impedir referencias circulares. |
| US-13 | Como jefe de producción, quiero crear órdenes de fabricación para planificar la construcción de productos ensamblados. | Alta | Debe definirse producto, cantidad y fecha objetivo. El sistema debe verificar disponibilidad de materiales. La orden debe iniciar en estado pendiente. |
| US-14 | Como operario de producción, quiero asignar stock a las órdenes de fabricación para reservar materiales antes del proceso productivo. | Alta | Debe sugerir ubicaciones de stock disponibles. Debe reservar materiales sin retirarlos físicamente. Debe soportar lectura por código de barras. |
| US-15 | Como operario de producción, quiero completar órdenes de fabricación para registrar productos terminados y consumir materiales utilizados. | Alta | Debe permitir definir ubicación destino del producto terminado. Debe descontar componentes utilizados. Debe generar automáticamente el nuevo producto terminado en inventario. |
| US-16 | Como ejecutivo de ventas, quiero registrar clientes para gestionar relaciones comerciales y futuras ventas. | Media | Debe registrarse la empresa como cliente. Debe permitir múltiples direcciones de facturación y despacho. |
| US-17 | Como vendedor, quiero crear órdenes de venta para formalizar compromisos comerciales con los clientes. | Alta | Debe asociarse a un cliente. Debe permitir agregar productos, cantidades y precios. La orden debe iniciar en estado pendiente. |
| US-18 | Como operario de logística, quiero despachar órdenes de venta para reducir inventario y registrar entregas a clientes. | Alta | Debe soportar despachos parciales. Debe asignar stock específico al envío. Debe descontar automáticamente el inventario al despachar. |
| US-19 | Como integrante del equipo DevOps, quiero ejecutar pruebas automáticas mediante GitHub Actions para validar continuamente la calidad del sistema. | Alta | Las pruebas deben ejecutarse automáticamente en cada integración. Deben reportarse resultados de éxito o error. |
| US-20 | Como integrante del equipo DevOps, quiero generar automáticamente imágenes Docker para facilitar despliegues consistentes del sistema. | Alta | Debe construirse una imagen Docker en cada versión estable. La imagen debe estar disponible para despliegue automático. |

---


## Objetivo General

Implementar una simulación completa del marco Scrum sobre el proyecto InvenTree mediante ingeniería inversa funcional, gestión de tareas en GitHub Projects y automatización CI/CD, permitiendo analizar, desplegar, validar y documentar progresivamente cada módulo del ERP.

## Cronograma de Sprints

| Sprint | Fechas | Objetivo | Historias de Usuario | Entregables |
|---------|---------|-----------|----------------------|-------------|
| Sprint 1 | 13/05/2026 - 26/05/2026 | Preparación de infraestructura, despliegue local y configuración DevOps | Infraestructura Técnica (ST-101 a ST-104) | Fork del repositorio, PostgreSQL configurado, Docker y Docker Compose operativos, GitHub Actions configurado, documentación arquitectónica del sistema |
| Sprint 2 | 27/05/2026 - 09/06/2026 | Configuración global, seguridad y gestión inicial del catálogo | US-01, US-02, US-03 | Dashboard funcional, gestión de usuarios y permisos, categorías MPTT implementadas, registro de partes y parámetros técnicos operativos |
| Sprint 3 | 10/06/2026 - 23/06/2026 | Gestión integral del inventario físico | US-04, US-05, US-06, US-07 | Ubicaciones jerárquicas, ingreso de stock, transferencias entre ubicaciones y sistema completo de trazabilidad |
| Sprint 4 | 24/06/2026 - 07/07/2026 | Gestión de proveedores y abastecimiento | US-08, US-09, US-10, US-11 | Gestión de proveedores, catálogo de partes de proveedor, órdenes de compra y recepción automatizada de mercancía |
| Sprint 5 | 08/07/2026 - 21/07/2026 | Manufactura y planificación de producción | US-12, US-13, US-14 | Listas de materiales (BOM), órdenes de fabricación y asignación de stock para producción |
| Sprint 6 | 22/07/2026 - 04/08/2026 | Producción final, ventas y automatización CI/CD | US-15, US-16, US-17, US-18, US-19, US-20 | Fabricación completada, gestión de clientes, órdenes de venta, despachos, pruebas continuas automatizadas y construcción automática de imágenes Docker |

---

## Estado de Avance

| Sprint | Estado |
|----------|----------|
| Sprint 1 | Completado |
| Sprint 2 | Completado |
| Sprint 3 | En ejecución |
| Sprint 4 | Pendiente |
| Sprint 5 | Pendiente |
| Sprint 6 | Pendiente |

---

## Roadmap Visual

```text
Mayo 2026
├── Sprint 1: Infraestructura y CI/CD
└── Sprint 2: Seguridad y Gestión de Partes

Junio 2026
├── Sprint 3: Inventario y Trazabilidad
└── Sprint 4: Compras y Proveedores

Julio 2026
├── Sprint 5: Manufactura
└── Sprint 6: Ventas y Automatización

Agosto 2026
└── Cierre y Presentación Final