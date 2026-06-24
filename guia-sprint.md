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
| **ST-101** | [Configuración del entorno de desarrollo local y base de datos] | 5 horas | Largo | <ul><li>Clonar el repositorio del proyecto.</li><li>Configurar el entorno virtual de Python (venv) e instalar las dependencias de requirements.txt</li><li>Crear el archivo .env configurando las variables de acceso a PostgreSQL local</li><li>Ejecutar el comando python manage.py migrate para generar el esquema de la base de datos</li><li>Crear el superusuario administrador inicial (createsuperuser).</li></ul> |
| **ST-102** | [Configuración de Docker y Docker Compose para entornos] | 8 horas | Largo | <ul><li>Crear o adaptar el Dockerfile para la imagen de backend (Django).</li><li>Construir el archivo docker-compose.yml declarando los servicios: web (Django), db (PostgreSQL) y redis (Caché/Workers).</li><li>Mapear los volúmenes para asegurar la persistencia de datos de PostgreSQL y los archivos estáticos/multimedia (media/, static/).</li><li>Configurar el puente de red (network) entre contenedores.</li></ul> |
| **ST-103** | [Configuración del pipeline CI/CD en GitHub Actions] | 5 horas | Mediano | <ul><li>Crear la estructura de directorios .github/workflows/.</li><li>Escribir el archivo ci.yml configurando los triggers para push y pull_request hacia la rama main.</li><li>Añadir los pasos (steps) para levantar un servicio de PostgreSQL efímero en la ejecución del Action.</li><li>Configurar el paso de ejecución de pruebas unitarias (pytest) y verificación de estilo (flake8 / black).</li><li>Configurar en los ajustes del repositorio de GitHub la regla de bloqueo de merge si el Action falla.</li></ul> |
| **ST-104** | [Análisis arquitectónico y documentación de API y React] | 3 horas | Pequeño | <ul><li>Analizar el registro de URLs raíz del backend para identificar la versión y base de la API REST (/api/v1/...).</li><li>Documentar en la Wiki del proyecto la estructura de los ModelSerializers utilizados en Django REST Framework.</li><li>Identificar y documentar el punto de entrada y enrutamiento del frontend en React (react-router-dom).</li><li>Generar un pequeño diagrama o lista de directrices técnicas para los desarrolladores.</li></ul> 


> 📷 **Vista del Backlog en GitHub Projects:**
> ![Evidencia del Backlog en GitHub](ruta_a_tu_imagen_o_referencia_a_imagen_5e3460.jpg)
> *Captura que muestra el mapeo de Historias de Usuario y Tareas Técnicas dentro del proyecto.*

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

* * *

# 🏃‍♂️ SPRINT 3: [Nombre del Sprint]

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

* * *

# 🏃‍♂️ SPRINT 4: [Nombre del Sprint]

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
| **ST-501** | Modelos Base y Máquina de Estados para Órdenes de Compra | 10 horas | Grande | - Definir modelo PurchaseOrder<br>- Crear PurchaseOrderLineItem<br>- Calcular precios por SupplierPriceBreak<br>- Implementar máquina de estados<br>- Crear API CRUD de órdenes |
| **ST-502** | Generación de PDF de Órdenes de Compra | 6 horas | Mediano | - Integrar WeasyPrint<br>- Diseñar plantilla HTML<br>- Crear endpoint PDF<br>- Botón en frontend |
| **ST-503** | Recepción Masiva de Stock desde Purchase Order | 8 horas | Grande | - Crear endpoint receive_po<br>- Validar cantidades recibidas<br>- Transacción atómica<br>- Actualizar StockItem<br>- Actualizar estado PO<br>- Registrar StockItemTracking |
| **ST-504** | Modelo BOM y Validación de Ciclos (DAG) | 8 horas | Grande | - Crear modelo BomItem<br>- Validación de grafos acíclicos<br>- Prevenir referencias circulares<br>- UI tabla BOM en frontend |
| **ST-505** | Importación y Exportación de BOM en CSV | 6 horas | Mediano | - Endpoint export CSV<br>- Endpoint import CSV<br>- Transacción atómica<br>- Integrar validador ST-504<br>- UI carga/descarga archivos |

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


