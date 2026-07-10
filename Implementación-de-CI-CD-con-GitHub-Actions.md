# Implementación de CI/CD con GitHub Actions

## 1. Introducción
En el desarrollo de software moderno y bajo el marco de las metodologías ágiles (Scrum), la velocidad de entrega de un incremento de producto y el mantenimiento de la estabilidad del sistema son pilares críticos. A medida que un equipo integra código de forma frecuente durante un Sprint, el riesgo de introducir errores de sintaxis, conflictos en las bases de datos o fallos de dependencias aumenta exponencialmente.

El presente documento detalla la estrategia de **Integración Continua y Despliegue Continuo (CI/CD)** aplicada sobre el repositorio del sistema de gestión de inventarios **InvenTree**. A diferencia de una simulación superficial, el equipo optó por construir un pipeline que genera y publica una **imagen Docker real y funcional** del sistema, replicando (con ajustes necesarios para un entorno académico) el comportamiento del pipeline oficial de producción.

### Objetivos Principales:
* **Automatizar la Validación:** Minimizar la necesidad de revisiones manuales repetitivas mediante la ejecución de flujos automáticos ante cada integración (`push`).
* **Automatizar el Empaquetado y Publicación:** Construir la imagen Docker de InvenTree y publicarla en un registro de contenedores (GitHub Container Registry) de forma automática, sin depender de credenciales privadas de la organización InvenTree.
* **Adaptación Académica:** Analizar la arquitectura DevOps robusta e industrial de un entorno real para diseñar, en consecuencia, un pipeline simplificado pero **funcional de extremo a extremo** (`simulacion-cicd Pipeline`), capaz de generar un artefacto desplegable real.

---
## 2. Infraestructura DevOps encontrada
Basado en la configuración de las variables de entorno (`env`), la infraestructura y los pasos (`steps`) observados en los archivos de configuración de InvenTree, el ecosistema tecnológico que compone este proyecto se compone de:

* **Lenguaje de Programación:** Python (versión `3.12`/`3.14` según el workflow, y `3.11` en nuestro entorno de linting académico).
* **Framework Base:** Django, con motor de base de datos configurable (PostgreSQL en producción, SQLite para pruebas/desarrollo).
* **Frontend:** React + Vite, compilado con Node.js/Yarn e incluido como archivos estáticos dentro de la imagen de producción.
* **Servidor de Aplicación:** Gunicorn, ejecutado sobre la imagen de producción final.
* **Herramientas de Automatización:** `invoke` (Python Invoke), utilizado para tareas de desarrollo, migraciones y compilación de traducciones.
* **Dependencias del Sistema Operativo:** `gettext`, `weasyprint`, `libpango-1.0-0`, `libcairo2`, entre otras, requeridas para generación de PDFs e internacionalización.
* **Contenerización:** Docker multi-stage (`contrib/container/Dockerfile`), con targets diferenciados para desarrollo (`dev`) y producción (`production`).

---

## 3. Análisis de workflows existentes
A continuación, se presenta el análisis técnico del repositorio original de InvenTree. Este mapeo identifica las automatizaciones, disparadores y tareas clave que controlan el ciclo de vida del desarrollo antes de proponer nuestra versión adaptada:

| Elemento / Workflow | Triggers (Cuándo se ejecutan) | Jobs Principales | Qué Automatizan / Propósito |
| :--- | :--- | :--- | :--- |
| **`check_translations.yaml`** | `push` o `pull_request` enfocados en la rama de internacionalización `l10`. | `check` (en entorno `ubuntu-latest`). | Valida que las traducciones del frontend y backend no tengan duplicados y comprueba que las migraciones de base de datos sigan la estructura correcta. |
| **`backport.yaml`** | `pull_request_target` al etiquetar (`labeled`) o cerrar (`closed`) un PR. | `backport` (requiere permisos de escritura de código y PRs). | Automatiza el "cherry-pick" o copia de cambios aprobados en la rama principal hacia ramas estables previas utilizando etiquetas como `backport-to-`. |
| **`ci.yml`** | Generalmente `push` o `pull_request` a `main`/`develop`. | `test`, `lint`, `coverage`. | Es el núcleo de la Integración Continua. Instala dependencias, corre la suite de pruebas unitarias y reporta la calidad del código. |
| **`docker.yaml`** | Push a `master`, publicación de release, o PR a `master`. | `paths-filter`, `build`, `migration_test`, `publish`. | Construye y prueba la imagen Docker de producción y desarrollo; el job `publish` la firma (cosign) y la sube a Docker Hub y GHCR usando infraestructura de build acelerado (Depot.dev). |
| **`qc_checks.yaml`** | Eventos de Pull Request o Pushes de código. | `linter`, `flake8`, `black`. | Control de Calidad estricto (Quality Control). Analiza el estilo del código para que se ajuste a los estándares PEP 8 de Python. |
| **`release.yaml`** | Creación de un nuevo Tag o versión (`v*.*.*`). | `publish-release`. | Automatiza la creación de notas de lanzamiento y empaquetado final para los usuarios. |
| **`scorecard.yaml`** | Automatizado / Calendarizado (`cron`). | `analyze`. | Analiza la seguridad de la cadena de suministro del repositorio bajo el estándar de OpenSSF Scorecard. |
| **`stale.yaml`** | Tarea cron programada diariamente. | `stale`. | Revisa issues o PRs inactivos para marcarlos como obsoletos o cerrarlos automáticamente si la comunidad no responde. |

