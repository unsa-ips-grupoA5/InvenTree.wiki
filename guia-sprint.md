# SPRINT 1

## 1. Información General del Sprint
*   **Duración:** 14 días calendario (10 días laborables de desarrollo).
*   **Fecha de Inicio:** 13/04/2026  
*   **Fecha de Fin:** 26/04/2026
*   **Objetivo del Sprint:** Preparación de infraestructura, despliegue local y configuración DevOps

---

## 🎯 2. Sprint Backlog (Historias y Tareas)

A continuación se detallan los elementos comprometidos para este Sprint según el Product Backlog.

| ID Elemento | Descripción / Título | Estimación | Tamaño | Subtareas |
| :--- | :--- | :--- | :--- | :--- |
| **ST-101** | [Configuración del entorno de desarrollo local y base de datos] | 5 horas | Largo | - Clonar el repositorio del proyecto.<br>- Configurar el entorno virtual de Python (venv) e instalar las dependencias de requirements.txt<br>- Crear el archivo .env configurando las variables de acceso a PostgreSQL local<br>- Ejecutar el comando python manage.py migrate para generar el esquema de la base de datos<br>- Crear el superusuario administrador inicial (createsuperuser). |
| **ST-102** | [Configuración de Docker y Docker Compose para entornos] | 8 horas | Largo | - Crear o adaptar el Dockerfile para la imagen de backend (Django).<br>- Construir el archivo docker-compose.yml declarando los servicios: web (Django), db (PostgreSQL) y redis (Caché/Workers).<br>- Mapear los volúmenes para asegurar la persistencia de datos de PostgreSQL y los archivos estáticos/multimedia (media/, static/).<br>- Configurar el puente de red (network) entre contenedores. |
| **ST-103** | [Configuración del pipeline CI/CD en GitHub Actions] | 5 horas | Mediano | - Crear la estructura de directorios .github/workflows/.<br>- Escribir el archivo ci.yml configurando los triggers para push y pull_request hacia la rama main.<br>- Añadir los pasos (steps) para levantar un servicio de PostgreSQL efímero en la ejecución del Action.<br>- Configurar el paso de ejecución de pruebas unitarias (pytest) y verificación de estilo (flake8 / black).<br>- Configurar en los ajustes del repositorio de GitHub la regla de bloqueo de merge si el Action falla. |
| **ST-104** | [Análisis arquitectónico y documentación de API y React] | 3 horas | Pequeño | - Analizar el registro de URLs raíz del backend para identificar la versión y base de la API REST (/api/v1/...).<br>- Documentar en la Wiki del proyecto la estructura de los ModelSerializers utilizados en Django REST Framework.<br>- Identificar y documentar el punto de entrada y enrutamiento del frontend en React (react-router-dom).<br>- Generar un pequeño diagrama o lista de directrices técnicas para los desarrolladores. |


---

## 🔄 3. Seguimiento Diario: Daily Scrum (10 Días)

*Nota: Al ser un sprint de 15 días con fines académicos/simulación, se excluyen los fines de semana, documentando los 10 días hábiles de stand-ups.*

### 📅 Día 1: [Fecha]
*   **Evidencia de Tablero:** ![Tablero Día 1](ruta_imagen_tablero_dia1.jpg)
*   **Sincronización del Equipo:**
    *   **Desarrollador Backend:**
        *   🗣️ *¿Qué hice ayer?* Planificación del Sprint y asignación de tareas en GitHub.
        *   🗣️ *¿Qué haré hoy?* Iniciar con la tarea ST-X01 en el backend.
        *   ⚠️ *¿Tengo algún bloqueo?* Ninguno.
    *   **Desarrollador Frontend:**
        *   🗣️ *¿Qué hice ayer?* Planificación inicial de la interfaz.
        *   🗣️ *¿Qué haré hoy?* Crear la estructura de carpetas base.
        *   ⚠️ *¿Tengo algún bloqueo?* Ninguno.

### 📅 Día 2: [Fecha]
*   **Evidencia de Tablero:** ![Tablero Día 2](ruta_imagen_tablero_dia2.jpg)
*   **Sincronización del Equipo:**
    *   **Desarrollador Backend:** ... *(Responder las 3 preguntas)*
    *   **Desarrollador Frontend:** ...

### 📅 Día 3: [Fecha]
*   **Evidencia de Tablero:** ...
*   **Sincronización del Equipo:** ...

