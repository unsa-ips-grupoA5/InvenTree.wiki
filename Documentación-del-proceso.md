# Informe de Simulación: Implementación del Marco Scrum en el Proyecto InvenTree

Asumir la responsabilidad de un sistema ERP robusto y maduro como InvenTree representó un desafío único para nosotros como equipo de estudiantes. Al no construir el software desde cero, nuestra simulación no se basó en "escribir código nuevo a ciegas", sino en ejecutar un proceso de **ingeniería inversa funcional y operativa**. Nos pusimos en la piel del equipo oficial de desarrollo, implementando el marco de trabajo ágil Scrum para gestionar el despliegue, análisis, integración continua y auditoría del producto.

A continuación, se detalla exhaustivamente cómo llevamos este proceso de la teoría a la práctica, abarcando desde la concepción del flujo de trabajo hasta la ejecución de nuestro tercer Sprint actual.

---

## 1. Fase Cero: El "Fork" y la Estrategia de Ingeniería Inversa

Antes de iniciar oficialmente con Scrum, necesitábamos un entorno de trabajo propio. El proceso práctico comenzó realizando un **Fork del repositorio oficial de InvenTree** en GitHub hacia la organización de nuestro equipo. Esto nos dio control total sobre el código fuente, las ramas (*branches*) y la configuración de GitHub Actions para nuestro pipeline CI/CD, sin afectar el proyecto original.

### ¿Cómo creamos las Historias de Usuario si el producto ya existía?
Aquí radicó el núcleo de nuestra simulación. En lugar de imaginar requerimientos en el aire, nuestro Product Owner analizó la interfaz y la documentación de InvenTree. A partir de las funcionalidades existentes (módulos de inventario, compras, manufactura), aplicó ingeniería inversa para redactar las Historias de Usuario (HU). 

Nos preguntamos: *¿Qué necesidad de negocio originó esta pantalla o este botón?* Así, desglosamos el sistema completo en el **Product Backlog** que sirvió como nuestra hoja de ruta. Las tareas técnicas no consistieron en "crear" la función, sino en:
1. Configurar y desplegar esa funcionalidad en nuestros entornos locales.
2. Analizar el código y la arquitectura de dicha función (Django/React).
3. Diseñar pruebas y flujos de integración continua (CI/CD) para esa parte del sistema.
4. Documentar técnicamente su funcionamiento.

---

## 2. Implementación de la estructura Scrum (El modelo 3-5-3)

Adaptamos el framework Scrum estrictamente a nuestro contexto estudiantil, respetando sus pilares de Transparencia, Inspección y Adaptación.

### Los 3 Roles
* **Product Owner (PO):** Asumió el rol de cliente y analista de negocio. Fue el encargado de explorar InvenTree, redactar las HU en el Product Backlog y priorizarlas según la lógica de un despliegue incremental (ej. no podemos tener historias de ventas si primero no hay historias de creación de usuarios e inventario base).
* **Scrum Master (SM):** Actuó como facilitador. Configuró el tablero Kanban en GitHub Projects, aseguró que los Sprints duraran exactamente dos semanas, eliminó bloqueos (por ejemplo, cuando alguien tenía problemas con Docker) y guio las ceremonias.
* **Developers (Equipo de Desarrollo):** El resto del equipo. Nos encargamos de tomar las tareas del Sprint Backlog, levantar los contenedores, ejecutar las migraciones, auditar el código fuente y configurar los flujos de trabajo automatizados.

### Los 3 Artefactos
1. **Product Backlog:** Nuestro listado maestro priorizado en GitHub Projects, nacido del análisis funcional de InvenTree.
2. **Sprint Backlog:** Las tareas específicas (ST-101, ST-102, etc.) comprometidas para cada iteración de dos semanas.
3. **El Incremento:** Al final de cada Sprint, nuestro "incremento" no era código nuevo, sino **entornos funcionales desplegados, pipelines CI/CD ejecutándose exitosamente y módulos del ERP completamente auditados, configurados y documentados**.

---

## 3. Dinámica de los Eventos (Las 5 Ceremonias en la práctica)

### Sprint Planning (Planificación)
El primer día de cada Sprint, realizábamos una reunión de 1 a 2 horas. El PO presentaba las Historias de Usuario de mayor prioridad. El equipo de desarrollo las analizaba y estimaba el esfuerzo (usando *Planning Poker* adaptado a horas de trabajo estudiantil). Luego, dividíamos la HU en tareas técnicas concretas y las asignábamos en el tablero de GitHub.

