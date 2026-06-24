# Road Sprint del Proyecto InvenTree
---
# PRODUCT BACKLOG - PROYECTO INVENTREE ERP

| ID | Historia de Usuario | Prioridad | Story Points | Sprint |
|----|---------------------|------------|---------------|---------|
| ST-101 | Como integrante del equipo, quiero realizar el fork del repositorio oficial de InvenTree para trabajar sobre una copia propia del proyecto. | Alta | 2 | Sprint 1 |
| ST-102 | Como integrante del equipo, quiero configurar PostgreSQL para que InvenTree almacene correctamente toda la información del sistema. | Alta | 3 | Sprint 1 |
| ST-103 | Como integrante del equipo, quiero desplegar InvenTree mediante Docker y Docker Compose para facilitar la instalación y ejecución del sistema. | Alta | 5 | Sprint 1 |
| ST-104 | Como integrante del equipo, quiero configurar GitHub Actions para automatizar pruebas y validaciones del proyecto. | Alta | 3 | Sprint 1 |
| US-01 | Como usuario del sistema, quiero visualizar un dashboard principal para obtener rápidamente información relevante del inventario y operaciones. | Media | 3 | Sprint 2 |
| US-02 | Como administrador, quiero gestionar roles y permisos para controlar el acceso de los usuarios a los distintos módulos del sistema. | Alta | 5 | Sprint 2 |
| US-03 | Como administrador de inventario, quiero crear una jerarquía de categorías para organizar adecuadamente las partes y componentes. | Alta | 5 | Sprint 2 |
| US-04 | Como jefe de almacén, quiero definir ubicaciones jerárquicas para representar físicamente la distribución del inventario. | Alta | 5 | Sprint 3 |
| US-05 | Como operario de almacén, quiero registrar el ingreso de stock para reflejar la disponibilidad real de productos en el sistema. | Alta | 5 | Sprint 3 |
| US-06 | Como operario de almacén, quiero transferir stock entre ubicaciones para mantener actualizado el estado físico del inventario. | Alta | 8 | Sprint 3 |
| US-07 | Como auditor, quiero consultar la trazabilidad e historial de movimientos de stock para garantizar el seguimiento de cada artículo. | Media | 3 | Sprint 3 |
| US-08 | Como encargado de compras, quiero registrar proveedores para administrar adecuadamente las fuentes de abastecimiento. | Alta | 3 | Sprint 4 |
| US-09 | Como encargado de compras, quiero asociar partes con proveedores para gestionar catálogos y precios de suministro. | Alta | 5 | Sprint 4 |
| US-10 | Como comprador, quiero generar órdenes de compra para formalizar la adquisición de materiales y productos. | Alta | 8 | Sprint 4 |
| US-11 | Como operario de almacén, quiero recibir órdenes de compra para actualizar automáticamente el inventario recibido. | Alta | 8 | Sprint 4 |
| US-12 | Como ingeniero de producción, quiero definir listas de materiales (BOM) para especificar los componentes requeridos en cada ensamblaje. | Alta | 8 | Sprint 5 |
| US-13 | Como jefe de producción, quiero crear órdenes de fabricación para planificar la construcción de productos ensamblados. | Alta | 5 | Sprint 5 |
| US-14 | Como operario de producción, quiero asignar stock a las órdenes de fabricación para reservar materiales antes del proceso productivo. | Alta | 8 | Sprint 5 |
| US-15 | Como operario de producción, quiero completar órdenes de fabricación para registrar productos terminados y consumir materiales utilizados. | Alta | 5 | Sprint 6 |
| US-16 | Como ejecutivo de ventas, quiero registrar clientes para gestionar relaciones comerciales y futuras ventas. | Media | 2 | Sprint 6 |
| US-17 | Como vendedor, quiero crear órdenes de venta para formalizar compromisos comerciales con los clientes. | Alta | 5 | Sprint 6 |
| US-18 | Como operario de logística, quiero despachar órdenes de venta para reducir inventario y registrar entregas a clientes. | Alta | 8 | Sprint 6 |
| US-19 | Como integrante del equipo DevOps, quiero ejecutar pruebas automáticas mediante GitHub Actions para validar continuamente la calidad del sistema. | Alta | 3 | Sprint 6 |
| US-20 | Como integrante del equipo DevOps, quiero generar automáticamente imágenes Docker para facilitar despliegues consistentes del sistema. | Alta | 3 | Sprint 6 |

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