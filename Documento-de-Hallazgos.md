

# Arquitectura General

La arquitectura de InvenTree está compuesta por múltiples servicios que trabajan conjuntamente.

# ***Componentes Principales***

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

# Backend

## Ubicación

src/backend/

## Tecnologías

- Python
- Django
- Django REST Framework

## Responsabilidades

El backend implementa la lógica de negocio y administra la persistencia de datos.

## Módulos identificados

### part

Gestiona componentes y productos.

### stock

Gestiona inventario y movimientos.

### company

Gestiona proveedores y fabricantes.

### build

Gestiona procesos de fabricación.

### order

Gestiona órdenes de compra y venta.

### plugin

Permite extender funcionalidades del sistema.

# Docker y Despliegue

## Objetivo

Docker permite desplegar todos los componentes de InvenTree mediante contenedores.

## Archivos relevantes

### docker-compose.yml

Define los servicios del sistema.

### Dockerfile

Construye la imagen principal de InvenTree.

## Servicios identificados

### InvenTree

Aplicación principal.

### PostgreSQL

Base de datos relacional.

### Redis

Caché y procesamiento de tareas.

# Flujo de Funcionamiento

## Gestión de Inventario

1. Registrar componente.
2. Asociar proveedor.
3. Registrar stock.
4. Crear BOM.
5. Generar orden de fabricación.
6. Consumir materiales.
7. Generar producto final.

## Flujo General

```text
Crear Parte
     ↓
Registrar Stock
     ↓
Crear BOM
     ↓
Orden de Fabricación
     ↓
Producto Final
```

- [[Hallazgos del Spike Técnico]]

