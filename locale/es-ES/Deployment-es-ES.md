Esta guía explica cómo autohospedar AutoParte con Docker, configurar los secretos necesarios y operarlo de forma segura en un entorno de producción.

## 1. Descripción general

AutoParte se ejecuta como una pila (stack) de Docker Compose. La configuración predeterminada incluye la aplicación web, la base de datos, el servicio de OCR y un servicio opcional de Cloudflare Tunnel para el acceso público seguro.

## 2. Requisitos previos

- Un host Linux con al menos 2 GB de RAM
- [Docker Engine](https://docs.docker.com/engine/) v25 o posterior
- [Docker Compose](https://docs.docker.com/compose/) v2
- Haber iniciado sesión en [dhi.io](https://dev.to/danielcristho/introduction-to-dhi-1ncp) para extraer las imágenes de Docker requeridas
- Una cuenta de Cloudflare y un dominio registrado si deseas exponer la aplicación a través de Cloudflare Tunnel

## 3. Preparar el directorio de despliegue

1.  Descarga o copia el archivo [`docker-compose.yml`](https://github.com/Diegomcha/AutoParte/blob/main/docker-compose.yml) en tu host.
2.  Crea un directorio `secrets/` junto a él.

## 4. Configurar los secretos

```txt
.
├── docker-compose.yml
└── secrets/
    ├── cf_tunnel_token.txt         # Opcional
    ├── db_encryption_key.txt
    ├── db_password.txt
    └── initial_admin_password.txt  # Opcional
```

Permisos de archivo recomendados para los archivos de secretos para garantizar que los contenedores puedan leerlos:

```bash
chmod 755 ./secrets
chmod 644 ./secrets/*.txt
```

### `cf_tunnel_token.txt` (opcional)

Este archivo contiene el token de Cloudflare Tunnel utilizado por el servicio de túnel. Solo es necesario si planeas exponer la aplicación públicamente a través de Cloudflare.

1.  Crea un Cloudflare Tunnel en tu panel de control ([Documentación de Cloudflare](https://developers.cloudflare.com/tunnel/get-started/#create-a-tunnel)).
2.  Copia el valor del token del túnel en `cf_tunnel_token.txt`.
3.  Crea una ruta para tu aplicación ([Documentación de Cloudflare](https://developers.cloudflare.com/tunnel/get-started/#publish-an-application)).
4.  En la configuración del túnel, dirige el tráfico a `http://app:8080`.

Si no deseas utilizar Cloudflare, consulta la sección [Desplegar sin túneles de Cloudflare](#b-desplegar-sin-túneles-de-cloudflare).

### `db_encryption_key.txt`

> \[!CAUTION]
> Si esta clave se pierde o se cambia, todos los datos cifrados en la base de datos quedarán irrecuperables de forma permanente. Realiza una copia de seguridad segura de la misma.

Este valor se utiliza para cifrar datos confidenciales en la base de datos. Debe tener exactamente 16, 24 o 32 caracteres de longitud.

La migración automática a una nueva clave de cifrado no es compatible actualmente.

Genera una clave segura con OpenSSL:

```bash
openssl rand -base64 24
```

### `db_password.txt`

Este archivo contiene la contraseña de la base de datos PostgreSQL utilizada por el contenedor de la base de datos. Utiliza un valor aleatorio fuerte y mantenlo privado.

### `initial_admin_password.txt` (opcional)

> \[!NOTE]
> Si se omite este archivo, la contraseña predeterminada será `admin`.

Este archivo establece la contraseña para el usuario administrador inicial (`admin`) creado en el primer arranque.

Para deshabilitar la contraseña predeterminada inicial, elimina tanto el archivo como la entrada de secreto correspondiente en `docker-compose.yml`, tanto en la sección `secrets` como en el servicio `app`.

## 5. Configuración opcional

### A. Habilitar la aceleración por GPU para OCR

> \[!NOTE]
> La configuración de OCR basada en CPU es lo suficientemente rápida para la mayoría de los casos de uso, por lo que esto suele ser innecesario.

Si tu host tiene una GPU NVIDIA, puedes delegar el trabajo de OCR a la GPU para obtener un mejor rendimiento:

1.  Asegúrate de que Docker pueda acceder a tu GPU ([Documentación de Docker](https://docs.docker.com/engine/containers/gpu/)).
2.  En `docker-compose.yml`, cambia la etiqueta de la imagen del servicio de OCR de `main-cpu` a `main-gpu`.
3.  Descomenta la línea `gpus: all` bajo el servicio `ocr`.

### B. Desplegar sin túneles de Cloudflare

Si no deseas utilizar Cloudflare Tunnel, puedes exponer la aplicación directamente:

1.  Elimina el servicio `tunnel` y el secreto `cf_tunnel_token` de `docker-compose.yml`.
2.  Expón el servicio `app` directamente en el host mapeando el puerto `8080`, por ejemplo:

```yaml
ports:
  - "8080:8080"
```

Esto es más simple pero menos seguro que usar Cloudflare Tunnel.

### C. Usar el punto de enlace SES de producción

De forma predeterminada, el archivo `docker-compose.yml` predeterminado utiliza el punto de enlace SES de preproducción del ministerio. Para cambiar al punto de enlace de producción en vivo, elimina la variable de entorno `AUTOPARTE_SES_URL` del servicio `app` en `docker-compose.yml`.

## 6. Iniciar la aplicación

Desde el directorio que contiene `docker-compose.yml`, ejecuta:

```bash
docker compose up -d
```

Esto inicia toda la pila en segundo plano (modo desatendido).

## 7. Primer inicio de sesión

1.  Abre la aplicación a través de tu ruta de Cloudflare configurada, o mediante `http://<ip-del-host>:8080` si la estás ejecutando sin Cloudflare Tunnel.
2.  Inicia sesión con la contraseña de `secrets/initial_admin_password.txt` (o `admin` si no hay ningún archivo de contraseña presente).

## 8. Lista de comprobación para endurecimiento en producción

Antes de ejecutar AutoParte en un entorno de producción real, verifica lo siguiente:

- **Configurar la aplicación**: Las opciones de configuración compatibles están documentadas en la guía de [Administración](https://github.com/Diegomcha/AutoParte/wiki/Administration#configuration-variables).
- **Fijar las imágenes de Docker**: evita etiquetar los contenedores con `main` en producción; utiliza una etiqueta de versión específica de la página de [etiquetas (tags)](https://github.com/Diegomcha/AutoParte/tags).
- **Restringir el acceso del cortafuegos (firewall)**: Si usas Cloudflare Tunnel, el cortafuegos puede bloquear todo el tráfico entrante, ya que el túnel se encargará del acceso externo.
- **Proteger los archivos de secretos**: restringe los permisos y no los almacenes en ubicaciones accesibles públicamente.
- **Usar Cloudflare Tunnel**: evita exponer el host directamente a la internet pública cuando sea posible y hace que HTTPS sea automático.