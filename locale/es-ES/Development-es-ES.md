AutoParte consta de tres servicios:

*   **Backend:** API REST de Spring Boot 4 usando Java 21 y Maven.
*   **Frontend:** SPA de React Router escrita en TypeScript, con Mantine UI.
*   **Servicio OCR:** Microservicio REST de Python 3.11 usando FastAPI, RapidOCR y Granian.

El repositorio también contiene una configuración de Docker Compose para ejecutar la pila (stack) de la aplicación:

    AutoParte/
    ├── backend/                # API de Spring Boot
    ├── frontend/               # SPA de React Router
    ├── ocr/                    # Microservicio de OCR
    └── docker-compose.yml      # Configuración de Docker Compose

El archivo `docker-compose.yml` de la raíz está destinado al despliegue. Consulta la guía de [Despliegue](Deployment) para obtener instrucciones sobre cómo ejecutar la pila completa en producción.

## 1. Requisitos previos

Instala las siguientes herramientas antes de comenzar el desarrollo:

*   [Git](https://git-scm.com/)
*   [Docker](https://docs.docker.com/get-docker/), Docker Compose V2 y haber [iniciado sesión en dhi.io](https://dev.to/danielcristho/introduction-to-dhi-1ncp).
*   `backend`: [Java 21](https://www.oracle.com/java/technologies/javase/jdk21-archive-downloads.html)
*   `frontend`: [Bun](https://bun.sh/) 1.4.2 o posterior y [Node.js](https://nodejs.org/) 24 o posterior
*   `ocr`: [uv](https://docs.astral.sh/uv/), que instala la versión requerida de Python 3.11 automáticamente

Se recomienda [IntelliJ IDEA Ultimate](https://www.jetbrains.com/idea) para el desarrollo del backend.\
Se recomienda [Visual Studio Code](https://code.visualstudio.com/) para el desarrollo del frontend y del OCR.

## 2. Clonar el repositorio

```bash
git clone https://github.com/Diegomcha/AutoParte.git
cd AutoParte
```

## 3. Desarrollo del backend

Desde la raíz del repositorio, entra en el directorio del backend y crea un archivo `.env`:

```bash
cd backend
```

### Configurar variables de entorno

> \[!CAUTION]
> No subas al repositorio (commit) los archivos `.env` ni sus secretos.

Utiliza la siguiente plantilla y reemplaza los valores de ejemplo:

```sh
# Contraseña de base de datos requerida.
DB_PASSWORD=


# Clave de cifrado opcional. Debe tener exactamente 16, 24 o 32 caracteres. Por defecto se usa 'autoparte-autopa'.
DB_ENCRYPTION_KEY=

# Credenciales opcionales de preproducción de SES.
SES_USERNAME=
SES_PASSWORD=
SES_LANDLORD_CODE=
```

### Crear directorio de enlace (bind) para la base de datos

Para permitir el acceso a los archivos de la base de datos desde el host, crea un directorio para que el contenedor de PostgreSQL se enlace a él:

```bash
mkdir -p ./db_data
chmod 777 ./db_data # Asegura que el contenedor de la base de datos pueda escribir en este directorio
```

### \[Opcional] Configurar Sentry

Actualiza Sentry en `src/main/resources/application.properties` según sea necesario. Consulta la [referencia de configuración de Sentry para Spring Boot](https://docs.sentry.io/platforms/java/guides/spring-boot/configuration/options/).

```properties
sentry.enabled=true
sentry.dsn=https://<tu-dsn-de-sentry>
```

Añade el token de autenticación de Sentry a `.env`:

```sh
SENTRY_AUTH_TOKEN=<tu-token-de-autenticacion-de-sentry>
```

### Iniciar el servicio

Inicia Docker Desktop o el demonio (daemon) de Docker antes de lanzar el backend. El perfil `dev` inicia automáticamente los servicios de PostgreSQL y OCR definidos en `backend/compose.yaml`.

Desde el directorio `backend`, ejecuta:

```bash
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
```

El backend está disponible en el puerto `8080`. Su documentación OpenAPI está disponible en <http://localhost:8080/api/docs/ui>.

### Ejecutar pruebas

Ejecuta el conjunto de pruebas del backend desde IntelliJ IDEA o con Maven:

```bash
./mvnw verify
```

## 4. Desarrollo del frontend

Desde la raíz del repositorio:

```bash
cd ../frontend
bun install
```

### \[Opcional] Configurar Sentry

Crea `.env.sentry-build-plugin` en el directorio `frontend`. Este archivo es utilizado por el complemento de compilación de Sentry para subir mapas de origen (source maps) y no debe subirse al repositorio:

```dotenv
SENTRY_AUTH_TOKEN=
```

Configura el DSN, el entorno y otras opciones en tiempo de ejecución en `entry.client.tsx`. Configura la subida de mapas de origen en `vite.config.ts` a través de `SentryVitePlugin`. Consulta la [guía de configuración de Sentry para React Router](https://docs.sentry.io/platforms/javascript/guides/react-router/manual-setup/).

### Iniciar el servidor de desarrollo

> \[!NOTE]
> El frontend redirige (proxy) las peticiones `/api` al backend, por lo que el backend debe estar ejecutándose localmente en el puerto `8080` para que funcionen las peticiones a la API y la generación de tipos.

```bash
bun run dev
```

### Ejecutar pruebas

```bash
bun run test
```

### Scripts disponibles

Ejecuta estos comandos desde `frontend`:

| Comando                | Descripción                                                                                           |
| ---------------------- | ----------------------------------------------------------------------------------------------------- |
| `bun run dev`          | Inicia el servidor de desarrollo del frontend con recarga en caliente (hot reloading).                |
| `bun run build`        | Compila la SPA del frontend para producción.                                                          |
| `bun run lint`         | Ejecuta las comprobaciones de ESLint y Prettier.                                                      |
| `bun run lint:fix`     | Corrige los problemas de ESLint y Prettier donde sea posible.                                         |
| `bun run lint:ci`      | Ejecuta el linter generando los resultados en un JSON para SonarQube.                                 |
| `bun run test`         | Ejecuta el conjunto de pruebas de Vitest.                                                             |
| `bun run test:cov`     | Ejecuta Vitest y genera un informe de cobertura.                                                      |
| `bun run typecheck`    | Genera los tipos y ejecuta la comprobación de tipos de TypeScript.                                    |
| `bun run typecheck:ci` | Genera los tipos de rutas de React Router y comprueba los tipos de la aplicación usando TypeScript.   |
| `bun run typegen`      | Genera los tipos de OpenAPI y de rutas de React Router. El backend debe estar disponible en el puerto `8080`. |

## 5. Desarrollo del servicio OCR

El servicio OCR utiliza FastAPI para su API REST, RapidOCR para el reconocimiento de texto y Granian como su servidor de aplicaciones.

Desde la raíz del repositorio:

```bash
cd ../ocr
uv sync --locked --extra dev,cpu
```

`uv` lee la versión de Python requerida desde la configuración del proyecto, la instala si es necesario y crea o actualiza el entorno del proyecto con las dependencias fijadas de desarrollo y CPU.

### Iniciar el servidor de desarrollo

```bash
uv run granian --interface asgi api:app --reload
```

El servicio OCR está disponible en el puerto `8000` por defecto. Su documentación interactiva de la API está disponible en <http://localhost:8000/docs>.

### Ejecutar pruebas

```bash
uv run -m pytest
```

### Imágenes de Docker

> \[!NOTE]
> Si la aceleración por GPU no funciona, consulta la [documentación](https://docs.docker.com/engine/containers/gpu/#prerequisites) de Docker sobre el acceso a la GPU.

#### Compilar

Ejecuta estos comandos desde el directorio `ocr`:

```bash
docker build -t ocr-cpu -f ./docker/cpu.Dockerfile .    # Versión CPU
docker build -t ocr-gpu -f ./docker/gpu.Dockerfile .    # Versión GPU (NVIDIA)
```

#### Ejecutar

Utiliza cualquiera de los siguientes comandos para ejecutar el servicio OCR en un contenedor temporal:

```bash
docker run --rm -it -p 80:80 ocr-cpu                    # Versión CPU
docker run --rm -it -p 80:80 --gpus all ocr-gpu         # Versión GPU (NVIDIA) con acceso a GPU
```

Al usar estos comandos de Docker, la documentación de la API está disponible en <http://localhost/docs>.