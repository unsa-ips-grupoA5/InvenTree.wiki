

# Arquitectura General

La arquitectura de InvenTree está compuesta por múltiples servicios que trabajan conjuntamente.

## *Componentes Principales*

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

<img width="240" height="240" alt="React-icon svg" src="https://github.com/user-attachments/assets/f90d49c0-1e3b-425d-877c-aef3fda170f4" />
<img width="240" height="240" alt="Typescript_logo_2020 svg" src="https://github.com/user-attachments/assets/bd5d0486-d59f-4bde-b703-269b8c79a190" />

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

<img width="240" height="240" alt="Python-logo-notext svg" src="https://github.com/user-attachments/assets/17c231f3-b7f9-4f77-a418-abaad04d499f" />
<img width="240" height="300" alt="Django-Logo" src="https://github.com/user-attachments/assets/f17aac76-5216-4054-9207-1101c553ddc7" />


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

<img width="1067" height="771" alt="docker-icon" src="https://github.com/user-attachments/assets/d8e4d592-95f4-4877-aace-59e3d00bdc40" />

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

