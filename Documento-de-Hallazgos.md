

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

- [[Frontend]]
- [[Backend]]
- [[Docker y Despliegue]]
- [[Flujo de Funcionamiento]]
- [[Hallazgos del Spike Técnico]]