### 📅 Día 4: [Fecha]
*   **Evidencia de Tablero:** ...
*   **Sincronización del Equipo:** ...

### 📅 Día 5: [Fecha]
*   **Evidencia de Tablero:** ...
*   **Sincronización del Equipo:** ...

### 📅 Día 6: [Fecha]
*   **Evidencia de Tablero:** ...
*   **Sincronización del Equipo:** ...

### 📅 Día 7: [Fecha]
*   **Evidencia de Tablero:** ...
*   **Sincronización del Equipo:** ...

### 📅 Día 8: [Fecha]
*   **Evidencia de Tablero:** ...
*   **Sincronización del Equipo:** ...

### 📅 Día 9: [Fecha]
*   **Evidencia de Tablero:** ...
*   **Sincronización del Equipo:** ...

### 📅 Día 10: [Fecha]
*   **Evidencia de Tablero:** ![Tablero Final](ruta_a_tu_imagen_o_referencia_a_imagen_5e34a6.jpg)
*   **Sincronización del Equipo:**
    *   **Desarrollador Backend:**
        *   🗣️ *¿Qué hice ayer?* Finalizar los Pull Requests de las últimas tareas técnicas y pasar a revisión.
        *   🗣️ *¿Qué haré hoy?* Desplegar en el entorno de pruebas para la Review.
        *   ⚠️ *¿Tengo algún bloqueo?* Ninguno.
    *   **Desarrollador Frontend:**
        *   🗣️ *¿Qué hice ayer?* Pruebas de integración del frontend con los endpoints integrados.
        *   🗣️ *¿Qué haré hoy?* Apoyar en la preparación del entregable final.
        *   ⚠️ *¿Tengo algún bloqueo?* Ninguno.

---

## 👀 4. Sprint Review (Revisión)
*   **Resultados:** Se lograron completar exitosamente las Historias de Usuario planificadas para este ciclo. El incremento de software cumple con la definición de terminado (DoD).
*   **Entregable Demostrado:** [Ejemplo: Panel inicial operativo con simulación de métricas e inicio de sesión seguro].
*   **Feedback del Product Owner / Stakeholders:** Funcionalidad aprobada. Se sugiere priorizar mejoras visuales menores en el próximo ciclo.

---

## 🧠 5. Sprint Retrospective (Retrospectiva)

Mapeo de la dinámica del equipo utilizando la estructura clásica de mejora continua:

* * *

# 🏃‍♂️ SPRINT 2

## 📋 1. Información General del Sprint
*   **Duración:** 14 días calendario (10 días laborables de desarrollo).
*   **Fecha de Inicio:** 27/04/2026  
*   **Fecha de Fin:** 09/05/2026
*   **Objetivo del Sprint:** Configuración global, seguridad y gestión inicial del catálogo

---

## 🎯 2. Sprint Backlog (Historias y Tareas)

A continuación se detallan los elementos comprometidos para este Sprint según el Product Backlog.

| ID Elemento | Descripción / Título | Estimación | Tamaño | Subtareas |
| :--- | :--- | :--- | :--- | :--- |
| **ST-201** | [Implementación de inicio de sesión y gestión de tokens] | 4 horas |  Mediano  | - Configurar las clases de autenticación nativas (Token Authentication o JWT) en Django REST Framework (settings.py).<br>- Exponer el endpoint público de login (/api/auth/login/) para recibir credenciales y devolver el token.<br>- Desarrollar en React el contexto de autenticación (AuthContext) que almacene el token recibido en LocalStorage/SessionStorage.<br>- Configurar el interceptor HTTP en el frontend (ej: Axios) para adjuntar automáticamente el header Authorization: Bearer <token> en cada petición. |
| **ST-202** | [Configuración de roles y validación de permisos granulares] | 8 horas |  Largo  | - Crear un script o migración de datos (data migration) que genere los grupos de usuario base (Administrador, Compras, Producción).<br>- Aplicar permisos a nivel de modelo de Django (Ver, Añadir, Modificar, Eliminar) para cada grupo.<br>- Configurar los ViewSets de la API utilizando DjangoModelPermissions para forzar la validación.<br>- En el frontend, implementar renderizado condicional en la barra de navegación para ocultar enlaces a los que el usuario logueado no tiene acceso. |
| **ST-203** | [Desarrollo y optimización de widgets para el Dashboard] | 5 horas |  Mediano  | - Crear una vista de API específica para el dashboard que recupere métricas (usando métodos como Count() o aggregate() de Django ORM).<br>- Optimizar la consulta agregando caché (@method_decorator(cache_page)) si los cálculos de agregación resultan pesados.<br>- Maquetar la interfaz del dashboard en React utilizando tarjetas (Cards) estilizadas para mostrar los números retornados por la API.<br>- Añadir redirección (Links de react-router-dom) en cada widget para navegar a las listas detalladas. |
| **ST-204** | [Implementación de modelo jerárquico (MPTT) para Categorías] | 8 horas |  Largo | - Instalar e integrar la librería django-mptt.<br>- Crear el modelo PartCategory heredando de MPTTModel, configurando el campo parent como ForeignKey a sí mismo (recursivo).<br>- Definir el comportamiento en cascada estricto (utilizando ProtectedError) para impedir borrado de categorías con subcategorías activas.<br>- Crear un serializador recursivo en DRF que permita devolver la estructura de árbol completa o los descendientes de un nodo en una sola petición.<br>- Implementar el componente visual de árbol (Tree View interactivo expandible) en la interfaz gráfica. |


