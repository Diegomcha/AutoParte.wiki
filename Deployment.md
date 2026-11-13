This guide explains how to self-host AutoParte with Docker, configure the required secrets, and operate it safely in a production environment.

## 1. Overview

AutoParte runs as a Docker Compose stack. The default setup includes the web application, database, OCR worker, and an optional Cloudflare Tunnel service for secure public access.

## 2. Prerequisites

*   A Linux host with at least 2 GB of RAM
*   [Docker Engine](https://docs.docker.com/engine/) v25 or newer
*   [Docker Compose](https://docs.docker.com/compose/) v2
*   Being logged in to [dhi.io](https://dev.to/danielcristho/introduction-to-dhi-1ncp) to pull the required Docker images
*   A Cloudflare account and a registered domain if you want to expose the app through a Cloudflare Tunnel

## 3. Prepare the deployment directory

1.  Download or copy the [`docker-compose.yml`](https://github.com/Diegomcha/AutoParte/blob/main/docker-compose.yml) file onto your host.
2.  Create a `secrets/` directory alongside it.

## 4. Configure secrets

```txt
.
├── docker-compose.yml
└── secrets/
    ├── cf_tunnel_token.txt         # Optional
    ├── db_encryption_key.txt
    ├── db_password.txt
    └── initial_admin_password.txt  # Optional
```

Recommended file permissions for secret files to ensure containers can read them:

```bash
chmod 755 ./secrets
chmod 644 ./secrets/*.txt
```

### `cf_tunnel_token.txt` (optional)

This file contains the Cloudflare Tunnel token used by the tunnel service. It is only needed if you plan to expose the app publicly via Cloudflare.

1.  Create a Cloudflare Tunnel in your dashboard ([Cloudflare docs](https://developers.cloudflare.com/tunnel/get-started/#create-a-tunnel)).
2.  Copy the tunnel token value into `cf_tunnel_token.txt`.
3.  Create a route for your application ([Cloudflare docs](https://developers.cloudflare.com/tunnel/get-started/#publish-an-application)).
4.  In the tunnel configuration, route traffic to `http://app:8080`.

If you do not want to use Cloudflare, see [Deploying without Cloudflare tunnels](#b-deploying-without-cloudflare-tunnels).

### `db_encryption_key.txt`

> \[!CAUTION]
> If this key is lost or changed, all encrypted data in the database will become permanently unrecoverable. Back it up securely.

This value is used to encrypt sensitive data in the database. It must be exactly 16, 24, or 32 characters long.

Automatic migration to a new encryption key is not currently supported.

Generate a secure key with OpenSSL:

```bash
openssl rand -base64 24
```

### `db_password.txt`

This file contains the PostgreSQL database password used by the database container. Use a strong random value and keep it private.

### `initial_admin_password.txt` (optional)

> \[!NOTE]
> If this file is omitted, the default password falls back to `admin`.

This file sets the password for the initial `admin` user created on first boot.

To disable the bootstrap password, remove both the file and the corresponding secret entry from `docker-compose.yml` in the `secrets` section & the `app` service.

## 5. Optional configuration

### A. Enable GPU acceleration for OCR

> \[!NOTE]
> The CPU-based OCR setup is fast enough for most use cases, so this is usually unnecessary.

If your host has an NVIDIA GPU, you can offload OCR work to the GPU for better performance:

1.  Ensure Docker can access your GPU ([Docker docs](https://docs.docker.com/engine/containers/gpu/)).
2.  In `docker-compose.yml`, change the OCR service image tag from `main-cpu` to `main-gpu`.
3.  Uncomment the `gpus: all` line under the `ocr` service.

### B. Deploying without Cloudflare tunnels

If you do not want to use Cloudflare Tunnel, you can expose the application directly:

1.  Remove the `tunnel` service and the `cf_tunnel_token` secret from `docker-compose.yml`.
2.  Expose the `app` service directly on the host by mapping port `8080`, for example:

```yaml
ports:
  - "8080:8080"
```

This is simpler but less secure than using Cloudflare Tunnel.

### C. Use the production SES endpoint

By default, the default `docker-compose.yml` uses the ministry's pre-production SES endpoint. To switch to the live production endpoint, remove the `AUTOPARTE_SES_URL` environment variable from the `app` service in `docker-compose.yml`.

## 6. Start the application

From the directory containing `docker-compose.yml`, run:

```bash
docker compose up -d
```

This starts the full stack in detached mode.

## 7. First login

1.  Open the application through your configured Cloudflare route, or via `http://<host-ip>:8080` if you are running without Cloudflare Tunnel.
2.  Sign in with the password from `secrets/initial_admin_password.txt` (or `admin` if no password file is present).

## 8. Production hardening checklist

Before running AutoParte in a live production environment, verify the following:

*   **Configure the application**: The supported configuration options are documented in the [Administration](https://github.com/Diegomcha/AutoParte/wiki/Administration#configuration-variables) guide.
*   **Pin Docker images**: avoid tagging containers with `main` in production; use a specific release tag from the [tags](https://github.com/Diegomcha/AutoParte/tags) page.
*   **Restrict firewall access**: If using Cloudflare Tunnel the firewall can block all inbound traffic, as the tunnel will handle external access.
*   **Protect secret files**: restrict permissions and do not store them in publicly accessible locations.
*   **Use Cloudflare Tunnel**: avoids exposing the host directly to the public internet when possible & makes HTTPs automatic.
