# Informe de Simulación: Implementación del Marco Scrum en el Proyecto InvenTree

Asumir la responsabilidad de un sistema ERP robusto y maduro como InvenTree representó un desafío único para nosotros como equipo de estudiantes. Al no construir el software desde cero, nuestra simulación no se basó en "escribir código nuevo a ciegas", sino en ejecutar un proceso de **ingeniería inversa funcional y operativa**. Nos pusimos en la piel del equipo oficial de desarrollo, implementando el marco de trabajo ágil Scrum para gestionar el despliegue, análisis, integración continua y auditoría del producto.

A continuación, se detalla exhaustivamente cómo llevamos este proceso de la teoría a la práctica, abarcando desde la concepción del flujo de trabajo hasta la ejecución de nuestro tercer Sprint actual.


---

## 1. Implementación de la estructura Scrum (El modelo 3-5-3)

Adaptamos el framework Scrum estrictamente a nuestro contexto estudiantil, respetando sus pilares de Transparencia, Inspección y Adaptación.

### Los 3 Roles
* **Product Owner (PO):** [Elkin Eder Brais Ramos Ochochoque]
  > Es el encargado de analizar las necesidades del sistema, definir las Historias de Usuario (HU) a partir de la interfaz de InvenTree, priorizar el Product Backlog y maximizar el valor del producto que entregamos.
* **Scrum Master (SM):** [Jaime Daniel Igreda Alvarado]
  > Facilita los eventos de Scrum, asegura que el equipo siga las prácticas ágiles, elimina nuestros bloqueos técnicos (como errores de entorno o dependencias) y administra el tablero Kanban en GitHub Projects.
* **Developers (Equipo de Desarrollo):** 
  > * Desarrollador 1: [Jhon Deyvis Cuyo Ccapa] - Frontend
  > * Desarrollador 2: [Diego Sebastian Santa Cruz Villa] - Backend
  > * Desarrollador 3: [Wilber Jesus Guerra Pilco] - Tester <br>
  > Somos los responsables de construir el Incremento. Tomamos las Historias de Usuario, las desglosamos en tareas técnicas, configuramos los entornos, escribimos los tests y aseguramos la integración continua.


### Los 3 Artefactos
1. **Product Backlog:** Nuestro listado maestro priorizado en GitHub Projects, nacido del análisis funcional de InvenTree.
2. **Sprint Backlog:** Las tareas específicas (ST-101, ST-102, etc.) comprometidas para cada iteración de dos semanas.
3. **El Incremento:** Al final de cada Sprint, nuestro "incremento" no era código nuevo, sino **entornos funcionales desplegados, pipelines CI/CD ejecutándose exitosamente y módulos del ERP completamente auditados, configurados y documentados**.

---

## 2. Artefactos 

# Product Backlog - Proyecto InvenTree ERP

| ID | Historia de Usuario | Prioridad | Criterios de Aceptación |
|----|---------------------|-----------|-------------------------|
| US-01 | Como usuario del sistema, quiero visualizar un dashboard principal para obtener rápidamente información relevante del inventario y operaciones. | Media | El sistema debe mostrar un panel inicial tras iniciar sesión. Deben visualizarse métricas de stock, órdenes de compra y fabricación. Los widgets deben permitir navegación a las vistas relacionadas. |
| US-02 | Como administrador, quiero gestionar roles y permisos para controlar el acceso de los usuarios a los distintos módulos del sistema. | Alta | Debe existir un panel de administración de usuarios y grupos. Los permisos deben ser granulares. Los usuarios sin permisos no deben visualizar ni acceder a módulos restringidos. |
| US-03 | Como administrador de inventario, quiero crear una jerarquía de categorías para organizar adecuadamente las partes y componentes. | Alta | Debe permitirse crear categorías raíz y subcategorías. Los nombres deben ser únicos dentro de su nivel. No debe permitirse eliminar categorías con dependencias asociadas. |
| US-04 | Como Ingeniero, quiero registrar nuevas partes en el sistema definiendo s datos básicos, para mantener un catálogo centralizado de todos los ítems manejados.| Alta | El formulario debe solicitar: Nombre, IPN (Internal Part Number), Descripción y Categoría. Se debe permitir marcar atributos booleanos (Es Ensamblaje, Es Componente, Es Comprable, Es Vendible). El sistema debe validar que el IPN sea único si se ha configurado la restricción globalmente. |
| US-05 |  Como Ingeniero, quiero definir parámetros técnicos específicos para cada parte, para estandarizar la información técnica sin crear campos en la base de datos por cada atributo. | Alta | Debe poder crearse "Plantillas de Parámetros". Al asignar un parámetro a una parte, se debe seleccionar la plantilla e ingresar el valor.La vista de la parte debe listar los parámetros técnicos en formato de tabla. |
| US-06 | Como jefe de almacén, quiero definir ubicaciones jerárquicas para representar físicamente la distribución del inventario. | Alta | Debe soportar estructuras jerárquicas ilimitadas. Cada ubicación debe mostrar el stock contenido. Debe permitir generar etiquetas QR. |
| US-07 | Como operario de almacén, quiero registrar el ingreso de stock para reflejar la disponibilidad real de productos en el sistema. | Alta | Debe seleccionarse una parte, cantidad y ubicación. Debe soportar números de serie o lote. El stock disponible debe actualizarse automáticamente. |
| US-08 | Como operario de almacén, quiero transferir stock entre ubicaciones para mantener actualizado el estado físico del inventario. | Alta | Debe permitir mover uno o varios ítems. Debe especificarse una ubicación destino. Debe soportar movimientos parciales de stock. |
| US-09 | Como auditor, quiero consultar la trazabilidad e historial de movimientos de stock para garantizar el seguimiento de cada artículo. | Media | Debe existir una pestaña de seguimiento. Debe registrarse fecha, usuario y acción realizada. El historial no debe poder modificarse por usuarios comunes. |
| US-10 | Como encargado de compras, quiero registrar proveedores para administrar adecuadamente las fuentes de abastecimiento. | Alta | Debe registrarse información de contacto. Debe identificarse la empresa como proveedor. Debe soportar múltiples contactos asociados. |
| US-11 | Como encargado de compras, quiero asociar partes con proveedores para gestionar catálogos y precios de suministro. | Alta | Debe relacionarse una parte con uno o varios proveedores. Debe almacenarse SKU, enlace y precios escalonados. |
| US-12 | Como comprador, quiero generar órdenes de compra para formalizar la adquisición de materiales y productos. | Alta | Debe asociarse a un proveedor. Debe permitir agregar líneas de compra. Debe calcular automáticamente el importe total y generar PDF. |
| US-13 | Como operario de almacén, quiero recibir órdenes de compra para actualizar automáticamente el inventario recibido. | Alta | Deben visualizarse las líneas pendientes de recepción. Debe permitirse recepción parcial o total. El stock debe crearse automáticamente al confirmar la recepción. |
| US-14 | Como ingeniero de producción, quiero definir listas de materiales (BOM) para especificar los componentes requeridos en cada ensamblaje. | Alta | Debe permitir agregar múltiples componentes. Debe registrar cantidades requeridas. Debe impedir referencias circulares. |
| US-15 | Como jefe de producción, quiero crear órdenes de fabricación para planificar la construcción de productos ensamblados. | Alta | Debe definirse producto, cantidad y fecha objetivo. El sistema debe verificar disponibilidad de materiales. La orden debe iniciar en estado pendiente. |
| US-16 | Como operario de producción, quiero asignar stock a las órdenes de fabricación para reservar materiales antes del proceso productivo. | Alta | Debe sugerir ubicaciones de stock disponibles. Debe reservar materiales sin retirarlos físicamente. Debe soportar lectura por código de barras. |
| US-17 | Como operario de producción, quiero completar órdenes de fabricación para registrar productos terminados y consumir materiales utilizados. | Alta | Debe permitir definir ubicación destino del producto terminado. Debe descontar componentes utilizados. Debe generar automáticamente el nuevo producto terminado en inventario. |
| US-18 | Como ejecutivo de ventas, quiero registrar clientes para gestionar relaciones comerciales y futuras ventas. | Media | Debe registrarse la empresa como cliente. Debe permitir múltiples direcciones de facturación y despacho. |
| US-19 | Como vendedor, quiero crear órdenes de venta para formalizar compromisos comerciales con los clientes. | Alta | Debe asociarse a un cliente. Debe permitir agregar productos, cantidades y precios. La orden debe iniciar en estado pendiente. |
| US-20 | Como operario de logística, quiero despachar órdenes de venta para reducir inventario y registrar entregas a clientes. | Alta | Debe soportar despachos parciales. Debe asignar stock específico al envío. Debe descontar automáticamente el inventario al despachar. |


---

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

---

## 4. Ejecución del Cronograma: Del Fork a la Actualidad

<details>
<summary><h1> SPRINT 1: Preparación de infraestructura, despliegue local y configuración DevOps </h1></summary>

## 1. Información General del Sprint
*   **Duración:** 15 días calendario (10 días laborables de desarrollo).
*   **Fecha de Inicio:** 13/04/2026  
*   **Fecha de Fin:** 26/04/2026
*   **Objetivo del Sprint:** Preparación de infraestructura, despliegue local y configuración DevOps

---

## 2. Sprint Backlog (Historias y Tareas)

A continuación se detallan los elementos comprometidos para este Sprint según el Product Backlog.

| ID Elemento | Descripción / Título | Estimación | Tamaño | Subtareas |
| :--- | :--- | :--- | :--- | :--- |
| **ST-101** | [Configuración del entorno de desarrollo local y base de datos] | 5 horas | Largo | - Clonar el repositorio del proyecto.<br>- Configurar el entorno virtual de Python (venv) e instalar las dependencias de requirements.txt<br>- Crear el archivo .env configurando las variables de acceso a PostgreSQL local<br>- Ejecutar el comando python manage.py migrate para generar el esquema de la base de datos<br>- Crear el superusuario administrador inicial (createsuperuser). |
| **ST-102** | [Configuración de Docker y Docker Compose para entornos] | 8 horas | Largo | - Crear o adaptar el Dockerfile para la imagen de backend (Django).<br>- Construir el archivo docker-compose.yml declarando los servicios: web (Django), db (PostgreSQL) y redis (Caché/Workers).<br>- Mapear los volúmenes para asegurar la persistencia de datos de PostgreSQL y los archivos estáticos/multimedia (media/, static/).<br>- Configurar el puente de red (network) entre contenedores. |
| **ST-103** | [Configuración del pipeline CI/CD en GitHub Actions] | 5 horas | Mediano | - Crear la estructura de directorios .github/workflows/.<br>- Escribir el archivo ci.yml configurando los triggers para push y pull_request hacia la rama main.<br>- Añadir los pasos (steps) para levantar un servicio de PostgreSQL efímero en la ejecución del Action.<br>- Configurar el paso de ejecución de pruebas unitarias (pytest) y verificación de estilo (flake8 / black).<br>- Configurar en los ajustes del repositorio de GitHub la regla de bloqueo de merge si el Action falla. |
| **ST-104** | [Análisis arquitectónico y documentación de API y React] | 3 horas | Pequeño | - Analizar el registro de URLs raíz del backend para identificar la versión y base de la API REST (/api/v1/...).<br>- Documentar en la Wiki del proyecto la estructura de los ModelSerializers utilizados en Django REST Framework.<br>- Identificar y documentar el punto de entrada y enrutamiento del frontend en React (react-router-dom).<br>- Generar un pequeño diagrama o lista de directrices técnicas para los desarrolladores. |

---




---

## 3. Seguimiento Diario: Daily Scrum (10 Días)

**Dinámica del Daily Scrum (08:30 AM):** Enfocamos las reuniones matutinas en reportar el progreso sobre la lectura de la documentación oficial, el aislamiento de dependencias locales, la creación del archivo de variables de entorno .env y la solución de errores de emparejamiento de puertos al levantar la base de datos PostgreSQL y Django mediante Docker.