---

## 🔄 3. Seguimiento Diario: Daily Scrum (10 Días)

*Nota: Al ser un sprint de 15 días con fines académicos/simulación, se excluyen los fines de semana, documentando los 10 días hábiles de stand-ups.*


---

## 👀 4. Sprint Review (Revisión)
*   **Resultados:** Se lograron completar exitosamente las Historias de Usuario planificadas para este ciclo. El incremento de software cumple con la definición de terminado (DoD).
*   **Entregable Demostrado:** [Ejemplo: Panel inicial operativo con simulación de métricas e inicio de sesión seguro].
*   **Feedback del Product Owner / Stakeholders:** Funcionalidad aprobada. Se sugiere priorizar mejoras visuales menores en el próximo ciclo.

---

## 🧠 5. Sprint Retrospective (Retrospectiva)

Mapeo de la dinámica del equipo utilizando la estructura clásica de mejora continua:

* * *

# SPRINT 3: Gestión integral del inventario físico

## 1. Información General del Sprint
*   **Duración:** 15 días calendario (10 días laborables de desarrollo).
*   **Fecha de Inicio:** 10/06/2026
*   **Fecha de Fin:** 23/06/2026
*   **Objetivo del Sprint:** Gestión integral del inventario físico

---

## 2. Sprint Backlog (Historias y Tareas)

A continuación se detallan los elementos comprometidos para este Sprint según el Product Backlog.

| ID Elemento | Descripción / Título | Estimación | Tamaño | Subtareas |
| :--- | :--- | :--- | :--- | :--- |
| **ST-301** | Implementación de Modelo, Serializador y Formulario de Registro de Partes | 10 horas | Extra Grande | - Crear el modelo Part en la base de datos de Django junto con su ModelSerializer en la API de DRF.<br>- Incorporar los campos requeridos en el formulario: Nombre, IPN (Internal Part Number), Descripción y Categoría.<br>- Agregar los atributos booleanos del modelo: Es Ensamblaje, Es Componente, Es Comprable y Es Vendible.<br>- Implementar la lógica de validación condicional en el serializador para rechazar IPNs duplicados si la restricción global está activa.<br>- Desarrollar la lógica de backend para la subida y redimensionado automático de las imágenes cargadas de la parte.<br>- Diseñar el componente en React para la vista de detalle de la Parte estructurado a través de pestañas: Parámetros, Stock, BOM y Proveedores. |
| **ST-302** | Configuración de Plantillas y Gestión de Parámetros Técnicos de Partes | 6 horas | Mediano | - Definir los modelos relacionales PartParameterTemplate y PartParameter para estructurar el esquema dinámico de clave-valor.<br>- Desarrollar una API anidada en DRF para dar soporte a la consulta y registro de parámetros técnicos directamente bajo la URL de detalle de la parte.<br>- Implementar los filtros de búsqueda avanzada en el backend de la lista de partes basados en los parámetros técnicos asignados.<br>- Adaptar la interfaz del frontend para desplegar los parámetros asignados a la parte en formato de tabla dentro de su pestaña dedicada. |
| **ST-303** | Estructuración del Árbol de Ubicaciones (Stock Locations) y Generación de QR | 8 horas | Grande | - Desarrollar el modelo StockLocation en Django heredando directamente de la clase MPTTModel.<br>- Implementar métodos o propiedades recursivas en el modelo para calcular dinámicamente cuántos ítems físicos se contienen desde una ubicación raíz hacia abajo.<br>- Integrar una librería de renderizado gráfico en el backend para generar un archivo PDF que contenga el código QR o de barras de la localización física.<br>- Diseñar y estructurar la vista de interfaz en React para mostrar el árbol navegable e interactivo (expandir/colapsar) de las localizaciones. |
| **ST-304** | Registro e Ingreso de Nuevo Stock (Stock Items) | 8 horas | Grande | - Definir el modelo StockItem configurando las claves foráneas obligatorias hacia Part y StockLocation.<br>- Incorporar campos opcionales para control avanzado de almacén: número de serie (serial_number) o número de lote (batch_number).<br>- Programar validadores y reglas lógicas en el modelo backend para impedir de forma estricta el registro de cantidades negativas o menores a cero.<br>- Desarrollar el endpoint específico en el API para la recepción manual de stock independiente de los flujos de órdenes de compra.<br>- Configurar la lógica transaccional para que el conteo consolidado disponible en la cabecera de la Parte se incremente de manera automática tras un registro exitoso. |