---

## 4. Arquitectura del pipeline

### 4.1 Reporte técnico: Análisis del Workflow de CD Original (`docker.yaml`)
Se auditó en detalle el job `publish` del workflow original y se identificaron dos bloqueos concretos, no solo teóricos:

1. **Login a Docker Hub condicional pero incompleto:** el workflow verifica si existe el secreto `DOCKER_USERNAME` y omite el login si no está presente — este paso no rompe el pipeline en un fork.
2. **Dependencia real de infraestructura Enterprise:** el job usa `depot/setup-action` y `depot/build-push-action`, apuntando a un proyecto de Depot.dev (`jczzbjkk68`) que pertenece exclusivamente a la organización InvenTree. Este servicio requiere un token privado (`DEPOT_TOKEN`) inexistente en cualquier fork, y **es aquí donde el pipeline original efectivamente falla** al intentar publicar.

### 4.2 Decisión de diseño
En lugar de simular el empaquetado con mensajes de consola (`echo "Simulando..."`), el equipo decidió **construir y publicar una imagen Docker real**, evitando el bloqueo anterior de una forma simple: publicando hacia el **namespace propio del equipo** en GitHub Container Registry (`ghcr.io/unsa-ips-grupoa5/inventree`) en lugar del namespace oficial de InvenTree. Esto permite usar el token automático `secrets.GITHUB_TOKEN` que GitHub Actions provee sin configuración adicional, sin depender de Depot ni de credenciales de Docker Hub.

### Comparativa de Arquitecturas
* **Pipeline Original (Producción):** Más de 10 workflows interconectados, incluyendo build multi-arquitectura acelerado por Depot, firma criptográfica con `cosign`, publicación en dos registries simultáneos, y auditorías de seguridad automatizadas.
* **Pipeline Propuesto (Académico — `simulacion-cicd.yaml`):** Dos fases lineales: **Integración Continua** (linting con Flake8) y **Despliegue Continuo real** (build + push de la imagen oficial de producción de InvenTree hacia un registro propio), sin firma ni multi-arquitectura, pero con un artefacto Docker genuino y ejecutable al final.

### Flujo de Ejecución Lógica del Pipeline Implementado
1. **Disparador (Trigger):** Se activa ante cualquier `push` a la rama `develop`.
2. **Fase 1 — Integración Continua (`integracion-continua`):** Descarga el código, configura Python 3.11 y ejecuta `flake8` sobre `src/backend/` para detectar errores de sintaxis críticos (`E9`, `F63`, `F7`, `F82`).
3. **Condición de bloqueo:** el job `despliegue-continuo` declara `needs: integracion-continua`, por lo que **no se ejecuta si la validación de código falla**.
4. **Fase 2 — Despliegue Continuo (`despliegue-continuo`):**
   - Configura Docker Buildx.
   - Se autentica en `ghcr.io` usando `secrets.GITHUB_TOKEN` (automático, sin configuración manual).
   - Construye la imagen usando el **Dockerfile oficial de producción de InvenTree** (`contrib/container/Dockerfile`, `target: production`), que compila el backend Django, el frontend React/Vite y todas las dependencias del sistema.
   - Publica la imagen como `ghcr.io/unsa-ips-grupoa5/inventree:latest`.

