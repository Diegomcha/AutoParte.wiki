AutoParte consists of three services:

*   **Backend:** Spring Boot 4 REST API using Java 21 and Maven.
*   **Frontend:** React Router SPA written in TypeScript, with Mantine UI.
*   **OCR service:** Python 3.11 REST microservice using FastAPI, RapidOCR, and Granian.

The repository also contains a Docker Compose configuration for running the application stack:

    AutoParte/
    ├── backend/                # Spring Boot API
    ├── frontend/               # React Router SPA
    ├── ocr/                    # OCR microservice
    └── docker-compose.yml      # Docker Compose configuration

The root `docker-compose.yml` is intended for deployment. See [Deployment](Deployment) for instructions on running the complete production stack.

## 1. Prerequisites

Install the following tools before starting development:

*   [Git](https://git-scm.com/)
*   [Docker](https://docs.docker.com/get-docker/), Docker Compose V2 & being [logged-in to dhi.io](https://dev.to/danielcristho/introduction-to-dhi-1ncp).
*   `backend`: [Java 21](https://www.oracle.com/java/technologies/javase/jdk21-archive-downloads.html)
*   `frontend`: [Bun](https://bun.sh/) 1.4.2 or later & [Node.js](https://nodejs.org/) 24 or later
*   `ocr`: [uv](https://docs.astral.sh/uv/), which installs the required Python 3.11 version automatically

[IntelliJ IDEA Ultimate](https://www.jetbrains.com/idea) is recommended for backend development.\
[Visual Studio Code](https://code.visualstudio.com/) is recommended for frontend and OCR development.

## 2. Clone the repository

```bash
git clone https://github.com/Diegomcha/AutoParte.git
cd AutoParte
```

## 3. Backend development

From the repository root, move into the backend directory and create a `.env` file:

```bash
cd backend
```

### Configure environment variables

> \[!CAUTION]
> Do not commit `.env` files or their secrets.

Use the following template and replace the placeholder values:

```sh
# Required database password.
DB_PASSWORD=


# Optional encryption key. Must be exactly 16, 24, or 32 characters. By default 'autoparte-autopa' is used.
DB_ENCRYPTION_KEY=

# Optional SES pre-production credentials.
SES_USERNAME=
SES_PASSWORD=
SES_LANDLORD_CODE=
```

### Create db bind directory

To allow accessing the database files from the host, create a directory for the PostgreSQL container to bind to:

```bash
mkdir -p ./db_data
chmod 777 ./db_data # Ensure the database container can write to this directory
```

### \[Optional] Configure Sentry

Update Sentry in `src/main/resources/application.properties` as needed. See the [Spring Boot Sentry configuration reference](https://docs.sentry.io/platforms/java/guides/spring-boot/configuration/options/).

```properties
sentry.enabled=true
sentry.dsn=https://<your-sentry-dsn>
```

Add the Sentry auth token to `.env`:

```sh
SENTRY_AUTH_TOKEN=<your-sentry-auth-token>
```

### Start the service

Start Docker Desktop or the Docker daemon before launching the backend. The `dev` profile automatically starts the PostgreSQL and OCR services defined in `backend/compose.yaml`.

From the `backend` directory, run:

```bash
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
```

The backend is available on port `8080`. Its OpenAPI documentation is available at <http://localhost:8080/api/docs/ui>.

### Run tests

Run the backend test suite from IntelliJ IDEA or with Maven:

```bash
./mvnw verify
```

## 4. Frontend development

From the repository root:

```bash
cd ../frontend
bun install
```

### \[Optional] Configure Sentry

Create `.env.sentry-build-plugin` in the `frontend` directory. This file is used by the Sentry build plugin to upload source maps and must not be committed:

```dotenv
SENTRY_AUTH_TOKEN=
```

Configure the DSN, environment, and other runtime options in `entry.client.tsx`. Configure source-map uploads in `vite.config.ts` through `SentryVitePlugin`. See the [React Router Sentry setup guide](https://docs.sentry.io/platforms/javascript/guides/react-router/manual-setup/).

### Start the development server

> \[!NOTE]
> The frontend proxies `/api` requests to the backend, so the backend must be running locally on port `8080` for API requests and type generation to work.

```bash
bun run dev
```

### Run tests

```bash
bun run test
```

### Available scripts

Run these commands from `frontend`:

| Command                | Description                                                                                  |
| ---------------------- | -------------------------------------------------------------------------------------------- |
| `bun run dev`          | Start the frontend development server with hot reloading.                                    |
| `bun run build`        | Build the frontend SPA for production.                                                       |
| `bun run lint`         | Run ESLint and Prettier checks.                                                              |
| `bun run lint:fix`     | Fix ESLint and Prettier issues where possible.                                               |
| `bun run lint:ci`      | Run linting outputting the results to a JSON for SonarQube.                                  |
| `bun run test`         | Run the Vitest test suite.                                                                   |
| `bun run test:cov`     | Run Vitest and generate a coverage report.                                                   |
| `bun run typecheck`    | Generate types and run TypeScript type checking.                                             |
| `bun run typecheck:ci` | Generate React Router route types & type checks the application using TypeScript.            |
| `bun run typegen`      | Generate OpenAPI and React Router route types. The backend must be available on port `8080`. |

## 5. OCR service development

The OCR service uses FastAPI for its REST API, RapidOCR for text recognition, and Granian as its application server.

From the repository root:

```bash
cd ../ocr
uv sync --locked --extra dev,cpu
```

`uv` reads the required Python version from the project configuration, installs it if necessary, and creates or updates the project environment with the locked development and CPU dependencies.

### Start the development server

```bash
uv run granian --interface asgi api:app --reload
```

The OCR service is available on port `8000` by default. Its interactive API documentation is available at <http://localhost:8000/docs>.

### Run tests

```bash
uv run -m pytest
```

### Docker images

> \[!NOTE]
> If GPU acceleration is not working, check the Docker [documentation](https://docs.docker.com/engine/containers/gpu/#prerequisites) on GPU access.

#### Build

Run these commands from the `ocr` directory:

```bash
docker build -t ocr-cpu -f ./docker/cpu.Dockerfile .    # CPU version
docker build -t ocr-gpu -f ./docker/gpu.Dockerfile .    # GPU (NVIDIA) version
```

#### Run

Use either of the following commands to run the OCR service in a temporary container:

```bash
docker run --rm -it -p 80:80 ocr-cpu                    # CPU version
docker run --rm -it -p 80:80 --gpus all ocr-gpu         # GPU (NVIDIA) version with GPU access
```

When using these Docker commands, the API documentation is available at <http://localhost/docs>.