> **Vista del Backlog en GitHub Projects:**
> ![Evidencia del Backlog en GitHub](ruta_a_tu_imagen_o_referencia_a_imagen_5e3460.jpg)
> *Captura que muestra el mapeo de Historias de Usuario y Tareas Técnicas dentro del proyecto.*

---

## 3. Seguimiento Diario: Daily Scrum (10 Días)

*Nota: Al ser un sprint de 15 días con fines académicos/simulación, se excluyen los fines de semana, documentando los 10 días hábiles de stand-ups.*


---

## 4. Sprint Review (Revisión)
*   **Resultados:** Se lograron completar exitosamente las Historias de Usuario planificadas para este ciclo. El incremento de software cumple con la definición de terminado (DoD).
*   **Entregable Demostrado:** [Ejemplo: Panel inicial operativo con simulación de métricas e inicio de sesión seguro].
*   **Feedback del Product Owner / Stakeholders:** Funcionalidad aprobada. Se sugiere priorizar mejoras visuales menores en el próximo ciclo.

---

## 5. Sprint Retrospective (Retrospectiva)

Mapeo de la dinámica del equipo utilizando la estructura clásica de mejora continua:

* * *

# SPRINT 4: Gestión de proveedores y abastecimiento

## 1. Información General del Sprint
*   **Duración:** 15 días calendario (10 días laborables de desarrollo).
*   **Fecha de Inicio:** 24/06/2026
*   **Fecha de Fin:** 07/07/2026
*   **Objetivo del Sprint:** Gestión de proveedores y abastecimiento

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

> **Vista del Backlog en GitHub Projects:**
> ![Evidencia del Backlog en GitHub](ruta_a_tu_imagen_o_referencia_a_imagen_5e3460.jpg)
> *Captura que muestra el mapeo de Historias de Usuario y Tareas Técnicas dentro del proyecto.*

---

## 3. Seguimiento Diario: Daily Scrum (10 Días)

*Nota: Al ser un sprint de 15 días con fines académicos/simulación, se excluyen los fines de semana, documentando los 10 días hábiles de stand-ups.*


---

## 4. Sprint Review (Revisión)
*   **Resultados:** Se lograron completar exitosamente las Historias de Usuario planificadas para este ciclo. El incremento de software cumple con la definición de terminado (DoD).
*   **Entregable Demostrado:** [Ejemplo: Panel inicial operativo con simulación de métricas e inicio de sesión seguro].
*   **Feedback del Product Owner / Stakeholders:** Funcionalidad aprobada. Se sugiere priorizar mejoras visuales menores en el próximo ciclo.

---

## 5. Sprint Retrospective (Retrospectiva)

Mapeo de la dinámica del equipo utilizando la estructura clásica de mejora continua:

---

#  SPRINT 5

##  1. Información General del Sprint
*   **Duración:** 15 días calendario (10 días laborables de desarrollo).
*   **Fecha de Inicio:** 08/07/2026  
*   **Fecha de Fin:** 21/07/2026
*   **Objetivo del Sprint:** Manufactura y planificación de producción

---

##  2. Sprint Backlog (Historias y Tareas)

A continuación se detallan los elementos comprometidos para este Sprint según el Product Backlog.