```yaml
name: Simulación CI/CD - InvenTree

on:
  push:
    branches: [ "develop" ]

jobs:
  # FASE 1: INTEGRACIÓN CONTINUA (Validación y Calidad de Código)
  integracion-continua:
    runs-on: ubuntu-latest
    steps:
      - name: Descargar Código Fuente
        uses: actions/checkout@v4

      - name: Configurar Python
        uses: actions/setup-python@v5
        with:
          python-cache-dependency-path: 'src/backend/requirements.txt'
          python-version: '3.11'

      - name: Validar Indentación y Estilo de Código (Flake8)
        run: |
          pip install flake8
          flake8 src/backend/ --count --select=E9,F63,F7,F82 --ignore=F824 --show-source --statistics

  # FASE 2: DESPLIEGUE CONTINUO (Construcción Docker real y Publicación)
  despliegue-continuo:
    needs: integracion-continua
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write

    steps:
      - name: Descargar Código Fuente
        uses: actions/checkout@v4

      - name: Configurar Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Autenticar en GitHub Packages (GHCR)
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Compilar Imagen Docker Oficial y Publicar en GitHub Packages
        uses: docker/build-push-action@v5
        with:
          context: .
          file: ./contrib/container/Dockerfile
          target: production
          push: true
          tags: ghcr.io/unsa-ips-grupoa5/inventree:latest
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

---

## 5. Implementación realizada

### 5.1 Procedimiento de Implementación Paso a Paso

**Paso 1 — Análisis del repositorio original.** Se inspeccionó `.github/workflows/docker.yaml`, identificando los jobs `build`, `migration_test` y `publish`, y las herramientas involucradas en cada uno.

**Paso 2 — Identificación de limitaciones académicas.** Se confirmó, ejecutando el workflow en el fork, que el job `publish` fallaba concretamente por la ausencia del token de Depot.dev, no solo por una suposición teórica.

**Paso 3 — Primer intento: Dockerfile propio simplificado.** Se construyó un `Dockerfile` minimalista (`FROM python:3.11-slim`, instalación manual de `requirements.txt`, `manage.py runserver`). Este intento reveló limitaciones importantes al probarlo:
- Faltaban librerías del sistema necesarias para `weasyprint` y `Pillow`.
- No se generaba el frontend React/Vite (la interfaz quedaba incompleta).
- No se ejecutaban migraciones de base de datos automáticamente.
- La configuración (`config.yaml`) no era detectada por InvenTree sin variables de entorno explícitas.

**Paso 4 — Adopción del Dockerfile oficial de producción.** Ante las limitaciones anteriores, se decidió usar directamente `contrib/container/Dockerfile` del proyecto original, apuntando el workflow al `target: production`. Esto resolvió automáticamente la compilación del frontend y la inclusión de dependencias del sistema, a cambio de un tiempo de build considerablemente mayor (compilación de Node/Yarn incluida).

**Paso 5 — Publicación en registro propio.** Se configuró el workflow para publicar en `ghcr.io/unsa-ips-grupoa5/inventree`, namespace propio del equipo, evitando así cualquier dependencia de credenciales de la organización InvenTree.

**Paso 6 — Despliegue y prueba local del contenedor.** Se documentó y validó la secuencia completa de comandos Docker necesarios para levantar la aplicación desde la imagen publicada, incluyendo pasos que el Dockerfile oficial **no realiza automáticamente**:

```bash
# 1. Descargar la imagen
docker pull ghcr.io/unsa-ips-grupoa5/inventree:latest

# 2. Crear volumen persistente
docker volume create inventree_data

# 3. Migraciones + archivos estáticos (frontend)
docker run --rm -v inventree_data:/home/inventree/data \
  -e INVENTREE_DB_ENGINE=sqlite3 \
  -e INVENTREE_DB_NAME=/home/inventree/data/database.sqlite3 \
  -e INVENTREE_SITE_URL=http://localhost:8080 \
  -e INVENTREE_ADMIN_USER=admin \
  -e INVENTREE_ADMIN_PASSWORD=admin123 \
  -e INVENTREE_ADMIN_EMAIL=admin@example.com \
  ghcr.io/unsa-ips-grupoa5/inventree:latest \
  sh -c "python3 src/backend/InvenTree/manage.py migrate --noinput && python3 src/backend/InvenTree/manage.py collectstatic --noinput"

# 4. Cargar datos de prueba (fixtures oficiales de InvenTree)
docker run --rm -v inventree_data:/home/inventree/data \
  -e INVENTREE_DB_ENGINE=sqlite3 \
  -e INVENTREE_DB_NAME=/home/inventree/data/database.sqlite3 \
  -e INVENTREE_SITE_URL=http://localhost:8080 \
  ghcr.io/unsa-ips-grupoa5/inventree:latest \
  python3 src/backend/InvenTree/manage.py loaddata build company price_breaks supplier_part order bom category params part test_templates location stock_tests stock users

# 5. Levantar el servidor
docker run -d --name inventree-test -p 8080:8000 -v inventree_data:/home/inventree/data \
  -e INVENTREE_DB_ENGINE=sqlite3 \
  -e INVENTREE_DB_NAME=/home/inventree/data/database.sqlite3 \
  -e INVENTREE_SITE_URL=http://localhost:8080 \
  -e INVENTREE_ADMIN_USER=admin \
  -e INVENTREE_ADMIN_PASSWORD=admin123 \
  -e INVENTREE_ADMIN_EMAIL=admin@example.com \
  ghcr.io/unsa-ips-grupoa5/inventree:latest

