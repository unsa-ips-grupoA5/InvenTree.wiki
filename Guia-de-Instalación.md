**Guía de Instalación y Configuración Local de InvenTree (WSL + Docker)**
Este documento detalla el procedimiento estándar para desplegar InvenTree en un entorno de desarrollo local. Utilizar la arquitectura recomendada (Dev Containers sobre el subsistema de Linux) garantiza un entorno aislado, estandarizado para todo el equipo y libre de problemas de compatibilidad en Windows.

**Índice**

[Fase 1: Preparación del Entorno (Requisitos Previos)](https://www.google.com/search?q=%23fase-1-preparaci%C3%B3n-del-entorno-requisitos-previos)

[Fase 2: Descarga del Proyecto y Prevención de Errores Críticos](https://www.google.com/search?q=%23fase-2-descarga-del-proyecto-y-prevenci%C3%B3n-de-errores-cr%C3%ADticos)

[Fase 3: Configuración del Contenedor y Solución de Errores](https://www.google.com/search?q=%23fase-3-configuraci%C3%B3n-del-contenedor-y-soluci%C3%B3n-de-errores)

[Fase 4: Instalación de Dependencias (Biome y Linter)](https://www.google.com/search?q=%23fase-4-instalaci%C3%B3n-de-dependencias-biome-y-linter)

[Fase 5: Carga de Datos y Ejecución del Servidor](https://www.google.com/search?q=%23fase-5-carga-de-datos-y-ejecuci%C3%B3n-del-servidor)

[Fase 6: Operaciones Diarias (Detener el servidor y apagar WSL)](https://www.google.com/search?q=%23fase-6-operaciones-diarias-detener-el-servidor-y-apagar-wsl)

# **Fase 1: Preparación del Entorno (Requisitos Previos)**
Antes de clonar el código, es fundamental preparar la infraestructura de tu equipo.

**1. Instalar WSL (Windows Subsystem for Linux)**
InvenTree y Docker funcionan con mayor fluidez en un entorno nativo de Linux.

Abre tu terminal de Windows (PowerShell o CMD) como Administrador.

Ejecuta el siguiente comando (instalará Ubuntu por defecto):

`wsl --install`
Reinicia tu computadora si el sistema lo solicita.

Al iniciar nuevamente, abre la aplicación Ubuntu desde tu menú de inicio y configura tu usuario y contraseña de Linux.

**2. Configurar Git para el Equipo**
Dentro de tu nueva terminal de Ubuntu, vincula tu identidad para registrar los cambios (commits):

`git config --global user.name "Tu Nombre"`
`git config --global user.email "tu.correo@ejemplo.com"`

**3. Instalar Docker y VS Code**
Descarga e instala [Docker Desktop para Windows](https://www.google.com/search?q=https://www.docker.com/products/docker-desktop/). Ábrelo y déjalo corriendo en segundo plano.

Instala [Visual Studio Code](https://www.google.com/search?q=https://code.visualstudio.com/).

En VS Code, instala las siguientes extensiones obligatorias:

* WSL (Microsoft)
* Dev Containers (Microsoft)

# **Fase 2: Descarga del Proyecto y Prevención de Errores Críticos**
[!WARNING]
Peligro de Bloqueo por OneDrive / Google Drive
Si clonas el proyecto dentro de carpetas sincronizadas en la nube desde Windows, el proceso fallará con un Exit code 1. OneDrive bloquea los archivos e impide que Docker los monte correctamente. El proyecto debe alojarse 100% dentro del entorno de Linux.

Pasos para descargar el código:

* Abre tu terminal de Ubuntu.
* Ve a tu directorio raíz:

`cd ~`
Clona el repositorio del equipo (o tu fork):

`git clone <URL-DEL-REPOSITORIO-GITHUB>`
Ingresa a la carpeta del proyecto y ábrela en VS Code:

`cd InvenTree`
`code .`
(VS Code indicará "Abriendo Remoto". Esto es normal e indica la conexión local entre Windows y WSL).

# **Fase 3: Configuración del Contenedor y Solución de Errores**
Al abrir el proyecto, VS Code preguntará si deseas Reabrir en un contenedor (Reopen in Container). Acepta.

[!NOTE]
Solución al error: "The command 'docker' could not be found in this WSL 2 distro"
Si aparece este error, Ubuntu no tiene permisos para usar Docker Desktop.

Para solucionarlo:

* Ve a Docker Desktop > Configuración (Engranaje) > Resources > WSL Integration.
* Activa "Enable integration with my default WSL distro" y enciende el interruptor de Ubuntu.
* Haz clic en Apply & restart.
* Apaga WSL forzosamente para aplicar cambios. Abre PowerShell en Windows y ejecuta:

`wsl --shutdown`
Vuelve a abrir Ubuntu, navega a ~/InvenTree, ejecuta code . y reconstruye el contenedor (Ctrl + Shift + P > Dev Containers: Rebuild Container).

# **Fase 4: Instalación de Dependencias (Biome y Linter)**
Espera a que el contenedor termine de construirse (verás el mensaje: "Listo. Pulse cualquier tecla para cerrar el terminal").

[!NOTE]
Solución al error de Biome: "Unable to find the Biome binary"
VS Code intentará ejecutar el linter Biome antes de que exista.

Para solucionarlo:

* Abre la terminal integrada en VS Code (Ctrl + ñ) y asegúrate de ver el prefijo (venv).
* Instala manualmente las dependencias globales ejecutando:

`invoke install`
Presiona Ctrl + Shift + P y ejecuta Developer: Reload Window (Recargar ventana). La extensión encontrará el binario correctamente.

# **Fase 5: Carga de Datos y Ejecución del Servidor**
No trabajes con un sistema vacío. Inyecta la base de datos de pruebas recomendada.

1. Crear entorno de pruebas
En la terminal de VS Code ejecuta:

`invoke dev.setup-test`
(Crea el usuario admin con contraseña inventree y llena el sistema con datos de ejemplo. Ignora los errores de sys.meta_path is None al finalizar; son falsos positivos de Python cerrándose).

2. Encender el servidor
Opción A (Recomendada): Ve a la pestaña Ejecutar y depurar en VS Code (icono de bicho), selecciona "InvenTree Server" y presiona Play (F5).

Opción B: En la terminal, ejecuta invoke server.

3. Entrar a la plataforma
Abre tu navegador web e ingresa a:
👉 http://localhost:8000
(El servidor escucha en 0.0.0.0, pero siempre debes navegar a localhost). El título "Demo Server" confirma que los datos de prueba se cargaron con éxito.

# **Fase 6: Operaciones Diarias (Detener el servidor y apagar WSL)**
Es vital detener correctamente los servicios al terminar la jornada para no bloquear los puertos.

¿Cómo detener el servidor local?
Si usaste "Ejecutar y depurar" (F5): Busca la barra de herramientas flotante en la parte superior central de VS Code y presiona el botón del cuadrado rojo (Detener) o usa el atajo Shift + F5.

Si usaste la terminal (invoke server): Haz clic en la terminal y presiona Ctrl + C.

¿Cómo liberar memoria (Apagar WSL)?
Windows mantiene el proceso VmmemWSL abierto en segundo plano (consumiendo RAM) para que el entorno cargue rápido la próxima vez. Si necesitas liberar toda tu memoria para otras tareas:

* Cierra VS Code y Docker Desktop.
* Abre PowerShell o CMD en Windows.
* Ejecuta el comando de apagado maestro:

`wsl --shutdown`