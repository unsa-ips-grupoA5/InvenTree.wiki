

# Arquitectura General

La arquitectura de InvenTree está compuesta por múltiples servicios que trabajan conjuntamente.

## Componentes Principales

- Frontend (React)
- Backend (Django)
- PostgreSQL
- Redis
- Docker

## Diagrama General

```text
Usuario
   │
   ▼
Frontend React
   │
   ▼
API REST
   │
   ▼
Backend Django
   │
 ┌─┴─┐
 ▼   ▼
Redis PostgreSQL 
```

# Página: Frontend

```markdown
# Frontend

## Ubicación

src/frontend/

## Tecnologías

- React
- TypeScript
- Vite
- Mantine UI

## Responsabilidades

El frontend proporciona la interfaz gráfica utilizada por los usuarios.

Permite:

- Gestionar inventario
- Administrar proveedores
- Gestionar órdenes
- Consultar información del sistema

## Comunicación

El frontend consume los servicios REST expuestos por el backend.

- [[Frontend]]
- [[Backend]]
- [[Docker y Despliegue]]
- [[Flujo de Funcionamiento]]
- [[Hallazgos del Spike Técnico]]