> Vista del Backlog en GitHub Projects:
> ![Evidencia del Backlog en GitHub](https://github.com/user-attachments/assets/80a72e96-4032-4004-b3b3-78df76af5db9)
> Captura inicial que muestra las tareas de infraestructura técnica en la columna Sprint Backlog.

* **Día 1**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Planificación del Sprint y asignación de tareas en GitHub Projects.
        * ¿Qué haré hoy? Ejecutar el fork del repositorio oficial de InvenTree y configurar el acceso del equipo.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Planificación inicial de la interfaz y revisión de la estructura del proyecto clonado.
        * ¿Qué haré hoy? Apoyar en la revisión técnica de las dependencias base de Node.js en el proyecto original.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 2**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Finalizar el fork del repositorio y habilitar las ramas de trabajo para el equipo.
        * ¿Qué haré hoy? Instalar el motor de base de datos PostgreSQL local e inicializar los parámetros de conexión.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Identificar componentes base del frontend del ERP y preparar variables locales.
        * ¿Qué haré hoy? Analizar el flujo de llamadas de red del frontend hacia el entorno de desarrollo local.
        * ¿Tengo algún bloqueo? Dependiendo de que la base de datos local responda correctamente.

* **Día 3**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Configurar PostgreSQL local y validar que reciba conexiones del sistema.
        * ¿Qué haré hoy? Ejecutar las migraciones iniciales de Django para validar la estructura del esquema.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Revisar archivos de configuración de entorno del cliente web.
        * ¿Qué haré hoy? Modificar los archivos locales del frontend para apuntar a la dirección del servidor de desarrollo.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 4**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Aplicar las migraciones de base de datos y crear el superusuario administrador inicial.
        * ¿Qué haré hoy? Iniciar con el diseño del Dockerfile multi-etapa para empaquetar el backend.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Colaborar en las pruebas del panel de administración nativo de Django.
        * ¿Qué haré hoy? Analizar la containerización de la capa del frontend dentro del entorno unificado.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 5**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Validar el Dockerfile independiente para la aplicación de servidor.
        * ¿Qué haré hoy? Escribir el archivo docker-compose.yml declarando los servicios de web, db y redis.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Estructurar la configuración del servidor de desarrollo de React en ambiente local.
        * ¿Qué haré hoy? Integrar el servicio web del frontend dentro del archivo de orquestación de Docker Compose.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 6**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Configurar la persistencia de datos mediante volúmenes para PostgreSQL.
        * ¿Qué haré hoy? Probar el levantamiento del ecosistema completo con el comando docker-compose up.
        * ¿Tengo algún bloqueo? Un fallo aleatorio de sincronización en la carga inicial del contenedor de base de datos.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Vincular la red interna de contenedores para asegurar el acceso a la API del backend.
        * ¿Qué haré hoy? Validar el intercambio de peticiones HTTP entre el contenedor cliente y el servidor.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 7**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Solucionar el desfase de tiempo de espera de PostgreSQL agregando un script de verificación.
        * ¿Qué haré hoy? Crear el directorio de flujos de trabajo e iniciar el archivo para GitHub Actions.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Comprobar que el sistema es accesible de extremo a extremo en el navegador web local.
        * ¿Qué haré hoy? Diseñar las suites de pruebas básicas de integración que correrán en el flujo automatizado.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 8**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Estructurar los triggers de push y pull_request dirigidos a la rama principal en el archivo YAML.
        * ¿Qué haré hoy? Configurar un servicio efímero de base de datos relacional dentro del contenedor del runner de GitHub.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Documentar la arquitectura técnica y el mapeo de carpetas en la Wiki corporativa.
        * ¿Qué haré hoy? Agregar los comandos de ejecución de validaciones de estilo y linters en el pipeline de CI.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 9**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Acoplar los comandos de Pytest para la ejecución de pruebas unitarias automatizadas.
        * ¿Qué haré hoy? Establecer reglas estrictas de protección en el repositorio para impedir fusiones si el build falla.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Completar la adición de linters de código para asegurar estándares homogéneos.
        * ¿Qué haré hoy? Provocar un fallo intencional de sintaxis en una rama alterna para validar las restricciones del pipeline.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 10**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Verificar la efectividad del bloqueo automático ante el Pull Request con fallas de sintaxis.
        * ¿Qué haré hoy? Compilar la documentación final y liberar el incremento del Sprint de infraestructura.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Corregir el fallo provocado y certificar el paso limpio de todas las pruebas en GitHub Actions.
        * ¿Qué haré hoy? Cerrar las actividades remanentes del backlog y preparar la sesión de demostración.
        * ¿Tengo algún bloqueo? Ninguno.

> Estado Final del Tablero (Día 10):
> ![Tablero Sprint 1 - Done](https://github.com/user-attachments/assets/f043ae71-f707-474f-b524-3b5a2061690a)
> Captura que muestra las tareas ST-101, ST-102, ST-103 y ST-104 en la columna Done.

---

## 4. Sprint Review (Revisión del Sprint)

La reunión de Sprint Review se llevó a cabo al finalizar la iteración para evaluar el incremento del producto frente al Objetivo del Sprint y demostrar los entregables técnicos a los interesados.

### Logros y Entregables Demostrados
* **Entorno de Desarrollo Funcional:** Se realizó el despliegue local exitoso de InvenTree conectando Django con PostgreSQL, asegurando que todos los desarrolladores compartan el mismo esquema base de la base de datos tras las migraciones.
* **Contenerización Completa:** Se demostró el encendido de los servicios locales mediante Docker Compose (Backend, Base de Datos y Redis), mitigando el problema clásico de *"en mi máquina no funciona"*.
* **Automatización CI/CD:** Se presentó el correcto funcionamiento del pipeline de GitHub Actions, el cual intercepta los Pull Requests, ejecuta la suite de pruebas automatizadas y bloquea código defectuoso antes de mezclarse con la rama principal.
* **Base de Conocimiento:** Se consolidó la arquitectura inicial del ERP en la Wiki de GitHub, proporcionando claridad sobre el enrutamiento en React y los Serializers en Django.

### Estado de los Elementos del Backlog

| ID Elemento | Título de la Tarea | Estado Scrum | Resultado de la Revisión |
| :--- | :--- | :--- | :--- |
| **ST-101** | Configuración del entorno local y base de datos | **Done** | **Aceptado:** Cumple con el DoD y la base de datos está operativa. |
| **ST-102** | Configuración de Docker y Docker Compose | **Done** | **Aceptado:** Los contenedores se levantan y persisten datos correctamente. |
| **ST-103** | Configuración del pipeline CI/CD | **Done** | **Aceptado:** Los linters y pruebas bloquean/permiten merges en GitHub. |
| **ST-104** | Análisis arquitectónico y documentación | **Done** | **Aceptado:** Documentación aprobada y disponible en la Wiki. |

* **Métricas de Cumplimiento:** 100% de las tareas técnicas planificadas fueron completadas con éxito, alcanzando plenamente el **Objetivo del Sprint**.

---

## 5. Sprint Retrospective (Retrospectiva del Sprint)

El equipo de desarrollo se reunió para analizar la dinámica de trabajo interna, las herramientas de infraestructura implementadas y definir acciones concretas de mejora para el Sprint 2.

### 🟢 ¿Qué salió bien durante el Sprint?
* **Alta Disponibilidad de Infraestructura:** Configurar Docker y el pipeline de CI/CD desde el primer día redujo drásticamente el tiempo de integración de código de los miembros del equipo.
* **Estandarización del Formato de Issues:** El uso de plantillas atómicas con tareas técnicas explícitas en GitHub facilitó la asignación de responsabilidades y el seguimiento diario.
* **Compromiso Cohesivo:** Excelente comunicación y apoyo cruzado entre el equipo de Backend y Frontend para acordar los estándares de la arquitectura de InvenTree.

### 🔴 ¿Qué problemas surgieron y qué no salió tan bien?
* **Curva de Aprendizaje con Docker/Django MPTT:** Algunos desarrolladores experimentaron contratiempos menores instalando dependencias nativas del sistema operativo antes de transicionar por completo a los contenedores Docker.
* **Subestimación del Tiempo en Redes de Docker:** La configuración inicial de los puentes de red y volúmenes persistentes en Docker Compose tomó un par de horas más de lo proyectado originalmente.

### Plan de Acción / Compromisos de Mejora para el Próximo Sprint

| Categoría | Acción / Compromiso Específico | Responsable | Seguimiento |
| :--- | :--- | :--- | :--- |
| **Técnico** | Migrar todo el flujo de ejecución local obligatoriamente a los contenedores Docker para evitar discrepancias de versiones de Python entre sistemas operativos. | Todo el Equipo | Daily Scrum |
| **Proceso** | Integrar alertas automáticas de GitHub en el canal de comunicación del equipo (Slack/Discord) para agilizar las revisiones de código de las Pull Requests pendientes. | Scrum Master / DevOps | Sprint 2 |
| **Estimación** | Añadir un margen de contingencia técnica (+1 o 2 horas) al estimar tareas complejas que involucren configuraciones de red, seguridad o permisos relacionales. | Equipo de Desarrollo | Sprint Planning 2 |

---

</details>

<details>
<summary><h1> SPRINT 2: Configuración global, seguridad y gestión inicial del catálogo </h1></summary>

## 1. Información General del Sprint
* Duración: 14 días calendario (10 días laborables de desarrollo).
* Fecha de Inicio: 27/05/2026
* Fecha de Fin: 09/06/2026
* Objetivo del Sprint: Despliegue de los módulos esenciales de seguridad, dashboard corporativo y la taxonomía base de productos.

---

## 2. Sprint Backlog (Historias y Tareas)

| ID Elemento | Descripción / Título | Estimación | Tamaño | Subtareas |
| :--- | :--- | :--- | :--- | :--- |
| **ST-201** | [Implementación de inicio de sesión y gestión de tokens] | 4 horas |  Mediano  | - Configurar las clases de autenticación nativas (Token Authentication o JWT) en Django REST Framework (settings.py).<br>- Exponer el endpoint público de login (/api/auth/login/) para recibir credenciales y devolver el token.<br>- Desarrollar en React el contexto de autenticación (AuthContext) que almacene el token recibido en LocalStorage/SessionStorage.<br>- Configurar el interceptor HTTP en el frontend (ej: Axios) para adjuntar automáticamente el header Authorization: Bearer <token> en cada petición. |
| **ST-202** | [Configuración de roles y validación de permisos granulares] | 8 horas |  Largo  | - Crear un script o migración de datos (data migration) que genere los grupos de usuario base (Administrador, Compras, Producción).<br>- Aplicar permisos a nivel de modelo de Django (Ver, Añadir, Modificar, Eliminar) para cada grupo.<br>- Configurar los ViewSets de la API utilizando DjangoModelPermissions para forzar la validación.<br>- En el frontend, implementar renderizado condicional en la barra de navegación para ocultar enlaces a los que el usuario logueado no tiene acceso. |
| **ST-203** | [Desarrollo y optimización de widgets para el Dashboard] | 5 horas |  Mediano  | - Crear una vista de API específica para el dashboard que recupere métricas (usando métodos como Count() o aggregate() de Django ORM).<br>- Optimizar la consulta agregando caché (@method_decorator(cache_page)) si los cálculos de agregación resultan pesados.<br>- Maquetar la interfaz del dashboard en React utilizando tarjetas (Cards) estilizadas para mostrar los números retornados por la API.<br>- Añadir redirección (Links de react-router-dom) en cada widget para navegar a las listas detalladas. |
| **ST-204** | [Implementación de modelo jerárquico (MPTT) para Categorías] | 8 horas |  Largo | - Instalar e integrar la librería django-mptt.<br>- Crear el modelo PartCategory heredando de MPTTModel, configurando el campo parent como ForeignKey a sí mismo (recursivo).<br>- Definir el comportamiento en cascada estricto (utilizando ProtectedError) para impedir borrado de categorías con subcategorías activas.<br>- Crear un serializador recursivo en DRF que permita devolver la estructura de árbol completa o los descendientes de un nodo en una sola petición.<br>- Implementar el componente visual de árbol (Tree View interactivo expandible) en la interfaz gráfica. |





---

## 3. Seguimiento Diario: Daily Scrum (10 Días)

**Dinámica del Daily Scrum (08:30 AM):** Enfocamos las reuniones matutinas en el flujo seguro de tokens de inicio de sesión, la interceptación backend de rutas prohibidas y el desarrollo del árbol recursivo MPTT para evitar la degradación del rendimiento de la base de datos al renderizar categorías.

> Vista del Backlog en GitHub Projects:
> ![Evidencia del Backlog en GitHub](https://github.com/user-attachments/assets/7643626d-d0e3-4905-b4f2-a5ede502ddf9)
> Captura que muestra las historias US-01, US-02 y US-03 asignadas a la columna de progreso actual.

* **Día 1**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Planificación del Sprint 2 y análisis de dependencias del modelo de autenticación.
        * ¿Qué haré hoy? Implementar el endpoint REST de autenticación y la emisión de tokens de seguridad en Django.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Modelado preliminar de la pantalla de Login y estructura de componentes reutilizables.
        * ¿Qué haré hoy? Desarrollar el formulario de inicio de sesión capturando credenciales del usuario.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 2**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Configurar la validación de credenciales en el servidor y el retorno de errores 401.
        * ¿Qué haré hoy? Extender el sistema de grupos de Django para soportar roles granulares de acceso.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Conectar la interfaz de Login con la API y resguardar los tokens en el almacenamiento de sesión.
        * ¿Qué haré hoy? Configurar un interceptor HTTP global para inyectar automáticamente las cabeceras de autorización.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 3**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Crear un script de migración para inyectar los roles predeterminados en la base de datos.
        * ¿Qué haré hoy? Programar los decoradores de control de acceso en las clases de vista de Django REST Framework.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Acoplar guards en las rutas del navegador para impedir accesos anónimos.
        * ¿Qué haré hoy? Desarrollar la lógica de renderizado condicional en la barra de navegación según permisos de usuario.
        * ¿Tengo algún bloqueo? Dependiendo de los endpoints de consulta de privilegios del usuario activo.

* **Día 4**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Culminar las validaciones del backend para denegar peticiones no autorizadas con código 403.
        * ¿Qué haré hoy? Diseñar un endpoint unificado que consolide las métricas globales para la pantalla principal.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Ocultar componentes visuales y botones del menú lateral según el perfil decodificado.
        * ¿Qué haré hoy? Maquetar el layout principal del dashboard utilizando cuadrículas dinámicas responsivas.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 5**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Agrupar consultas utilizando funciones de agregación del ORM para el resumen analítico.
        * ¿Qué haré hoy? Implementar mecanismos de caché en el controlador del dashboard para optimizar tiempos de respuesta.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Crear componentes visuales individuales en forma de tarjetas para el despliegue de indicadores.
        * ¿Qué haré hoy? Enlazar los componentes de tarjetas con las variables devueltas por el endpoint analítico.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 6**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Probar los tiempos de respuesta del caché, manteniéndolos por debajo de los límites estipulados.
        * ¿Qué haré hoy? Habilitar los parámetros de navegación cruzada en la respuesta JSON para guiar al frontend.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Renderizar la información real de stock, órdenes y manufactura en los widgets del dashboard.
        * ¿Qué haré hoy? Añadir rutas de redirección dinámica al hacer clic sobre los widgets analíticos.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 7**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Finalizar las pruebas globales sobre las historias US-01 y US-02.
        * ¿Qué haré hoy? Incorporar la biblioteca django-mptt en el backend para gestionar el árbol jerárquico de categorías.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Validar el comportamiento responsivo del dashboard en resoluciones de pantalla reducidas.
        * ¿Qué haré hoy? Estructurar la arquitectura visual para la gestión de taxonomías en el panel de inventario.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 8**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Definir el modelo PartCategory heredando de MPTTModel y configurando claves foráneas recursivas.
        * ¿Qué haré hoy? Programar los validadores de borrado condicional para rechazar eliminaciones de nodos con subcategorías activas.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Maquetar el formulario de creación de categorías incluyendo el selector de nodo raíz o padre.
        * ¿Qué haré hoy? Diseñar el componente visual interactivo de árbol expandible para desplegar la jerarquía.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 9**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Escribir el serializador recursivo en el backend para empaquetar toda la jerarquía en una sola llamada.
        * ¿Qué haré hoy? Configurar las restricciones de unicidad de nombre de categoría acotados al mismo nivel del árbol.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Conectar la interfaz de árbol con los datos jerárquicos suministrados por la API.
        * ¿Qué haré hoy? Programar las acciones de colapsar y expandir elementos de forma dinámica en la interfaz de usuario.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 10**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Validar que los errores de restricción ProtectedError lancen códigos legibles al cliente.
        * ¿Qué haré hoy? Ejecutar un barrido integral de pruebas de integración y documentar el incremento.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Probar el flujo de bloqueo visual al intentar eliminar nodos padre que posean dependencias activas.
        * ¿Qué haré hoy? Consolidar el código funcional en el repositorio principal y dar por cerrado el alcance del sprint.
        * ¿Tengo algún bloqueo? Ninguno.

> Estado Final del Tablero (Día 10):
> ![Tablero Sprint 2 - Done](https://github.com/user-attachments/assets/798a3772-0062-4798-a046-e263dafbeee9)
> Captura que muestra las historias de usuario de seguridad y categorías en la columna Done.

---

## 4. Sprint Review (Revisión del Sprint)

La reunión de Sprint Review se llevó a cabo al finalizar la iteración para evaluar los avances frente al Objetivo del Sprint, enfocándose en la capa de seguridad, la visualización de datos y el pilar taxonómico del sistema.

### Logros y Entregables Demostrados
* **Seguridad y Persistencia de Sesión:** Se validó el flujo completo de inicio de sesión seguro en el cliente React. El token se almacena en el almacenamiento local y se adjunta de forma automática en todas las cabeceras HTTP mediante interceptores de Axios.
* **Control de Acceso Granular:** Se demostró el aislamiento de perfiles mediante la creación de grupos (Administrador, Compras, Producción). La interfaz reacciona ocultando dinámicamente secciones del menú según los permisos asignados por Django.
* **Métricas Operativas en Dashboard:** Se presentó el Dashboard inicial en React con tarjetas informativas interactivas que consumen endpoints optimizados mediante agregaciones del ORM y almacenamiento en caché.
* **Taxonomía Jerárquica del Catálogo:** Se expuso de forma interactiva la estructura jerárquica infinita de categorías de partes a través de un árbol visual (TreeView), impidiendo con éxito eliminaciones accidentales gracias a las restricciones `ProtectedError`.

### Estado de los Elementos del Backlog

| ID Elemento | Título de la Tarea | Estado Scrum | Resultado de la Revisión |
| :--- | :--- | :--- | :--- |
| **ST-201** | Implementación de inicio de sesión y gestión de tokens | **Done** | **Aceptado:** Autenticación fluida y tokenización de endpoints completada. |
| **ST-202** | Configuración de roles y validación de permisos granulares | **Done** | **Aceptado:** Los permisos del backend bloquean llamadas API y controlan la UI. |
| **ST-203** | Desarrollo y optimización de widgets para el Dashboard | **Done** | **Aceptado:** Componentes UI maquetados y optimizados con caché. |
| **ST-204** | Implementación de modelo jerárquico (MPTT) para Categorías | **Done** | **Aceptado:** Estructura en árbol funcional y serialización recursiva validada. |

* **Métricas de Cumplimiento:** 100% de las tareas planificadas fueron completadas con éxito, consolidando las bases de seguridad e inventario antes de iniciar el procesamiento físico de partes en el Sprint 3.

---

## 5. Sprint Retrospective (Retrospectiva del Sprint)

El equipo de desarrollo analizó la velocidad de entrega, los contratiempos con la lógica de árboles recursivos y la sincronización de la seguridad entre el backend y frontend.

### 🟢 ¿Qué salió bien durante el Sprint?
* **Robustez en los Permisos:** El uso de las directivas nativas de `DjangoModelPermissions` agilizó la lógica de control de accesos en la API sin necesidad de escribir código personalizado repetitivo.
* **Sincronización API-UI:** Los interceptores automatizados de Axios evitaron tener que gestionar manualmente las cabeceras en cada componente, reduciendo errores en el código del frontend.
* **Estructura del Código:** El desacoplamiento de los widgets del Dashboard permitió trabajar de forma paralela en la interfaz mientras se afinaban las consultas ORM.

### 🔴 ¿Qué problemas surgieron y qué no salió tan bien?
* **Complejidad con Serializadores Recursivos:** La serialización del árbol MPTT en Django REST Framework generó un cuello de botella de diseño que requirió pruebas exhaustivas para evitar consultas circulares.
* **Pruebas de Roles Manuales:** Validar visualmente el comportamiento de la UI para tres roles diferentes de forma simultánea consumió más tiempo del planificado en la fase de control de calidad.

### Plan de Acción / Compromisos de Mejora para el Próximo Sprint

| Categoría | Acción / Compromiso Específico | Responsable | Seguimiento |
| :--- | :--- | :--- | :--- |
| **Técnico** | Utilizar fixtures o scripts automáticos de inicialización de base de datos para simular usuarios de prueba con diferentes roles rápidamente. | Backend / QA | Sprint 3 |
| **Proceso** | Diseñar la estructura de los endpoints anidados con antelación a fin de agilizar las tareas que utilicen datos con relaciones de herencia o árboles (como en el caso de las Ubicaciones). | Arquitecto / Frontend | Sprint Planning 3 |
| **Calidad** | Implementar pruebas unitarias básicas para los serializadores recursivos antes de conectarlos a la capa visual del cliente. | Equipo Backend | Sprint 3 |

---


</details>



<details>
<summary><h1> SPRINT 3: Gestión integral del inventario físico </h1></summary>

## 1. Información General del Sprint
* Duración: 15 días calendario (10 días laborables de desarrollo).
* Fecha de Inicio: 10/06/2026
* Fecha de Fin: 23/06/2026
* Objetivo del Sprint: Habilitar el catálogo de artículos, definición de parámetros técnicos, mapeo geográfico de almacenes y transacciones de control físico básico.

---

## 2. Sprint Backlog (Historias y Tareas)

A continuación se detallan los elementos comprometidos para este Sprint según el Product Backlog.

| ID Elemento | Descripción / Título | Estimación | Tamaño | Subtareas |
| :--- | :--- | :--- | :--- | :--- |
| **ST-301** | Implementación de Modelo, Serializador y Formulario de Registro de Partes | 10 horas | Extra Grande | - Crear el modelo Part en la base de datos de Django junto con su ModelSerializer en la API de DRF.<br>- Incorporar los campos requeridos en el formulario: Nombre, IPN (Internal Part Number), Descripción y Categoría.<br>- Agregar los atributos booleanos del modelo: Es Ensamblaje, Es Componente, Es Comprable y Es Vendible.<br>- Implementar la lógica de validación condicional en el serializador para rechazar IPNs duplicados si la restricción global está activa.<br>- Desarrollar la lógica de backend para la subida y redimensionado automático de las imágenes cargadas de la parte.<br>- Diseñar el componente en React para la vista de detalle de la Parte estructurado a través de pestañas: Parámetros, Stock, BOM y Proveedores. |
| **ST-302** | Configuración de Plantillas y Gestión de Parámetros Técnicos de Partes | 6 horas | Mediano | - Definir los modelos relacionales PartParameterTemplate y PartParameter para estructurar el esquema dinámico de clave-valor.<br>- Desarrollar una API anidada en DRF para dar soporte a la consulta y registro de parámetros técnicos directamente bajo la URL de detalle de la parte.<br>- Implementar los filtros de búsqueda avanzada en el backend de la lista de partes basados en los parámetros técnicos asignados.<br>- Adaptar la interfaz del frontend para desplegar los parámetros asignados a la parte en formato de tabla dentro de su pestaña dedicada. |
| **ST-303** | Estructuración del Árbol de Ubicaciones (Stock Locations) y Generación de QR | 8 horas | Grande | - Desarrollar el modelo StockLocation en Django heredando directamente de la clase MPTTModel.<br>- Implementar métodos o propiedades recursivas en el modelo para calcular dinámicamente cuántos ítems físicos se contienen desde una ubicación raíz hacia abajo.<br>- Integrar una librería de renderizado gráfico en el backend para generar un archivo PDF que contenga el código QR o de barras de la localización física.<br>- Diseñar y estructurar la vista de interfaz en React para mostrar el árbol navegable e interactivo (expandir/colapsar) de las localizaciones. |
| **ST-304** | Registro e Ingreso de Nuevo Stock (Stock Items) | 8 horas | Grande | - Definir el modelo StockItem configurando las claves foráneas obligatorias hacia Part y StockLocation.<br>- Incorporar campos opcionales para control avanzado de almacén: número de serie (serial_number) o número de lote (batch_number).<br>- Programar validadores y reglas lógicas en el modelo backend para impedir de forma estricta el registro de cantidades negativas o menores a cero.<br>- Desarrollar el endpoint específico en el API para la recepción manual de stock independiente de los flujos de órdenes de compra.<br>- Configurar la lógica transaccional para que el conteo consolidado disponible en la cabecera de la Parte se incremente de manera automática tras un registro exitoso. |


---

## 3. Seguimiento Diario: Daily Scrum (10 Días)

**Dinámica del Daily Scrum (08:30 AM):** Monitoreamos el modelado del StockItem frente a la definición abstracta de Partes, la automatización del renderizado de imágenes, la inmutabilidad de los registros de auditoría mediante Django Signals y la segregación atómica al ejecutar movimientos fragmentados de piezas.

> Vista del Backlog en GitHub Projects:
> ![Evidencia del Backlog en GitHub](https://github.com/user-attachments/assets/91daa3b3-4902-4dd7-b822-e1602aa8f0b7)
> Captura que muestra el conjunto de historias vinculadas a la gestión física de existencias en el backlog activo.

* **Día 1**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Planificación del Sprint 3 y definición de los esquemas relacionales para el inventario físico.
        * ¿Qué haré hoy? Diseñar el modelo jerárquico StockLocation extendiendo la estructura MPTT aplicada previamente.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Definición de interfaces para el control geográfico de ubicaciones del almacén.
        * ¿Qué haré hoy? Estructurar la vista de árbol de almacenes permitiendo anidar pasillos, estantes y contenedores.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 2**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Culminar el modelo de localizaciones e incorporar un motor backend para la exportación de etiquetas QR.
        * ¿Qué haré hoy? Programar los métodos ORM recursivos para consolidar las sumas de existencias alojadas en subniveles.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Conectar la vista jerárquica de ubicaciones con los endpoints del servidor.
        * ¿Qué haré hoy? Integrar botones de descarga para la obtención directa de archivos PDF con códigos QR generados.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 3**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Afinar la respuesta de generación de archivos de etiquetas QR sin impactar la memoria del servidor.
        * ¿Qué haré hoy? Desarrollar el modelo principal de almacenamiento StockItem vinculado a Partes y Ubicaciones.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Validar las llamadas de impresión de etiquetas QR en el navegador.
        * ¿Qué haré hoy? Diseñar el formulario de ingreso de stock permitiendo asociar partes, volúmenes y destinos físicos.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 4**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Escribir restricciones a nivel de base de datos para impedir bajo cualquier circunstancia cantidades menores a cero.
        * ¿Qué haré hoy? Incorporar soporte técnico para campos opcionales inyectables como números de serie o de lote.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Incorporar validaciones del lado del cliente para bloquear la digitación de valores de cantidad negativos.
        * ¿Qué haré hoy? Adaptar el formulario para habilitar dinámicamente inputs de series si el artículo lo demanda.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 5**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Asegurar los métodos transaccionales para que el contador global de partes varíe de forma consistente.
        * ¿Qué haré hoy? Construir la API atómica encargada de las reubicaciones y transferencias de artículos entre almacenes.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Validar la inserción manual de registros sencillos de existencias desde la pantalla de almacén.
        * ¿Qué haré hoy? Maquetar el componente modal destinado al movimiento de mercancías e insumos.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 6**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Programar el algoritmo de segregación de existencias para transferencias parciales creando nuevas instancias si se requiere.
        * ¿Qué haré hoy? Consolidar las fusiones de lotes homólogos cuando coinciden en un mismo destino físico.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Conectar los selectores de origen y destino en el modal de movimientos del inventario.
        * ¿Qué haré hoy? Vincular la interfaz para soportar la especificación de reubicaciones de forma fraccionada.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 7**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Garantizar la seguridad transaccional usando bloques transaction.atomic para blindar operaciones incompletas.
        * ¿Qué haré hoy? Modelar la entidad inmutable StockItemTracking para el resguardo permanente de auditorías.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Implementar alertas informativas cuando se completa satisfactoriamente una reubicación masiva.
        * ¿What haré hoy? Maquetar una línea de tiempo o sección de auditoría interna dentro de la ficha de existencias.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 8**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Estructurar señales post_save y pre_save de Django para interceptar escrituras físicas del inventario.
        * ¿Qué haré hoy? Forzar que las señales extraigan de forma automatizada el usuario, la estampa de tiempo y la acción ejecutada.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Conectar la tabla histórica de auditoría con los endpoints de solo lectura provistos.
        * ¿Qué haré hoy? Bloquear accesos visuales de edición o borrado de bitácoras basándose en privilegios del token.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 9**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Restringir a nivel de enrutador que ningún método HTTP PUT, POST o DELETE altere la bitácora inmutable.
        * ¿Qué haré hoy? Iniciar pruebas globales cruzadas recreando fallas de comunicación a mitad de transferencias.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Validar el correcto ordenamiento cronológico de las acciones del log de trazabilidad.
        * ¿Qué haré hoy? Probar la persistencia de datos visuales ante caídas simuladas de conexión del servidor.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 10**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Certificar que las operaciones interrumpidas ejecuten un rollback completo sin corromper índices físicos.
        * ¿Qué haré hoy? Unificar los entregables en la rama principal y consolidar la documentación del sprint.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Verificar la actualización en tiempo real de las existencias visibles en las vistas de árbol.
        * ¿Qué haré hoy? Apoyar en el cierre general y participar en el aseguramiento de la calidad del incremento de software.
        * ¿Tengo algún bloqueo? Ninguno.

> Estado Final del Tablero (Día 10):
> ![Tablero Sprint 3 - Done](https://github.com/user-attachments/assets/2ab398b5-52e4-4276-81dc-e8a2a8c9f61a)
> Captura que exhibe las historias de ubicaciones, ingresos, movimientos y trazabilidad en estado Done.

---

## 4. Sprint Review (Revisión del Sprint)

La reunión de Sprint Review se llevó a cabo al finalizar la iteración para evaluar los avances frente al Objetivo del Sprint, centrándose en la habilitación del catálogo maestro, la especificación de atributos dinámicos, el mapeo de almacenes y el control de inventario físico.

### Logros y Entregables Demostrados
* **Catálogo Maestro Informatizado:** Se validó el funcionamiento del CRUD de Partes, demostrando que el sistema procesa correctamente las banderas operativas y realiza el redimensionamiento automático de imágenes en el servidor.
* **Flexibilidad en Fichas Técnicas:** Se expuso el sistema dinámico de clave-valor para parámetros, permitiendo añadir especificaciones personalizadas a las piezas y realizar búsquedas filtradas complejas sin alterar la base de datos.
* **Control de Almacén Geográfico y QR:** Se mostró el árbol de ubicaciones recursivo (MPTT) en la UI y se validó la descarga asíncrona de documentos PDF con códigos QR únicos listos para etiquetado físico.
* **Trazabilidad y Lógica Transaccional:** Se comprobó el ingreso manual de `StockItems` con soporte para lotes y números de serie, verificando que los validadores bloquean cantidades negativas y recalculan instantáneamente los saldos globales de la parte afectada.

### Estado de los Elementos del Backlog

| ID Elemento | Título de la Tarea | Estado Scrum | Resultado de la Revisión |
| :--- | :--- | :--- | :--- |
| **ST-301** | Implementación de Modelo, Serializador y Formulario de Registro de Partes | **Done** | **Aceptado:** CRUD completo y vista por pestañas en React totalmente operativa. |
| **ST-302** | Configuración de Plantillas y Gestión de Parámetros Técnicos de Partes | **Done** | **Aceptado:** API anidada funcional y esquema de parámetros dinámicos validado. |
| **ST-303** | Estructuración del Árbol de Ubicaciones (Stock Locations) y Generación de QR | **Done** | **Aceptado:** Navegación en árbol fluida y generación correcta de PDFs con QR. |
| **ST-304** | Registro e Ingreso de Nuevo Stock (Stock Items) | **Done** | **Aceptado:** Backend transaccional bloquea inconsistencias y actualiza los totales. |

* **Métricas de Cumplimiento:** 100% de los elementos del Sprint Backlog fueron completados y validados con éxito. El **Objetivo del Sprint** se ha alcanzado plenamente, dejando el núcleo del control de existencias físicas listo para producción.

---

## 5. Sprint Retrospective (Retrospectiva del Sprint)

El equipo de desarrollo se reunió para inspeccionar los procesos internos de trabajo, analizar la gestión de datos binarios (imágenes/PDFs) y plantear mejoras continuas para el flujo de desarrollo del proyecto.

### 🟢 ¿Qué salió bien durante el Sprint?
* **Paralelismo Eficiente:** Diseñar con antelación el contrato de la API anidada para parámetros permitió que Frontend y Backend avanzaran en paralelo sin bloquearse mutuamente.
* **Modularidad del Frontend:** La maquetación de la vista de detalles de partes utilizando una arquitectura basada en pestañas independientes facilitó la organización y legibilidad del código en React.
* **Calidad del Incremento:** La inclusión de validadores estrictos en el backend previno la inyección de datos corruptos (como stocks negativos) directamente desde las pruebas iniciales.

### 🔴 ¿Qué problemas surgieron y qué no salió tan bien?
* **Procesamiento de Archivos e Imágenes:** Configurar correctamente el almacenamiento de medios (`MEDIA_ROOT`) en los entornos contenerizados de Docker generó problemas temporales de permisos de escritura que retrasaron la tarea ST-301.
* **Rendimiento en Consultas Recursivas:** El cálculo en tiempo real de los saldos consolidados a través del árbol de ubicaciones MPTT mostró una ligera degradación del rendimiento al simular un gran volumen de datos, requiriendo optimización de queries.

### Plan de Acción / Compromisos de Mejora para el Próximo Sprint

| Categoría | Acción / Compromiso Específico | Responsable | Seguimiento |
| :--- | :--- | :--- | :--- |
| **Técnico** | Estandarizar la configuración de volúmenes compartidos en Docker Compose para cualquier módulo futuro que involucre carga de archivos persistentes. | DevOps / Backend | Sprint 4 |
| **Calidad** | Implementar pruebas de integración automatizadas para simular transacciones de inventario concurrentes y asegurar la atomicidad de la base de datos. | Equipo QA | Sprint 4 |
| **Optimización** | Aplicar técnicas de selección dirigida (`select_related` y `prefetch_related`) en el ORM de Django para acelerar las consultas jerárquicas complejas. | Equipo Backend | Daily Scrum |

---

</details>

<details>
<summary><h1> SPRINT 4: Gestión de proveedores y abastecimiento </h1></summary>

## 1. Información General del Sprint
* Duración: 15 días calendario (10 días laborables de desarrollo).
* Fecha de Inicio: 24/06/2026
* Fecha de Fin: 07/07/2026
* Objetivo del Sprint: Integrar el ecosistema de compras, enlazando el catálogo con proveedores externos, control de cotizaciones escalonadas y recepción masiva en almacén.

---

## 2. Sprint Backlog (Historias y Tareas)

A continuación se detallan los elementos comprometidos para este Sprint según el Product Backlog.

| ID Elemento | Descripción / Título | Estimación | Tamaño | Subtareas |
| :--- | :--- | :--- | :--- | :--- |
| **ST-401** | Desarrollo de transacciones atómicas para transferencias y divisiones de stock | 10 horas | Extra Grande | - Implementar el endpoint POST /api/stock/transfer/ estructurado para recibir un listado de IDs de StockItems y una ubicación destino.<br>- Programar validaciones en el backend para verificar que la cantidad solicitada a mover sea menor o igual a la cantidad disponible en el registro original.<br>- Aplicar el decorador @transaction.atomic de Django para envolver el flujo crítico de transferencia.<br>- Desarrollar la lógica de división (Split): si el movimiento es parcial, restar la cantidad del StockItem original y crear una nueva instancia en el destino.<br>- Incorporar la lógica de fusión automática: si en la ubicación destino ya existe un lote idéntico (misma Parte y mismo número de lote), consolidar las cantidades en un único registro. |
| **ST-402** | Modal de Transferencias e Interfaz de Movimientos de Stock en Lote | 6 horas | Mediano | - Habilitar columnas con casillas de selección (Checkboxes) en la tabla principal de visualización de StockItems en React.<br>- Diseñar el componente de interfaz Modal para transferencias, el cual debe incluir un buscador dinámico de ubicaciones físicas destino y un selector de cantidad.<br>- Vincular el estado del formulario para que detecte si el movimiento de un ítem es total o parcial, modificando dinámicamente los campos de entrada de datos.<br>- Conectar el envío del formulario con el endpoint transaccional del backend mediante Axios u otro cliente HTTP del proyecto. |
| **ST-403** | Implementación de Señales (Signals) para Automatizar el Historial de Movimientos | 8 horas | Grande | - Definir el modelo StockItemTracking con campos estrictos de solo lectura: Fecha, Usuario (Foreign Key), Acción (Ingreso, Movimiento, Ajuste, Retiro) y Notas.<br>- Implementar un receptor de señal (post_save) vinculado al modelo StockItem para detectar automáticamente cambios en las columnas de cantidad o localización.<br>- Asegurar que el método de la señal extraiga el contexto del usuario actual que realiza la petición HTTP para asociarlo correctamente al log.<br>- Crear una vista de API (ReadOnlyModelViewSet) para servir el historial filtrado por el ID del ítem de stock en la ruta /api/stock/<id>/tracking/.<br>- Maquetar la pestaña "Tracking" dentro de la vista detallada del componente de inventario en el frontend para renderizar la tabla cronológica de movimientos. |
| **ST-404** | Desarrollo del Módulo de Empresas (CRUD de Proveedores y Contactos) | 6 horas | Mediano | - Crear el modelo unificado Company en Django con atributos para Nombre, Descripción, Sitio Web, Teléfono, Email y un flag booleano crucial is_supplier.<br>- Desarrollar el modelo secundario Contact ligado mediante una llave foránea de uno a muchos (Many-to-One) hacia el modelo Company.<br>- Configurar los endpoints CRUD tradicionales en el backend y habilitar filtros para la discriminación exclusiva de registros marcados como proveedores.<br>- Desarrollar los formularios dinámicos en React para permitir el registro de datos básicos de la empresa y la adición en línea de múltiples personas de contacto.<br>- Maquetar tarjetas informativas de resumen estadístico dentro de la cabecera del perfil del proveedor (ej. Órdenes abiertas de compra). |
| **ST-405** | Vinculación de Partes Internas con SKUs y Estructura de Precios de Proveedores | 8 horas | Grande | - Definir el modelo intermedio SupplierPart para acoplar un registro de Part con un registro de Company (Proveedor), añadiendo campos de SKU, descripción externa y enlace web.<br>- Crear el modelo dependiente SupplierPriceBreak para almacenar los quiebres de precio escalonados (campos: Cantidad Mínima y Precio Unitario).<br>- Programar lógica de ordenamiento en el backend para asegurar que las consultas de precios siempre retornen las filas ordenadas de menor a mayor cantidad.<br>- Diseñar y estructurar un componente en el frontend tipo "Tabla Comparativa de Abastecimiento" ubicado dentro de la pestaña de proveedores en el detalle de la Parte. |

---

## 3. Seguimiento Diario: Daily Scrum (10 Días)

**Dinámica del Daily Scrum (08:30 AM):** Conducimos las revisiones sobre el uso del modelo unificado de compañías, el cálculo algorítmico de costos basados en volumen (Price Breaks), el ciclo de vida rígido de los documentos de adquisición y la automatización del alta de ítems de stock al confirmar recepciones de mercadería.

> Vista del Backlog en GitHub Projects:
> ![Evidencia del Backlog en GitHub](https://github.com/user-attachments/assets/500d74b9-232d-4fd1-9642-235922026c9d)
> Captura real del estado inicial que refleja la asignación formal de las historias del módulo comercial en la planeación del sprint.


* **Día 1**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Planificación del Sprint 4 y diseño lógico de las entidades del módulo de compras.
        * ¿Qué haré hoy? Extender el modelo Company incorporando la bandera Is Supplier y estructurar la tabla de contactos.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Bocetar interfaces para la gestión de directorios de proveedores y contactos corporativos.
        * ¿Qué haré hoy? Desarrollar el formulario CRUD para la creación y manipulación de perfiles de proveedores.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 2**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Completar los controladores de empresas e inyectar cálculos estadísticos de órdenes asociadas en la respuesta.
        * ¿Qué haré hoy? Diseñar el modelo cruzado SupplierPart para asociar códigos SKU externos con partes del catálogo central.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Acoplar los listados dinámicos de empresas proveedoras y la visualización de contactos anidados.
        * ¿Qué haré hoy? Diseñar la sección de equivalencias de catálogos dentro de la ficha detallada de componentes.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 3**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Implementar el modelo SupplierPriceBreak para dar soporte al almacenamiento de costos escalonados por volumen.
        * ¿Qué haré hoy? Escribir las funciones de serialización que comparan de forma tabulada cotizaciones de múltiples proveedores.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Conectar la interfaz de registro de SKUs de proveedores con los servicios backend de vinculación.
        * ¿Qué haré hoy? Maquetar la grilla interactiva que despliega los rangos de precios de compra según las cantidades.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 4**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Validar que la API resuelva eficientemente el costo unitario correspondiente según el volumen consultado.
        * ¿Qué haré hoy? Estructurar los modelos relacionales PurchaseOrder y PurchaseOrderLineItem para el control de adquisiciones.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Finalizar las vistas de catálogos de proveedores y validaciones de datos monetarios.
        * ¿Qué haré hoy? Maquetar el formulario maestro-detalle destinado a la confección de nuevas órdenes de compra.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 5**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Programar restricciones de integridad para asegurar que las líneas pertenezcan estrictamente al portafolio del proveedor elegido.
        * ¿Qué haré hoy? Implementar la máquina de estados lógicos para restringir las transiciones de documentos (Draft, Placed, Received, Canceled).
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Integrar selectores dinámicos en las líneas que filtran automáticamente las piezas válidas del proveedor.
        * ¿Qué haré hoy? Incorporar el refresco automático de importes parciales y totales calculados dinámicamente en el cliente.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 6**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Acoplar el motor WeasyPrint para compilar vistas HTML estructuradas en documentos PDF oficiales de órdenes.
        * ¿Qué haré hoy? Habilitar los endpoints de descarga e impresión de comprobantes de compras autorizadas.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Bloquear campos de edición en la interfaz cuando el estado del documento muta a Placed (Emitido).
        * ¿Qué haré hoy? Añadir botones de exportación y enlace directo de previsualización de archivos PDF de la orden.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 7**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Desarrollar el endpoint específico de recepción masiva de materiales en almacén (receive_po).
        * ¿Qué haré hoy? Programar algoritmos de verificación para contrastar las piezas arribadas contra el balance remanente de la orden.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Diseñar la interfaz de inventariado rápido para mercancías entrantes en muelle de recepción.
        * ¿Qué haré hoy? Conectar los formularios de recepción masiva vinculando destinos físicos y cantidades reales.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 8**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Forzar que la confirmación de arribo genere de forma automática instancias StockItem en las locaciones dadas.
        * ¿Qué haré hoy? Programar el disparador automático de cambio de estado de la orden global a Received cuando se cubre el total de líneas.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Acoplar entradas de datos para la especificación optativa de lotes o series durante desembarques.
        * ¿Qué haré hoy? Validar alertas de interfaz si el operario ingresa volúmenes que superan el saldo pendiente de recepción.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 9**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Escribir restricciones lógicas severas para bloquear segundas recepciones sobre líneas marcadas como cerradas.
        * ¿Qué haré hoy? Efectuar ejecuciones automatizadas de pruebas de concurrencia sobre recepciones simultáneas de un mismo ítem.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Comprobar la respuesta dinámica del sistema al procesar ingresos parciales de insumos.
        * ¿Qué haré hoy? Ajustar componentes de renderizado de estados de orden en el historial del módulo comercial.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 10**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Certificar el incremento de stock y el registro automático de trazabilidad indexado al documento de compra de origen.
        * ¿Qué haré hoy? Integrar todas las ramificaciones funcionales, correr suite de tests en el CI y dar por cerrado el alcance.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Validar que las órdenes completadas cambien su iconografía de estado de forma reactiva en las pantallas principales.
        * ¿Qué haré hoy? Apoyar en la demostración general del incremento liberado para control de compras.
        * ¿Tengo algún bloqueo? Ninguno.

> Estado Final del Tablero (Día 10):
> ![Tablero Sprint 4 - Done](https://github.com/user-attachments/assets/891988b7-3c41-4cd3-b887-07cdd818b658)
> Captura real del cierre de ciclo que evidencia la migración exitosa de todas las historias técnicas de aprovisionamiento a la columna Done.

---

## 4. Sprint Review (Revisión del Sprint)

La reunión de Sprint Review se llevó a cabo al finalizar la iteración para evaluar los incrementos del producto frente al Objetivo del Sprint, enfocándose en la integración de la lógica transaccional de inventario, la trazabilidad automatizada y la cimentación del ecosistema de proveedores externos y abastecimiento.

### Logros y Entregables Demostrados
* **Transacciones de Almacén Robustas:** Se validó con éxito el motor de transferencias en lote mediante operaciones atómicas en el backend. El sistema procesa de forma segura divisiones de stock (Splits) ante traslados parciales y consolida de forma automática lotes idénticos en destino (Fusión).
* **Control Visual de Movimientos:** Se presentó la interfaz interactiva en React que habilita selecciones masivas a través de casillas de verificación, abriendo un modal dinámico con buscador de localizaciones físicas y adaptabilidad de cantidades en tiempo real.
* **Auditoría Automatizada Inalterable:** Se demostró la activación del registro cronológico mediante señales de Django (`post_save`). El sistema intercepta cualquier manipulación física sobre los artículos, captura el usuario operante y expone el historial en una pestaña dedicada.
* **Maestro de Proveedores y Precios Escalonados:** Se expuso el módulo CRUD de Empresas y Contactos anidados, enlazado directamente a las partes internas a través de SKUs de compra y matrices relacionales de quiebres de precios en función al volumen de abastecimiento.

### Estado de los Elementos del Backlog

| ID Elemento | Título de la Tarea | Estado Scrum | Resultado de la Revisión |
| :--- | :--- | :--- | :--- |
| **ST-401** | Desarrollo de transacciones atómicas para transferencias y divisiones | **Done** | **Aceptado:** Lógica atómica implementada; evita corrupción ante fallos de red. |
| **ST-402** | Modal de Transferencias e Interfaz de Movimientos en Lote | **Done** | **Aceptado:** Flujo visual intuitivo; llamadas Axios integradas sin bloqueos. |
| **ST-403** | Implementación de Señales para Automatizar el Historial | **Done** | **Aceptado:** Tracking automatizado en el backend expuesto nítidamente en la UI. |
| **ST-404** | Desarrollo del Módulo de Empresas (CRUD de Proveedores) | **Done** | **Aceptado:** Interfaz de perfiles de proveedores y contactos aprobada. |
| **ST-405** | Vinculación de Partes con SKUs y Precios de Proveedores | **Done** | **Aceptado:** Estructura de quiebre de precios escalonada funcional y responsive. |

* **Métricas de Cumplimiento:** 100% de los elementos del Sprint Backlog fueron completados y validados formalmente. El **Objetivo del Sprint** se ha consolidado en su totalidad, habilitando las bases transaccionales para compras y flujos de cadena de suministro complejos.

---

## 5. Sprint Retrospective (Retrospectiva del Sprint)

El equipo de desarrollo inspeccionó colectivamente los procesos de desarrollo interno, la manipulación de flujos de datos complejos asíncronos y los mecanismos de comunicación durante el Sprint 4.

### 🟢 ¿Qué salió bien durante el Sprint?
* **Seguridad Transaccional Inmejorable:** El uso del decorador `@transaction.atomic` garantizó una consistencia absoluta del inventario, evitando registros huérfanos durante las fases de pruebas rigurosas de división y fusión de lotes.
* **Automatización Desacoplada:** El uso de Django Signals facilitó que el historial de auditoría (`StockItemTracking`) se registre de forma pasiva e independiente, liberando a los controladores de la API de esa carga lógica.
* **Fluidez del UX en Lote:** El uso de componentes controlados y states limpios en React permitió que la selección de múltiples filas y el cálculo del modal transaccional respondieran instantáneamente en el navegador.

### 🔴 ¿Qué problemas surgieron y qué no salió tan bien?
* **Pérdida de Contexto de Usuario en Señales:** Dado que las señales de Django (`post_save`) operan a nivel de modelo de base de datos y no tienen acceso nativo al objeto `request` de HTTP, asociar el usuario logueado al log de auditoría requirió la implementación de un middleware utilitario de hilos (thread-local), extendiendo el tiempo de la tarea ST-403.
* **Modelado Concurrente de Precios:** Estructurar las restricciones lógicas para evitar solapamientos en los rangos mínimos de precios escalonados de proveedores generó debates técnicos complejos que dilataron el cierre de la arquitectura de la base de datos.

### Plan de Acción / Compromisos de Mejora para el Próximo Sprint

| Categoría | Acción / Compromiso Específico | Responsable | Seguimiento |
| :--- | :--- | :--- | :--- |
| **Arquitectura** | Documentar el middleware de contexto de usuario en la Wiki para que cualquier otra señal futura que requiera auditoría técnica use el mismo estándar reutilizable. | Líder Backend | Sprint 5 |
| **Proceso** | Realizar sesiones de preventa técnica de base de datos (Pre-planning de 15 min) antes de estructurar modelos complejos con restricciones matemáticas (como lógica de costos o finanzas). | Todo el Equipo | Sprint Planning 5 |
| **Testing** | Automatizar pruebas unitarias de estrés simulando concurrencia extrema en los endpoints de transferencias de stock para asegurar que no ocurran interbloqueos (*deadlocks*). | Equipo QA | Sprint 5 |

---

</details>

<details>
<summary><h1> SPRINT 5: Manufactura y planificación de producción </h1></summary>

## 1. Información General del Sprint
* Duración: 15 días calendario (10 días laborables de desarrollo).
* Fecha de Inicio: 08/07/2026
* Fecha de Fin: 21/07/2026
* Objetivo del Sprint: Desplegar los componentes de ingeniería de producto, listas de materiales (BOM), lanzamiento de órdenes de fabricación y reserva anticipada de recursos.

---

## 2. Sprint Backlog (Historias y Tareas)

A continuación se detallan los elementos comprometidos para este Sprint según el Product Backlog.

| ID Elemento | Descripción / Título | Estimación | Tamaño | Subtareas |
|---|---|---|---|---|
| **ST-501** | Modelos Base y Máquina de Estados para Órdenes de Compra (PO) | 10 horas | Grande | - Definir el modelo PurchaseOrder con los campos necesarios: Proveedor (FK a Company), Referencia única, Estado (Draft, Placed, Received, Canceled) y Fecha.<br>- Desarrollar el modelo secundario PurchaseOrderLineItem vinculado a la cabecera, incluyendo las relaciones obligatorias hacia SupplierPart y un campo de cantidad.<br>- Programar la lógica en el backend para interceptar la adición de líneas y calcular de forma automática el precio unitario consultando las reglas escalonadas del modelo SupplierPriceBreak.<br>- Implementar un validador o máquina de estados en el modelo PurchaseOrder que restrinja estrictamente los cambios de estado permitidos (ej. impedir pasar de Draft a Received de forma directa).<br>- Configurar los endpoints de la API (DRF) para dar soporte completo a la creación, actualización y consulta de órdenes y sus respectivas líneas. |
| **ST-502** | Integración de Motor de Plantillas y Exportación de Órdenes de Compra a PDF | 6 horas | Mediano | - Configurar e integrar la librería de renderizado HTML a PDF dentro del entorno de ejecución del servidor backend.<br>- Diseñar la plantilla de impresión estructurando la información corporativa, los datos fiscales del proveedor seleccionado, la grilla detallada de ítems y la suma consolidada de totales.<br>- Crear el endpoint especializado GET /api/purchasing/orders/<id>/pdf/ encargado de compilar la data y retornar el flujo binario del archivo PDF.<br>- Adaptar la interfaz del frontend agregando un botón de acción en la vista de detalle de la orden de compra para invocar la generación del reporte. |
| **ST-503** | Endpoint para Recepción Masiva y Transacciones de Entrada de Stock desde PO | 8 horas | Grande | - Diseñar el endpoint POST /api/purchasing/orders/<id>/receive/ dedicado a procesar la recepción unificada de mercancía (receive_po).<br>- Implementar validaciones lógicas estrictas para verificar que la cantidad declarada como recibida no supere bajo ninguna circunstancia el remanente pendiente en la línea de la orden.<br>- Programar el flujo bajo el control de una transacción atómica para que el sistema cree automáticamente los registros correspondientes en el modelo StockItem por cada pieza ingresada.<br>- Añadir lógica automatizada para actualizar el estado general de la cabecera de la PurchaseOrder a "Received" únicamente cuando la totalidad de las líneas se encuentren completadas.<br>- Configurar el sistema para inyectar de forma directa una fila en el historial de trazabilidad (StockItemTracking) vinculando el nuevo stock físico con el identificador de la orden de compra origen. |
| **ST-504** | Definición del Modelo de BOM y Algoritmo Validador de Referencias Circulares (DAG) | 8 horas | Grande | - Definir el modelo relacional BomItem que enlace una Part origen (definida con el flag de ensamblaje) con otra Part componente (hijo), incorporando un campo obligatorio para la cantidad requerida por unidad.<br>- Programar un algoritmo recursivo de inspección de grafos dentro del método de guardado o validación del serializador para rastrear la jerarquía completa.<br>- Configurar restricciones estrictas que impidan que una parte terminada pueda agregarse a sí misma como subcomponente directo o indirecto dentro de su propia cadena de producción.<br>- Maquetar e integrar la interfaz de tabla interactiva dentro de la pestaña "BOM" en la vista de detalle de la Parte en el frontend para gestionar la composición estructural. |
| **ST-505** | Funcionalidad de Importación y Exportación de BOMs mediante Archivos CSV | 6 horas | Mediano | - Crear el endpoint GET /api/parts/<id>/bom/export/ para estructurar los registros de la Lista de Materiales y servirlos en un flujo de archivo CSV descargable.<br>- Implementar el endpoint de recepción POST /api/parts/<id>/bom/import/ configurado para parsear archivos planos y mapear los componentes mediante su identificador interno (IPN) o nombre.<br>- Asegurar que el método de importación masiva se ejecute envuelto en una transacción atómica de base de datos para garantizar consistencia total si una línea falla.<br>- Integrar el algoritmo validador de árboles acíclicos (desarrollado en ST-504) dentro del proceso de importación masiva para comprobar la validez de toda la estructura antes del guardado final.<br>- Diseñar el cuadro de diálogo y los botones de acción para la carga y descarga de archivos en la interfaz de usuario del catálogo de componentes. |



---

## 3. Seguimiento Diario: Daily Scrum (10 Días)

**Dinámica del Daily Scrum (08:30 AM):** Orientamos las discusiones técnicas diarias al control recursivo de estructuras acíclicas en las listas de ensambles, la verificación de viabilidad de existencias versus demandas netas y la retención lógica de ítems de stock (Allocated) para asegurar la exclusividad en líneas de ensamble.

> Vista del Backlog en GitHub Projects:
> ![Evidencia del Backlog en GitHub](https://github.com/user-attachments/assets/c410f8d8-d9d6-445f-8b93-02eb9aa4b468)
> Captura inicial del tablero listando las historias del módulo industrial preparadas para ejecución en el backlog del equipo.

* **Día 1**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Planificación del Sprint 5 y análisis funcional de algoritmos de árboles dirigidos para manufactura.
        * ¿Qué haré hoy? Definir el modelo BomItem relacionando componentes e insumos subordinados con un artículo padre ensamble.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Diseñar prototipos de pantallas para la composición de recetas de ensambles industriales.
        * ¿Qué haré hoy? Desarrollar el panel de edición de listas de materiales permitiendo enlistar consumos específicos por unidad.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 2**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Codificar las restricciones estructurales básicas para el modelo de listas de materiales.
        * ¿Qué haré hoy? Programar el validador recursivo en el backend para rechazar de raíz referencias circulares infinitas en el BOM.
        * ¿Tengo algún bloqueo? El algoritmo demanda un análisis profundo de rendimiento ante árboles masivos de materiales.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Integrar validaciones de coeficientes de consumo y unidades de medida en el panel cliente.
        * ¿Qué haré hoy? Incorporar módulos de carga e importación directa de listas estructuradas mediante archivos CSV.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 3**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Optimizar la recursividad del validador acíclico restringiendo su ejecución al evento de guardado.
        * ¿Qué haré hoy? Modelar la entidad central de manufactura Build para comandar órdenes de fabricación individuales.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Conectar los mecanismos de importación de listas de materiales por archivos planos y reportar errores de mapeo.
        * ¿Qué haré hoy? Diseñar la interfaz de creación de órdenes de fabricación especificando volúmenes y fechas compromiso.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 4**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Configurar atributos clave en el modelo Build acoplando estados lógicos iniciales de tipo Pendiente.
        * ¿Qué haré hoy? Desarrollar el endpoint analítico de viabilidad que contrasta demandas teóricas vs existencias libres reales.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Acoplar los listados principales de control de órdenes de taller vigentes.
        * ¿Qué haré hoy? Enlazar las respuestas de viabilidad del servidor para pintar medidores gráficos de disponibilidad de recursos.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 5**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Afinar las consultas agregadas para arrojar con precisión la cantidad faltante exacta por cada componente del BOM.
        * ¿Qué haré hoy? Modelar la entidad BuildItem para administrar el apartado preventivo de materiales reales de inventario.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Desplegar advertencias de color críticas en la interfaz si la orden carece de insumos suficientes para iniciar.
        * ¿Qué haré hoy? Maquetar el asistente paso a paso enfocado en guiar la asignación y reserva de ítems físicos.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 6**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Escribir métodos de negocio para alterar el estado interno del stock reservado, reduciendo su disponibilidad general.
        * ¿Qué haré hoy? Diseñar algoritmos que sugieran de forma inteligente locaciones óptimas de recolección de piezas.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Conectar las pantallas del asistente de asignación con los servicios de sugerencias del servidor.
        * ¿Qué haré hoy? Añadir compatibilidad con flujos de captura por hardware lector para agilizar confirmaciones de loteado.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 7**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Restringir mediante lógica estricta que un mismo StockItem específico pueda ser sobre-asignado a dos órdenes paralelas.
        * ¿Qué haré hoy? Escribir los tests unitarios enfocados en validar el bloqueo de existencias bajo escenarios de alta concurrencia.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Conectar los manejadores de eventos del escáner en los modales de reserva de taller.
        * ¿Qué haré hoy? Pulir las vistas resumidas de órdenes detallando el porcentaje neto de materiales ya resguardados en anaquel.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 8**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Estabilizar las pruebas de concurrencia inyectando bloqueos selectivos a nivel de base de datos.
        * ¿Qué haré hoy? Desarrollar endpoints para la liberación o cancelación de reservas de materiales devolviendo ítems a stock libre.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Probar el flujo de cancelación manual de asignaciones recuperando la disponibilidad visual.
        * ¿Qué haré hoy? Realizar una revisión integral de la usabilidad del módulo industrial junto al equipo.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 9**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Integrar el control integral de permisos granulares para resguardar la manipulación de recetas de ingeniería.
        * ¿Qué haré hoy? Correr verificaciones completas de integración de software dentro de contenedores limpios del ambiente local.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Subanar detalles menores de desalineación gráfica en las tablas de visualización del BOM.
        * ¿Qué haré hoy? Validar el comportamiento del pipeline de integración de código ejecutando confirmaciones experimentales.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 10**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Validar el paso limpio de todas las comprobaciones mecánicas de calidad de software en GitHub.
        * ¿Qué haré hoy? Firmar el incremento funcional y preparar la documentación técnica del sprint para su entrega.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Asegurar que las interfaces de planta muestren estados de reserva congruentes con los saldos relacionales.
        * ¿Qué haré hoy? Cerrar las actividades remanentes del sprint y alistar la demostración final ante los interesados.
        * ¿Tengo algún bloqueo? Ninguno.

> Estado Final del Tablero (Día 10):
> ![Tablero Sprint 5 - Done](https://github.com/user-attachments/assets/281cfba0-3ef5-439a-bb82-30f658951d54)
> Captura que sitúa las historias de listas de materiales, creación de órdenes e inmovilización de insumos en la columna Done.

---

## 4. Sprint Review (Revisión del Sprint)

La reunión de Sprint Review se llevó a cabo al finalizar la iteración para evaluar los incrementos del producto frente al Objetivo del Sprint, enfocándose en el despliegue de las reglas de ingeniería de producto, el motor transaccional de abastecimiento por órdenes de compra y los algoritmos de validación estructural para listas de materiales (BOM).

### Logros y Entregables Demostrados
* **Ciclo de Compras Controlado:** Se validó la máquina de estados estricta en el modelo `PurchaseOrder`, demostrando que el backend restringe transiciones ilógicas y calcula automáticamente los precios unitarios basándose en las reglas escalonadas del proveedor.
* **Reportabilidad de Abastecimiento:** Se integró el motor de exportación a PDF para las órdenes de compra, permitiendo a los usuarios emitir de forma asíncrona y con un solo clic documentos formales con validez fiscal y sumatorias consolidadas desde la UI.
* **Recepción Automatizada en Almacén:** Se demostró el endpoint masivo de recepción, el cual valida saldos pendientes de órdenes, genera automáticamente registros de tipo `StockItem` en una transacción atómica y enlaza el origen de la mercancía con el historial de trazabilidad.
* **Ingeniería de Producto y Listas de Materiales (BOM):** Se expuso la interfaz interactiva de composición de ensambles y el algoritmo de grafos acíclicos directos (DAG), garantizando que el sistema bloquee en tiempo real cualquier intento de generar referencias circulares.
* **Interoperabilidad Masiva:** Se validó la carga y descarga de estructuras BOM mediante archivos CSV, ejecutando las validaciones lógicas del sistema en bloque y asegurando la atomicidad completa del proceso de importación.

### Estado de los Elementos del Backlog

| ID Elemento | Título de la Tarea | Estado Scrum | Resultado de la Revisión |
| :--- | :--- | :--- | :--- |
| **ST-501** | Modelos Base y Máquina de Estados para Órdenes de Compra | **Done** | **Aceptado:** Restricciones de transición y cálculo escalonado validados. |
| **ST-502** | Integración de Motor de Plantillas y Exportación de PO a PDF | **Done** | **Aceptado:** Descarga de reportes en PDF funcional con diseño responsive. |
| **ST-503** | Endpoint para Recepción Masiva y Transacciones desde PO | **Done** | **Aceptado:** Transacción en bloque exitosa; actualiza estados y tracking. |
| **ST-504** | Definición de BOM y Algoritmo Validador de Referencias Circulares | **Done** | **Aceptado:** Algoritmo de detección de grafos recursivos bloquea colisiones. |
| **ST-505** | Importación y Exportación de BOMs mediante Archivos CSV | **Done** | **Aceptado:** Carga masiva atómica y parseo de IPN validados por completo. |

* **Métricas de Cumplimiento:** 100% de las tareas comprometidas fueron finalizadas con éxito, alcanzando el **Objetivo del Sprint** y consolidando el núcleo de planificación y compras requerido por el ERP de manufactura.

---

## 5. Sprint Retrospective (Retrospectiva del Sprint)

El equipo de desarrollo analizó los flujos matemáticos y algorítmicos implementados durante el Sprint 5, identificando prácticas exitosas y oportunidades de mejora en el proceso de desarrollo.

### 🟢 ¿Qué salió bien durante el Sprint?
* **Prevención de Errores Críticos de Datos:** El algoritmo validador de grafos circulares evitó con éxito la corrupción de las dependencias lógicas del catálogo de partes durante las fases iniciales de pruebas de ingeniería.
* **Centralización de Reglas de Negocio:** Incrustar el cálculo automático de quiebres de precios directamente en el flujo de líneas de la orden de compra simplificó significativamente la manipulación del estado en el cliente React.
* **Consistencia Operativa:** El procesamiento de recepciones masivas envuelto en entornos atómicos evitó desfases entre las cantidades registradas en el almacén físico y los estados de los documentos comerciales.

### 🔴 ¿Qué problemas surgieron y qué no salió tan bien?
* **Sobrecarga Computacional en Árboles Profundos:** El algoritmo de inspección recursiva de grafos (`DAG`) para verificar ciclos en la BOM incrementó la latencia de respuesta en registros con más de 5 niveles de anidamiento, lo que exigirá una optimización de la lógica del árbol en el corto plazo.
* **Parseo de Formatos en la Importación CSV:** La validación de tipos de datos y caracteres especiales durante la lectura masiva de archivos planos generó excepciones de codificación inesperadas que ralentizaron el cierre de la tarea ST-505.

### Plan de Acción / Compromisos de Mejora para el Próximo Sprint

| Categoría | Acción / Compromiso Específico | Responsable | Seguimiento |
| :--- | :--- | :--- | :--- |
| **Optimización** | Refactorizar el algoritmo validador de grafos para almacenar en caché de sesión las jerarquías de partes ya inspeccionadas, reduciendo la cantidad de llamadas recursivas. | Líder Backend | Sprint 6 |
| **Proceso** | Proveer y documentar en la wiki una plantilla CSV estándar oficial de importación para los usuarios de pruebas, minimizando errores de formateo externos. | Product Owner / QA | Sprint 6 |
| **Calidad** | Incrementar las pruebas automatizadas agregando archivos CSV corruptos e intencionalmente mal estructurados para blindar la resiliencia del parser del servidor. | Equipo Backend | Sprint 6 |

---

</details>

<details>
<summary><h1> SPRINT 6: Producción final, ventas y automatización CI/CD </h1></summary>

## 1. Información General del Sprint
* Duración: 15 días calendario (10 días laborables de desarrollo).
* Fecha de Inicio: 22/07/2026
* Fecha de Fin: 04/08/2026
* Objetivo del Sprint: Completar el ciclo de vida de producción, incorporar el módulo de colocación de órdenes de venta, salida y empaque de productos, y perfeccionar los pipelines avanzados de automatización DevOps.

---

## 2. Sprint Backlog (Historias y Tareas)

A continuación se detallan los elementos comprometidos para este Sprint según el Product Backlog.

| ID Elemento | Descripción / Título | Estimación | Tamaño | Subtareas |
|---|---|---|---|---|
| **ST-601** | Modelo de Órdenes de Fabricación (Build Orders) y Endpoint de Análisis de Viabilidad | 10 horas | Grande | - Crear el modelo BuildOrder con los atributos: Ensamblaje (FK a Part), Cantidad a fabricar, Fecha esperada de completado, Responsable y Estado (inicializado por defecto en 'Pending').<br>- Desarrollar el endpoint especializado GET /api/manufacture/builds/<id>/feasibility/.<br>- Programar la lógica del algoritmo de viabilidad: iterar sobre los BomItem asociados al ensamblaje, multiplicar la cantidad requerida por la cantidad total de la orden de fabricación y contrastarla contra la suma disponible en los registros físicos de StockItem.<br>- Estructurar la respuesta JSON para que discrimine claramente entre componentes con stock completo, componentes parciales y faltantes críticos (indicando la cantidad exacta en déficit). |
| **ST-602** | Interfaz de Detalle de Producción con Barra de Progreso y Alertas de Faltantes | 6 horas | Mediano | - Diseñar el layout de la página de detalles para una BuildOrder utilizando pestañas organizacionales (Resumen, Componentes Requeridos, Asignaciones).<br>- Desarrollar un componente de barra de progreso visual que refleje el porcentaje consolidado de materiales listos para la producción basándose en la respuesta del endpoint de viabilidad.<br>- Construir un panel de notificaciones destacadas (Alertas en color rojo/amarillo) que liste de manera explícita las piezas del catálogo que impiden el inicio seguro de las tareas de producción.<br>- Integrar enlaces directos (hipervínculos) desde la lista de materiales faltantes hacia el módulo de compras para agilizar el reabastecimiento. |
| **ST-603** | Modelo BuildItem y Flujo Guiado (Wizard) para la Reserva Física de Stock (Allocate) | 8 horas | Grande | - Definir el modelo relacional intermedio BuildItem encargado de acoplar una BuildOrder con un StockItem físico específico, incluyendo un campo para la cantidad reservada.<br>- Implementar validaciones a nivel de modelo para asegurar que la cantidad reservada no supere la cantidad física real del StockItem ni la demanda requerida por la orden.<br>- Modificar la propiedad de stock global disponible para que reste de manera automática las cantidades vinculadas a filas de BuildItem, manteniendo el stock físico en su ubicación original sin alteración.<br>- Programar un endpoint para buscar e imputar un StockItem instantáneamente enviando su código identificador serializado (simulando la lectura de una pistola de códigos de barras).<br>- Desarrollar una interfaz tipo asistente (Wizard de pasos) en React que sugiera al usuario de qué estanterías o ubicaciones extraer los lotes más antiguos (regla FIFO). |
| **ST-604** | Procesamiento Transaccional de Cierre de Fabricación y Registro de Trazabilidad de Consumo | 8 horas | Grande | - Implementar el endpoint POST /api/manufacture/builds/<id>/complete/ que reciba como parámetros la ubicación física destino para el producto final y notas adicionales.<br>- Envolver toda la lógica del método bajo el decorador @transaction.atomic para asegurar reversión completa (Rollback) ante fallos intermedios.<br>- Desarrollar el flujo de consumo: iterar por los registros de BuildItem de la orden, restar de forma definitiva las cantidades de los StockItem de origen y eliminar el registro físico si su cantidad llega a cero.<br>- Programar el alta automática: instanciar un nuevo registro en el modelo StockItem mapeado con la Parte del ensamblaje compuesto, la cantidad total producida y la ubicación física destino indicada por el operario.<br>- Inyectar de manera automatizada registros de auditoría en la tabla StockItemTracking para documentar la destrucción/consumo de los insumos y el origen noble del nuevo producto terminado.<br>- Actualizar el estado de la cabecera de la orden BuildOrder al valor de cadena "Complete". |
| **ST-605** | Módulo de Clientes (Direcciones Múltiples) e Interfaz para Órdenes de Venta (SO) | 8 horas | Grande | - Reutilizar el modelo unificado Company garantizando el uso exclusivo de filtros en la API cuando el flag booleano is_customer se encuentre activo.<br>- Desarrollar el modelo secundario Address conectado de uno a muchos con Company para almacenar de forma independiente direcciones de facturación y direcciones de despacho (Shipping Addresses).<br>- Definir los modelos relacionales de transacciones de salida: SalesOrder (Cabecera: Cliente, Referencia única, Estado 'Pending', Fecha Objetivo) y SalesOrderLineItem (Detalle: Parte vendible, Cantidad solicitada, Precio de venta acordado).<br>- Programar validaciones en el backend para restringir que las líneas de la orden de venta solo puedan aceptar registros del catálogo que tengan activo el atributo lógico is_salable.<br>- Maquetar la interfaz de usuario en React para la creación de órdenes de venta, calculando dinámicamente en caliente los subtotales y montos acumulados en el formulario. |
| **ST-606** | Gestión de Envíos (Shipments), Despacho de Inventario y Exportación de Packing Slip | 10 horas | Grande | - Definir el modelo SalesOrderShipment (asociado a la cabecera de la SO para controlar entregas parciales) y el modelo de reserva estricta de salida SalesOrderAllocation.<br>- Desarrollar el endpoint resolutivo POST /api/sales/shipments/<id>/ship/ para procesar la salida física de la mercancía.<br>- Configurar el controlador para que al ejecutar el despacho, los registros físicos de StockItem asignados reduzcan de forma irreversible sus cantidades del almacén o muten su estado interno a "Shipped".<br>- Escribir el algoritmo de cierre automatizado: verificar de manera consolidada si la sumatoria de todos los envíos vinculados cubre la demanda original de las líneas de la orden; si se cumple la condición, actualizar el estado de la SalesOrder a "Shipped".<br>- Configurar e integrar una plantilla de renderizado HTML a PDF (utilizando WeasyPrint o similar) para estructurar y descargar el documento formal "Packing Slip" (Lista de Empaque) que acompaña el flete físico. |


---

## 3. Seguimiento Diario: Daily Scrum (10 Días)

**Dinámica del Daily Scrum (08:30 AM):** Monitoreamos las transacciones de baja e ingreso simultáneo en planta, la parametrización de múltiples direcciones comerciales por empresa compradora, el control logístico de empaques fragmentados y la automatización del empaquetado de imágenes Docker al detectar hitos estables de software.

> Vista del Backlog en GitHub Projects:
> ![Evidencia del Backlog en GitHub](https://github.com/user-attachments/assets/beaadb2f-f817-4720-9bf1-4030fb40727e)
> Captura inicial que muestra el backlog cargado con las historias finales que concretan el flujo completo del ERP y las automatizaciones estables.

* **Día 1**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Planificación del Sprint 6 y diseño transaccional para la declaración de cierres de producción.
        * ¿Qué haré hoy? Escribir la lógica transaccional de consumo definitivo para dar de baja los componentes apartados e ingresar la pieza padre terminada.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Estructurar layouts finales de planta y vistas comerciales de despacho.
        * ¿Qué haré hoy? Diseñar la interfaz de declaración de cierres de manufactura solicitando locaciones destino para el ensamble final.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 2**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Consolidar el commit atómico de cierre de órdenes, forzando reversiones completas si falla la creación del ítem final.
        * ¿Qué haré hoy? Extender la reutilización del modelo de compañías adaptando filtros para catalogar registros de Clientes.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Conectar las interfaces de consumición de planta y validar el refresco de stocks en vivo.
        * ¿Qué haré hoy? Adaptar los formularios de creación corporativa para asimilar registros calificados como clientes del ERP.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 3**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Modelar la estructura de direcciones comerciales permitiendo anexar múltiples locaciones de despacho y facturación por cliente.
        * ¿Qué haré hoy? Modelar las entidades de transacciones comerciales de salida SalesOrder y SalesOrderLineItem.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Conectar la captura gráfica de múltiples direcciones vinculadas a fichas individuales de clientes.
        * ¿Qué haré hoy? Diseñar el formulario maestro-detalle enfocado a la captura de cotizaciones y pedidos formales de venta.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 4**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Configurar la máquina de estados de venta y restringir el catálogo elegible a artículos previamente marcados como vendibles.
        * ¿Qué haré hoy? Estructurar los modelos logísticos SalesOrderShipment y la tabla cruzada de reservas de envíos.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Incorporar el cálculo en tiempo real de subtotales y adición de ítems en la grilla de pedidos de venta.
        * ¿Qué haré hoy? Maquetar el módulo de despacho logístico y preparación de cajones de embarque parciales o totales.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 5**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Programar el disparador atómico que rebaja físicamente las existencias asignadas al envío al ejecutar la acción de despacho.
        * ¿Qué haré hoy? Programar algoritmos de cierre de pedidos de venta para cambiar estados a Shipped si las entregas cubren la demanda.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Conectar los controladores de selección de ítems específicos de inventario vinculados a guías de remisión.
        * ¿Qué haré hoy? Acoplar los servicios backend de WeasyPrint para posibilitar descargas directas de hojas de empaque en PDF.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 6**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Asegurar que la bitácora inmutable de trazabilidad capture con precisión el destino final y el cliente del despacho.
        * ¿Qué haré hoy? Revisar e integrar las pruebas funcionales avanzadas que simulan el ciclo de negocio completo en el entorno local.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Validar la previsualización gráfica estable de los PDFs de hojas de empaque en la interfaz web.
        * ¿Qué haré hoy? Apoyar en la unificación y estabilización general de la interfaz de usuario en todas sus pestañas.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 7**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Finalizar el cierre de todas las historias de negocio del sprint en el backend y pasar a control DevOps.
        * ¿Qué haré hoy? Expandir los flujos de GitHub Actions agregando ejecuciones intensivas de pruebas de integración ante cualquier merge formal.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Completar pruebas cruzadas de usabilidad sobre navegadores web alternos resolviendo inconsistencias tipográficas.
        * ¿Qué haré hoy? Colaborar en el ajuste de validaciones estáticas de interfaz acopladas en los workflows de CI.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 8**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Garantizar el reporte pormenorizado de éxitos o fallas de compilación directo en la pestaña Actions de GitHub.
        * ¿Qué haré hoy? Escribir las directrices del workflow de entrega continua para compilar automáticamente imágenes de Docker.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Validar que todas las llamadas asíncronas de red manejen adecuadamente los estados de carga visual de cara al cliente.
        * ¿Qué haré hoy? Documentar exhaustivamente las guías operativas finales dentro del espacio Wiki del proyecto.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 9**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Configurar credenciales y accesos en el repositorio para posibilitar el envío de contenedores terminados a un registro seguro.
        * ¿Qué haré hoy? Restringir la automatización de empaquetado de imágenes Docker para que actúe únicamente ante fusiones estables validadas sobre main.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Culminar la redacción de instructivos operativos detallando flujos de planta y canales de venta.
        * ¿Qué haré hoy? Efectuar auditorías finales sobre la consistencia de las traducciones gráficas de la aplicación.
        * ¿Tengo algún bloqueo? Ninguno.

* **Día 10**
    * Sincronización del Equipo:
    * Desarrollador Backend:
        * ¿Qué hice ayer? Certificar la exitosa publicación automatizada de la imagen Docker en ambientes remotos tras pasar la suite completa de pruebas.
        * ¿Qué haré hoy? Consolidar las marcas de cierre en el repositorio, congelar versiones y dar por finalizada la simulación del proyecto.
        * ¿Tengo algún bloqueo? Ninguno.
    * Desarrollador Frontend:
        * ¿Qué hice ayer? Comprobar que los entornos levantados desde la imagen Docker recién generada repliquen con total exactitud las funcionalidades deseadas.
        * ¿Qué haré hoy? Participar activamente en la sesión final de demostración integral de cierre de operaciones ágiles.
        * ¿Tengo algún bloqueo? Ninguno.

> Estado Final del Tablero (Día 10):
> ![Tablero Sprint 6 - Done](https://github.com/user-attachments/assets/22e7474a-1595-4c20-b6eb-227e1e835a85)
> Captura final que sitúa la totalidad de historias del ERP y de infraestructura DevOps en la columna definitiva Done.

---

## 4. Sprint Review (Revisión del Sprint)

La reunión de Sprint Review se llevó a cabo al finalizar la iteración para evaluar los incrementos finales del producto frente al Objetivo del Sprint, enfocándose en el cierre del ciclo de vida de producción (manufactura), la integración del módulo de órdenes de venta, los despachos físicos y el empaquetado de productos terminados.

### Logros y Entregables Demostrados
* **Análisis Automático de Viabilidad:** Se validó el algoritmo de grafos y viabilidad de fabricación (`/feasibility/`), demostrando que el backend calcula al instante la cantidad neta de insumos requeridos en base a la BOM y los contrasta con el inventario real para alertar sobre faltantes críticos.
* **Reserva Física Asistida (Allocate):** Se expuso la lógica del modelo `BuildItem` y el asistente visual (Wizard) en React que sugiere la extracción de insumos siguiendo la regla de rotación industrial FIFO, restando el stock lógico disponible sin alterar físicamente la estantería de origen hasta el cierre de la orden.
* **Cierre Atómico de Manufactura:** Se demostró la finalización transaccional de órdenes de fabricación. El sistema consume de forma definitiva los insumos reservados, da de alta automáticamente el nuevo producto terminado en su ubicación final y escribe las filas de auditoría en `StockItemTracking`.
* **Módulo de Ventas y Despachos (Sales Orders):** Se presentó la interfaz completa para gestionar clientes, direcciones múltiples de envío y líneas de venta (`SalesOrderLineItem`), restringiendo la inserción a ítems explícitamente vendibles.
* **Logística de Salida y Packing Slip:** Se validó el endpoint de envíos masivos parciales o totales y la exportación asíncrona a formato PDF de la Lista de Empaque (`Packing Slip`), actualizando de forma automática el estado de la orden a "Shipped" al satisfacer la demanda.

### Estado de los Elementos del Backlog

| ID Elemento | Título de la Tarea | Estado Scrum | Resultado de la Revisión |
| :--- | :--- | :--- | :--- |
| **ST-601** | Modelo de Órdenes de Fabricación y Endpoint de Viabilidad | **Done** | **Aceptado:** Algoritmo calcula déficits e insumos exactos correctamente. |
| **ST-602** | Interfaz de Detalle de Producción y Alertas de Faltantes | **Done** | **Aceptado:** Barra de progreso y enlaces de reabastecimiento funcionales. |
| **ST-603** | Modelo BuildItem y Wizard para la Reserva Física de Stock | **Done** | **Aceptado:** Flujo estructurado basado en FIFO y simulación de lector aprobados. |
| **ST-604** | Procesamiento de Cierre de Fabricación y Trazabilidad | **Done** | **Aceptado:** Ejecución atómica destruye insumos y da de alta el ensamble final. |
| **ST-605** | Módulo de Clientes e Interfaz para Órdenes de Venta (SO) | **Done** | **Aceptado:** Validación del flag `is_salable` y cálculo de subtotales correctos. |
| **ST-606** | Gestión de Envíos, Despacho y Exportación de Packing Slip | **Done** | **Aceptado:** Emisión de PDFs de empaque y reducción irreversible de existencias. |

* **Métricas de Cumplimiento:** 100% de los elementos comprometidos para este cierre de ciclo fueron completados y validados formalmente. El **Objetivo del Sprint** se cumplió con éxito, dejando cerrado el flujo integral del ERP (Compras, Inventario, Manufactura y Ventas).

---

## 5. Sprint Retrospective (Retrospectiva del Sprint)

El equipo de desarrollo se reunió en la sesión de cierre para inspeccionar las interacciones del equipo, la complejidad técnica de los flujos de salida y consolidar los aprendizajes del ciclo de vida del proyecto.

### 🟢 ¿Qué salió bien durante el Sprint?
* **Simulación Hardware Exitosa:** La integración del buscador por strings para simular la lectura de códigos de barras (pistolas lectoras) funcionó de manera fluida y añade alto valor de usabilidad al almacén.
* **Modularidad en Modelos de Empresa:** Reutilizar el modelo unificado `Company` mediante banderas lógicas booleanas (`is_supplier` / `is_customer`) ahorró una cantidad considerable de código en el backend y simplificó las migraciones.
* **Robustez del UX en Procesos Complejos:** El uso de un asistente por pasos (Wizard) para la reserva física redujo drásticamente el margen de error humano en las operaciones de planta de la interfaz gráfica.

### 🔴 ¿Qué problemas surgieron y qué no salió tan bien?
* **Sincronización del Estado Global de Disponibilidad:** La lógica para restar el stock reservado de la visualización global antes de consumirlo definitivamente generó colisiones de renderizado en React que requirieron la refactorización de los selectores de estado.
* **Complejidad en Envíos Parciales:** Manejar múltiples entregas (`SalesOrderShipment`) vinculadas a una misma orden de venta incrementó la complejidad de las consultas en el backend para validar el estado de cierre final ("Shipped").

### Plan de Acción / Compromisos de Mejora para el Próximo Sprint (Mantenimiento / Fase Post-Lanzamiento)

| Categoría | Acción / Compromiso Específico | Responsable | Seguimiento |
| :--- | :--- | :--- | :--- |
| **Rendimiento** | Implementar índices compuestos en la base de datos sobre las llaves foráneas de `BuildItem` y `SalesOrderAllocation` para acelerar las transacciones bajo alta carga masiva. | Equipo Backend | Post-Sprint |
| **Automatización** | Configurar en el pipeline de GitHub Actions una suite de pruebas de regresión enfocada exclusivamente en los endpoints que usan `@transaction.atomic`. | DevOps / QA | Próxima Iteración |
| **Frontend** | Modularizar el componente de tablas con checkboxes de selección masiva en un custom hook reutilizable para futuros módulos del sistema. | Equipo Frontend | Refactorización |

---

</details>
