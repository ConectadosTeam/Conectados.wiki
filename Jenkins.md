# Uso de Jenkins en el Proyecto

**Jenkins** es una herramienta de integración continua (CI) y entrega continua (CD) que utilizamos para automatizar el proceso de construcción, prueba y gestión del entorno de **Conectados**. En esta sección, se describen las principales configuraciones y flujos de trabajo de Jenkins, excluyendo el despliegue en la nube por el momento.

## Hospedaje de Jenkins

Jenkins se encuentra hospedado en un servidor de **Azure**, permitiendo acceder a la interfaz web de Jenkins a través de la siguiente URL:

* **URL de Jenkins**: [http://172.200.84.165:8080/](http://172.200.84.165:8080/)
* **Credenciales de acceso**:

  * **Usuario**: `ConectadosUser`
  * **Contraseña**: `Conectados2025`

## Pipeline de Jenkins

El pipeline de Jenkins está configurado para realizar varias tareas clave dentro de la integración continua (CI), asegurando que el código del backend y frontend se construya y se pruebe automáticamente antes de ser entregado.

### 1. **Filtrar Ramas**

* **Descripción**: En esta etapa, Jenkins verifica que la rama que ejecuta el pipeline sea **`main`** o **`develop`**. Si la rama no es una de estas, el pipeline se aborta con el mensaje "Rama no autorizada".

### 2. **Clonar Repositorio**

* **Descripción**: Se clona el repositorio de GitHub utilizando la rama **`main`**, lo que asegura que el pipeline trabaje siempre con la versión más reciente y estable del código.

### 3. **Levantar MySQL con Docker**

* **Descripción**: Para realizar las pruebas automatizadas, se utiliza **Docker** para levantar un contenedor con la base de datos MySQL. Esto permite tener un entorno controlado para las pruebas sin interferir con otros entornos.
* **Proceso**:

  * Docker levanta el contenedor de MySQL en segundo plano.
  * Se realiza una comprobación periódica para asegurar que MySQL esté disponible antes de continuar con las pruebas.

### 4. **Test y Build Backend**

* **Descripción**: Esta etapa ejecuta las pruebas automatizadas del **backend** del proyecto y compila el artefacto `.jar` para la aplicación backend usando Maven.
* **Comando**:

  ```bash
  ./mvnw clean verify
  ```

### 5. **Test y Build Frontend**

* **Descripción**: Esta etapa ejecuta las pruebas automatizadas del **frontend** y construye la aplicación usando **npm**.
* **Comandos**:

  ```bash
  npm install
  npm test -- --watchAll=false
  CI="" npm run build
  ```

### 6. **Guardar Artefacto**

* **Descripción**: En esta etapa, el artefacto `.jar` generado para el backend se guarda para su posterior uso o despliegue.

### 7. **Post-Acciones**

* **Descripción**: Al finalizar el pipeline, se detienen los contenedores Docker utilizados para la base de datos, y se envía una notificación sobre el estado del build a través de Slack.
* **Comando Slack**:

  ```bash
  curl -X POST -H 'Content-type: application/json' \
  --data '{"text":"*Conectados*: Resultado del build: ''' + "${currentBuild.currentResult}" + '''"}' \
  "$SLACK_URL"
  ```

## Levantar la Base de Datos con Docker

Una parte crucial del pipeline es la **gestión de la base de datos con Docker**. Al usar Docker, se asegura que las pruebas de integración se realicen en un entorno limpio y consistente, lo que facilita la detección de errores y problemas de configuración. Docker se encarga de levantar un contenedor con MySQL, y una vez que las pruebas se completan, se destruye el contenedor para no dejar residuos en el sistema.

#### Resumen

El pipeline de Jenkins cubre las etapas de construcción y prueba del código del proyecto **Conectados**, asegurando que el código del backend y frontend se verifique correctamente antes de ser integrado. Sin embargo, el despliegue en la nube no está incluido en esta fase del pipeline. Jenkins facilita la integración continua al automatizar las pruebas y construcción de artefactos, lo que mejora la calidad del software al detectar errores en una etapa temprana del desarrollo.