| ID Elemento | Descripción / Título | Estimación | Tamaño | Subtareas |
|---|---|---|---|---|
| **ST-501** | Modelos Base y Máquina de Estados para Órdenes de Compra (PO) | 10 horas | Grande | - Definir el modelo PurchaseOrder con los campos necesarios: Proveedor (FK a Company), Referencia única, Estado (Draft, Placed, Received, Canceled) y Fecha.<br>- Desarrollar el modelo secundario PurchaseOrderLineItem vinculado a la cabecera, incluyendo las relaciones obligatorias hacia SupplierPart y un campo de cantidad.<br>- Programar la lógica en el backend para interceptar la adición de líneas y calcular de forma automática el precio unitario consultando las reglas escalonadas del modelo SupplierPriceBreak.<br>- Implementar un validador o máquina de estados en el modelo PurchaseOrder que restrinja estrictamente los cambios de estado permitidos (ej. impedir pasar de Draft a Received de forma directa).<br>- Configurar los endpoints de la API (DRF) para dar soporte completo a la creación, actualización y consulta de órdenes y sus respectivas líneas. |
| **ST-502** | Integración de Motor de Plantillas y Exportación de Órdenes de Compra a PDF | 6 horas | Mediano | - Configurar e integrar la librería de renderizado HTML a PDF dentro del entorno de ejecución del servidor backend.<br>- Diseñar la plantilla de impresión estructurando la información corporativa, los datos fiscales del proveedor seleccionado, la grilla detallada de ítems y la suma consolidada de totales.<br>- Crear el endpoint especializado GET /api/purchasing/orders/<id>/pdf/ encargado de compilar la data y retornar el flujo binario del archivo PDF.<br>- Adaptar la interfaz del frontend agregando un botón de acción en la vista de detalle de la orden de compra para invocar la generación del reporte. |
| **ST-503** | Endpoint para Recepción Masiva y Transacciones de Entrada de Stock desde PO | 8 horas | Grande | - Diseñar el endpoint POST /api/purchasing/orders/<id>/receive/ dedicado a procesar la recepción unificada de mercancía (receive_po).<br>- Implementar validaciones lógicas estrictas para verificar que la cantidad declarada como recibida no supere bajo ninguna circunstancia el remanente pendiente en la línea de la orden.<br>- Programar el flujo bajo el control de una transacción atómica para que el sistema cree automáticamente los registros correspondientes en el modelo StockItem por cada pieza ingresada.<br>- Añadir lógica automatizada para actualizar el estado general de la cabecera de la PurchaseOrder a "Received" únicamente cuando la totalidad de las líneas se encuentren completadas.<br>- Configurar el sistema para inyectar de forma directa una fila en el historial de trazabilidad (StockItemTracking) vinculando el nuevo stock físico con el identificador de la orden de compra origen. |
| **ST-504** | Definición del Modelo de BOM y Algoritmo Validador de Referencias Circulares (DAG) | 8 horas | Grande | - Definir el modelo relacional BomItem que enlace una Part origen (definida con el flag de ensamblaje) con otra Part componente (hijo), incorporando un campo obligatorio para la cantidad requerida por unidad.<br>- Programar un algoritmo recursivo de inspección de grafos dentro del método de guardado o validación del serializador para rastrear la jerarquía completa.<br>- Configurar restricciones estrictas que impidan que una parte terminada pueda agregarse a sí misma como subcomponente directo o indirecto dentro de su propia cadena de producción.<br>- Maquetar e integrar la interfaz de tabla interactiva dentro de la pestaña "BOM" en la vista de detalle de la Parte en el frontend para gestionar la composición estructural. |
| **ST-505** | Funcionalidad de Importación y Exportación de BOMs mediante Archivos CSV | 6 horas | Mediano | - Crear el endpoint GET /api/parts/<id>/bom/export/ para estructurar los registros de la Lista de Materiales y servirlos en un flujo de archivo CSV descargable.<br>- Implementar el endpoint de recepción POST /api/parts/<id>/bom/import/ configurado para parsear archivos planos y mapear los componentes mediante su identificador interno (IPN) o nombre.<br>- Asegurar que el método de importación masiva se ejecute envuelto en una transacción atómica de base de datos para garantizar consistencia total si una línea falla.<br>- Integrar el algoritmo validador de árboles acíclicos (desarrollado en ST-504) dentro del proceso de importación masiva para comprobar la validez de toda la estructura antes del guardado final.<br>- Diseñar el cuadro de diálogo y los botones de acción para la carga y descarga de archivos en la interfaz de usuario del catálogo de componentes. |

---


##  3. Seguimiento Diario: Daily Scrum (10 Días)

