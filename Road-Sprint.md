# Road Sprint del Proyecto InvenTree

## Objetivo General

Implementar una simulación completa del marco Scrum sobre el proyecto InvenTree mediante ingeniería inversa funcional, gestión de tareas en GitHub Projects y automatización CI/CD, permitiendo analizar, desplegar, validar y documentar progresivamente cada módulo del ERP.

## Cronograma de Sprints

| Sprint | Fechas | Objetivo | Historias de Usuario | Entregables |
|---------|---------|-----------|----------------------|-------------|
| Sprint 1 | 13/05/2026 - 26/05/2026 | Preparación de infraestructura, despliegue local y configuración DevOps | Infraestructura Técnica (ST-101 a ST-104) | Fork del repositorio, PostgreSQL configurado, Docker y Docker Compose operativos, GitHub Actions configurado, documentación arquitectónica del sistema |
| Sprint 2 | 27/05/2026 - 09/06/2026 | Configuración global, seguridad y gestión inicial del catálogo | US-01, US-02, US-03, US-04, US-05 | Dashboard funcional, gestión de usuarios y permisos, categorías MPTT implementadas, registro de partes y parámetros técnicos operativos |
| Sprint 3 | 10/06/2026 - 23/06/2026 | Gestión integral del inventario físico | US-06, US-07, US-08, US-09 | Ubicaciones jerárquicas, ingreso de stock, transferencias entre ubicaciones y sistema completo de trazabilidad |
| Sprint 4 | 24/06/2026 - 07/07/2026 | Gestión de proveedores y abastecimiento | US-10, US-11, US-12, US-13 | Gestión de proveedores, catálogo de partes de proveedor, órdenes de compra y recepción automatizada de mercancía |
| Sprint 5 | 08/07/2026 - 21/07/2026 | Manufactura y planificación de producción | US-14, US-15, US-16 | Listas de materiales (BOM), órdenes de fabricación y asignación de stock para producción |
| Sprint 6 | 22/07/2026 - 04/08/2026 | Producción final, ventas y automatización CI/CD | US-17, US-18, US-19, US-20, US-21, US-22 | Fabricación completada, gestión de clientes, órdenes de venta, despachos, pruebas continuas automatizadas y construcción automática de imágenes Docker |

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
```

## Resultado Esperado

Al finalizar los seis Sprints se contará con una implementación funcional de InvenTree desplegada localmente, con los módulos de inventario, compras, manufactura, ventas y trazabilidad completamente configurados y documentados. Además, el proyecto dispondrá de un flujo de Integración Continua y Entrega Continua (CI/CD) basado en GitHub Actions y Docker, permitiendo validar automáticamente la calidad del software y generar artefactos listos para despliegue.