### Daily Scrum (Reuniones Diarias)
Para mantener el ritmo del proyecto en paralelo a nuestras clases, establecimos los **Daily Scrums virtuales**. 
* **Formato:** Nos conectábamos mediante un canal de voz en Discord (o Google Meet) estrictamente por 15 minutos, usualmente al final del día (ej. 8:00 PM).
* **Dinámica:** El Scrum Master compartía la pantalla con el tablero Kanban. Cada miembro respondía las 3 preguntas clásicas:
  1. *¿Qué hice ayer para ayudar al objetivo del Sprint?* (Ej: "Ayer logré levantar el contenedor de PostgreSQL").
  2. *¿Qué haré hoy?* (Ej: "Hoy revisaré el modelo MPTT de las categorías").
  3. *¿Hay algún impedimento?* (Ej: "Tengo un conflicto de dependencias con las librerías de Python").
Esta práctica fue vital para evitar que el trabajo se acumulara para el final del Sprint.

### Sprint Review (Revisión)
Al finalizar las dos semanas, presentábamos el "Incremento". Al ser una simulación, la demostración consistía en compartir pantalla mostrando el sistema InvenTree corriendo en local, ejecutando el flujo de la historia de usuario aprobada, y demostrando cómo las GitHub Actions pasaban las pruebas correctamente tras nuestros *commits*.

### Sprint Retrospective (Retrospectiva)
Inmediatamente después de la Review, el equipo tenía una charla sincera (usando herramientas como Miro o un documento compartido) sobre nuestras dinámicas grupales. Evaluábamos qué funcionó (ej. "La comunicación en Discord es rápida"), qué salió mal (ej. "Subestimamos el tiempo que tomaba entender la arquitectura de Django") y qué mejoraríamos para el próximo Sprint.

---

## 4. Ejecución del Cronograma: Del Fork a la Actualidad

Aterrizando la planificación a nuestra línea de tiempo real, así se desarrolló nuestro avance:

### Sprint 1: Análisis e Infraestructura Base (13 de mayo – 26 de mayo)
* **El Reto:** Nadie en el equipo conocía a fondo InvenTree ni cómo desplegarlo.
* **Implementación:** El Scrum Master configuró el GitHub Project con las columnas (Product Backlog, Sprint Backlog, In Progress, Review, Done).
* **Ejecución:** Nos centramos en tareas habilitadoras. Logramos hacer el fork, instalar las dependencias, crear el archivo `docker-compose.yml` y levantar el servidor local. Además, se configuró el primer pipeline de CI/CD para ejecutar *linters* (verificación de calidad de código).
* **Resultado:** Un entorno de desarrollo estandarizado para todos los miembros del equipo y la arquitectura base documentada.

### Sprint 2: Seguridad, Accesos y Estructura MPTT (27 de mayo – 9 de junio)
* **El Reto:** Simular la implementación del core del sistema (Roles y Categorías).
* **Implementación:** El PO seleccionó las Historias US-01, US-02 y US-03. El equipo se dividió las tareas técnicas.
* **Ejecución:** En lugar de programar el login, auditamos cómo InvenTree maneja los tokens de autenticación. Generamos datos de prueba (*seeds*) creando grupos de usuarios (Administrador, Ventas, Almacén) y validamos que los permisos restringieran correctamente el acceso a las URLs de la API. Analizamos e hicimos pruebas sobre el modelo jerárquico de categorías (MPTT).
* **Resultado:** Sistema con control de accesos funcional y la estructura de categorías de inventario probada y documentada.

### Sprint 3: Gestión Integral de Componentes (10 de junio – 23 de junio) [SPRINT ACTUAL]
* **Estado Actual:** Nos encontramos en los últimos días de este Sprint. 
* **El Reto:** Abordar el corazón del ERP: El catálogo de Partes y el Stock Físico (US-04 a US-07).
* **Implementación en curso:** En nuestros Daily Scrums actuales, estamos reportando la validación del CRUD de Partes. Estamos simulando el ingreso de inventario inicial, creando ubicaciones físicas virtuales y generando etiquetas con códigos QR desde el sistema local.
* **Pruebas:** Los *Developers* están escribiendo scripts automatizados y pruebas de integración propias para verificar que las transacciones atómicas de InvenTree no permitan stock negativo, empujando este código a nuestras ramas funcionales y observando cómo el CI/CD en GitHub las procesa.