*Nota: Al ser un sprint de 15 días con fines académicos/simulación, se excluyen los fines de semana, documentando los 10 días hábiles de stand-ups.*


---

##  4. Sprint Review (Revisión)
*   **Resultados:** Se lograron completar exitosamente las Historias de Usuario planificadas para este ciclo. El incremento de software cumple con la definición de terminado (DoD).
*   **Entregable Demostrado:** [Ejemplo: Panel inicial operativo con simulación de métricas e inicio de sesión seguro].
*   **Feedback del Product Owner / Stakeholders:** Funcionalidad aprobada. Se sugiere priorizar mejoras visuales menores en el próximo ciclo.

---

##  5. Sprint Retrospective (Retrospectiva)

Mapeo de la dinámica del equipo utilizando la estructura clásica de mejora continua:

* * *

#  SPRINT 6:

##  1. Información General del Sprint
*   **Duración:** 15 días calendario (10 días laborables de desarrollo).
*   **Fecha de Inicio:** 22/07/2026  
*   **Fecha de Fin:** 04/08/2026
*   **Objetivo del Sprint:** Producción final, ventas y automatización CI/CD

---

##  2. Sprint Backlog (Historias y Tareas)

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

##  3. Seguimiento Diario: Daily Scrum (10 Días)

*Nota: Al ser un sprint de 15 días con fines académicos/simulación, se excluyen los fines de semana, documentando los 10 días hábiles de stand-ups.*


---

##  4. Sprint Review (Revisión)
*   **Resultados:** Se lograron completar exitosamente las Historias de Usuario planificadas para este ciclo. El incremento de software cumple con la definición de terminado (DoD).
*   **Entregable Demostrado:** [Ejemplo: Panel inicial operativo con simulación de métricas e inicio de sesión seguro].
*   **Feedback del Product Owner / Stakeholders:** Funcionalidad aprobada. Se sugiere priorizar mejoras visuales menores en el próximo ciclo.

---

##  5. Sprint Retrospective (Retrospectiva)

Mapeo de la dinámica del equipo utilizando la estructura clásica de mejora continua:

* * *

# 🏃‍♂️ SPRINT X: [Nombre del Sprint]

## 📋 1. Información General del Sprint
*   **Duración:** 15 días calendario (10 días laborables de desarrollo).
*   **Fecha de Inicio:** DD/MM/2026  
*   **Fecha de Fin:** DD/MM/2026
*   **Objetivo del Sprint:** [Ejemplo: Configuración global, seguridad de accesos y estructura base del catálogo]

---

## 🎯 2. Sprint Backlog (Historias y Tareas)

A continuación se detallan los elementos comprometidos para este Sprint según el Product Backlog.

| ID Elemento | Descripción / Título | Estimación | Tamaño | Subtareas |
| :--- | :--- | :--- | :--- | :--- |
| **ST-X01** | [Título de la Tarea Técnica vinculada] | X horas | Mediano | <ul><li>Tarea técnica backend</li><li>Tarea técnica frontend</li></ul> |
| **ST-X02** | [Título de la Tarea Técnica vinculada] | X horas | Pequeño | <ul><li>Diseñar componente UI</li><li>Escribir pruebas unitarias</li></ul> |

> 📷 **Vista del Backlog en GitHub Projects:**
> ![Evidencia del Backlog en GitHub](ruta_a_tu_imagen_o_referencia_a_imagen_5e3460.jpg)
> *Captura que muestra el mapeo de Historias de Usuario y Tareas Técnicas dentro del proyecto.*

---

## 🔄 3. Seguimiento Diario: Daily Scrum (10 Días)

*Nota: Al ser un sprint de 15 días con fines académicos/simulación, se excluyen los fines de semana, documentando los 10 días hábiles de stand-ups.*


---

## 👀 4. Sprint Review (Revisión)
*   **Resultados:** Se lograron completar exitosamente las Historias de Usuario planificadas para este ciclo. El incremento de software cumple con la definición de terminado (DoD).
*   **Entregable Demostrado:** [Ejemplo: Panel inicial operativo con simulación de métricas e inicio de sesión seguro].
*   **Feedback del Product Owner / Stakeholders:** Funcionalidad aprobada. Se sugiere priorizar mejoras visuales menores en el próximo ciclo.

---

## 🧠 5. Sprint Retrospective (Retrospectiva)

Mapeo de la dinámica del equipo utilizando la estructura clásica de mejora continua:


