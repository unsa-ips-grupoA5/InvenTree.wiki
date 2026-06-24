# Informe de Simulación: Implementación del Marco Scrum en el Proyecto InvenTree

Asumir la responsabilidad de un sistema ERP robusto y maduro como InvenTree representó un desafío único para nosotros como equipo de estudiantes. Al no construir el software desde cero, nuestra simulación no se basó en "escribir código nuevo a ciegas", sino en ejecutar un proceso de **ingeniería inversa funcional y operativa**. Nos pusimos en la piel del equipo oficial de desarrollo, implementando el marco de trabajo ágil Scrum para gestionar el despliegue, análisis, integración continua y auditoría del producto.

A continuación, se detalla exhaustivamente cómo llevamos este proceso de la teoría a la práctica, abarcando desde la concepción del flujo de trabajo hasta la ejecución de nuestro tercer Sprint actual.


---

## 1. Implementación de la estructura Scrum (El modelo 3-5-3)

Adaptamos el framework Scrum estrictamente a nuestro contexto estudiantil, respetando sus pilares de Transparencia, Inspección y Adaptación.

### Los 3 Roles
* **Product Owner (PO):** Asumió el rol de cliente y analista de negocio. Fue el encargado de explorar InvenTree, redactar las HU en el Product Backlog y priorizarlas según la lógica de un despliegue incremental (ej. no podemos tener historias de ventas si primero no hay historias de creación de usuarios e inventario base).
* **Scrum Master (SM):** Actuó como facilitador. Configuró el tablero Kanban en GitHub Projects, aseguró que los Sprints duraran exactamente dos semanas, eliminó bloqueos (por ejemplo, cuando alguien tenía problemas con Docker) y guio las ceremonias.
* **Developers (Equipo de Desarrollo):** El resto del equipo. Nos encargamos de tomar las tareas del Sprint Backlog, levantar los contenedores, ejecutar las migraciones, auditar el código fuente y configurar los flujos de trabajo automatizados.

* **Product Owner (PO):** [Ingresar Nombre del Alumno]
  > Es el encargado de analizar las necesidades del sistema, definir las Historias de Usuario (HU) a partir de la interfaz de InvenTree, priorizar el Product Backlog y maximizar el valor del producto que entregamos.
* **Scrum Master (SM):** [Ingresar Nombre del Alumno]
  > Facilita los eventos de Scrum, asegura que el equipo siga las prácticas ágiles, elimina nuestros bloqueos técnicos (como errores de entorno o dependencias) y administra el tablero Kanban en GitHub Projects.
* **Developers (Equipo de Desarrollo):** 
  > * Desarrollador 1: [Ingresar Nombre del Alumno]
  > * Desarrollador 2: [Ingresar Nombre del Alumno]
  > * Desarrollador 3: [Ingresar Nombre del Alumno]
  > Somos los responsables de construir el Incremento. Tomamos las Historias de Usuario, las desglosamos en tareas técnicas, configuramos los entornos, escribimos los tests y aseguramos la integración continua.


### Los 3 Artefactos
1. **Product Backlog:** Nuestro listado maestro priorizado en GitHub Projects, nacido del análisis funcional de InvenTree.
2. **Sprint Backlog:** Las tareas específicas (ST-101, ST-102, etc.) comprometidas para cada iteración de dos semanas.
3. **El Incremento:** Al final de cada Sprint, nuestro "incremento" no era código nuevo, sino **entornos funcionales desplegados, pipelines CI/CD ejecutándose exitosamente y módulos del ERP completamente auditados, configurados y documentados**.

---

## 2. Artefactos 

### Product BackLog (Planificación)


### Sprint Planning (Planificación)


---

## 4. Ejecución del Cronograma: Del Fork a la Actualidad