# 6. Verificar
docker logs inventree-test
```

**Paso 7 — Prueba de extremo a extremo del ciclo CI/CD.** Para validar que el pipeline realmente refleja los cambios de código, se modificó el componente `src/frontend/src/components/dashboard/DashboardMenu.tsx` (texto del encabezado del dashboard), se hizo `push` a `develop`, se esperó la ejecución automática del workflow, y se repitió el despliegue local (`docker pull` + recreación del contenedor + `collectstatic --clear`), confirmando visualmente el cambio en el navegador.

**Paso 8 — Gestión de acceso al paquete.** Se identificó que, por política de la organización `unsa-ips-grupoA5`, los paquetes de GHCR no pueden hacerse públicos (opción deshabilitada por el administrador de la organización). Como alternativa, se documentó el flujo de autenticación mediante Personal Access Token (`read:packages`) para que los colaboradores puedan descargar la imagen privada.

---

## 6. Evidencias

*(Reemplazar los siguientes marcadores con capturas de pantalla propias del proceso ya ejecutado)*

### A. Ejecución exitosa del workflow
- Captura de la pestaña **Actions**, mostrando ambos jobs (`integracion-continua` y `despliegue-continuo`) en estado exitoso (✅) tras un `push` a `develop`.
- Captura del log del job `despliegue-continuo`, mostrando el paso `docker/build-push-action` completando la publicación en `ghcr.io/unsa-ips-grupoa5/inventree:latest`.

### B. Publicación del paquete
- Captura de la sección **Packages** del repositorio/organización, mostrando la imagen `inventree` con su tag `latest` y fecha de publicación reciente.

### C. Despliegue local y verificación funcional
- Captura de terminal (`cmd`) ejecutando `docker pull`, `docker run` y `docker logs`, mostrando el arranque exitoso de Gunicorn.
- Captura del navegador en `http://localhost:8080/web`, mostrando el Dashboard de InvenTree con datos de prueba cargados (partes, categorías, stock).
- Captura del mismo Dashboard **después** del cambio de código, mostrando el texto modificado en el encabezado (evidencia del ciclo CI/CD completo: código → push → build → despliegue → cambio visible).

---

## 7. Resultados
La implementación del pipeline `simulacion-cicd Pipeline` produjo un artefacto real y verificable, no una simulación de consola:

* **Publicación real de imagen Docker:** el equipo logró construir y publicar la imagen de producción oficial de InvenTree (backend Django + frontend React compilado) sin depender de las credenciales privadas de la organización InvenTree (`DOCKER_USERNAME`, `DEPOT_TOKEN`), usando únicamente el token automático de GitHub Actions.
* **Ciclo de cambio verificado de extremo a extremo:** se demostró que una modificación en el código fuente (frontend) se refleja correctamente tras el ciclo completo: `push` → validación (`flake8`) → build de imagen → publicación → despliegue local → verificación visual.
* **Identificación de pasos manuales necesarios:** a diferencia del pipeline de desarrollo de InvenTree (que usa `docker compose` con tareas `invoke` para automatizar migraciones y carga de estáticos), el Dockerfile de producción standalone requiere ejecutar manualmente `migrate` y `collectstatic` antes del primer arranque — un hallazgo relevante documentado para réplica del equipo.
* **Gobernanza de acceso:** se identificó una restricción a nivel de organización de GitHub que impide la publicación pública de paquetes, documentando la alternativa de autenticación privada para el equipo.

---

## 8. Conclusiones
* **Valor Estratégico de CI/CD:** GitHub Actions se consolida como una herramienta indispensable dentro del marco de trabajo Scrum. Automatizar las fases de integración y empaquetado garantiza que el código sea validado y empaquetado bajo las mismas condiciones ante cada incremento o commit.
* **Simplicidad vs. Complejidad en Proyectos Reales:** El análisis de los archivos de InvenTree demostró que un entorno de producción requiere infraestructura especializada (build acelerado, firma criptográfica, multi-arquitectura) no replicable en un entorno académico — pero el **empaquetado funcional en sí mismo sí es replicable** con ajustes de configuración razonables (namespace propio, target correcto del multi-stage build).
* **Diferencia entre "build" y "despliegue funcional":** compilar una imagen Docker exitosamente no garantiza una aplicación funcional; se requirió investigar y resolver, en orden, la configuración de base de datos, la generación de archivos estáticos y la aplicación de migraciones — pasos que en el pipeline oficial de InvenTree se orquestan mediante Docker Compose y tareas `invoke`, pero que deben ejecutarse manualmente al usar la imagen de producción de forma standalone.
* **Aseguramiento de Calidad Uniforme:** La correcta configuración de las ramas (`develop`) y la dependencia (`needs`) entre jobs previene que integraciones defectuosas lleguen a la fase de empaquetado, asegurando que todo el equipo mantenga un estándar mínimo de compilación limpia antes de generar cualquier artefacto Docker.