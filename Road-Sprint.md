# Road Sprint del Proyecto InvenTree

## Objetivo General

Implementar una simulación completa del marco Scrum sobre el proyecto InvenTree mediante ingeniería inversa funcional, gestión de tareas en GitHub Projects y automatización CI/CD, permitiendo analizar, desplegar, validar y documentar progresivamente cada módulo del ERP.

## Cronograma de Sprints

| Sprint | Fechas | Objetivo | Historias de Usuario | Entregables |
|---------|---------|-----------|----------------------|-------------|
| Sprint 1 | 13/05/2026 - 26/05/2026 | Configurar la infraestructura base y el entorno de desarrollo | US-00: Configuración del entorno<br>US-00.1: Despliegue local del sistema | Fork del repositorio, Docker configurado, entorno funcional, pipeline CI/CD inicial |
| Sprint 2 | 27/05/2026 - 09/06/2026 | Implementar seguridad y estructura organizacional | US-01: Gestión de usuarios<br>US-02: Roles y permisos<br>US-03: Categorías de inventario | Autenticación validada, grupos de usuarios configurados, estructura MPTT documentada |
| Sprint 3 | 10/06/2026 - 23/06/2026 | Gestionar partes y stock físico | US-04: Registro de partes<br>US-05: Gestión de stock<br>US-06: Ubicaciones de almacenamiento<br>US-07: Generación de códigos QR | CRUD de partes validado, stock inicial registrado, ubicaciones configuradas y etiquetas QR generadas |
| Sprint 4 | 24/06/2026 - 07/07/2026 | Gestionar compras y proveedores | US-08: Gestión de proveedores<br>US-09: Órdenes de compra | Flujo de compras configurado, proveedores registrados y órdenes de compra validadas |
| Sprint 5 | 08/07/2026 - 21/07/2026 | Implementar manufactura y ensamblaje | US-10: Lista de materiales (BOM)<br>US-11: Órdenes de fabricación | Procesos de manufactura configurados y flujo de ensamblaje documentado |
| Sprint 6 | 22/07/2026 - 04/08/2026 | Generar reportes y cierre del proyecto | US-12: Reportes de inventario<br>US-13: Auditoría y documentación final | Reportes funcionales, documentación completa y presentación final del proyecto |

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
├── Sprint 1: Infraestructura Base
└── Sprint 2: Seguridad y Categorías

Junio 2026
├── Sprint 3: Partes y Stock
└── Sprint 4: Compras y Proveedores

Julio 2026
├── Sprint 5: Manufactura
└── Sprint 6: Reportes y Cierre

Agosto 2026
└── Entrega Final del Proyecto
```

## Resultado Esperado

Al finalizar los seis Sprints se contará con una implementación funcional de InvenTree desplegada localmente, con los módulos principales analizados, configurados y documentados, además de un flujo de trabajo Scrum completo soportado por GitHub Projects, GitHub Actions y prácticas de Integración Continua (CI/CD).