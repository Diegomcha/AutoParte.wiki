Esta página describe las funciones administrativas de la aplicación y los ajustes de configuración que se pueden definir antes o durante el despliegue.

# Panel de administración

El panel de administración permite a la cuenta `admin` gestionar usuarios, alojamientos, registros (logs), políticas de retención y la configuración del sistema.

## Acceso al panel

Para acceder al panel de administración, inicia sesión con una cuenta que tenga privilegios de administrador.\
Luego, en la esquina superior derecha de la interfaz, haz clic en el icono de perfil de usuario y selecciona `Modo de administración` en el menú desplegable.

![Acceso al panel de administración](images/administration/accessing.png)

## Consejos generales

*   Utiliza los botones de la columna situada más a la derecha para editar, eliminar o realizar otras acciones sobre un elemento específico.
*   Imprime las páginas utilizando la función de impresión del navegador. Solo se imprimirá el contenido visible.
*   Haz clic en el encabezado de una columna para ordenar la tabla o mueve y redimensiona las columnas según sea necesario.

## Gestión de empleados

> \[!NOTE]
> Cada dirección de correo electrónico de empleado debe ser única.

Desde este panel, puedes crear, editar, eliminar, activar, desactivar y restablecer la contraseña de los empleados. También se puede asignar a los empleados a diferentes alojamientos; solo podrán operar dentro del ámbito de sus alojamientos asignados.

Cuando se crea una cuenta de empleado o se restablece su contraseña, el sistema genera una contraseña temporal que deberá cambiarse tras el siguiente inicio de sesión. El nombre de usuario es la dirección de correo electrónico del empleado.

Eliminar un empleado no borra sus [registros de seguridad](#seguridad) asociados hasta que expire el período de retención.

![Interfaz de empleados](images/administration/employees.png)

## Gestión de alojamientos

> \[!NOTE]
> Cada nombre de alojamiento y código SES debe ser único.

Desde este panel, puedes crear, editar y eliminar alojamientos. También se pueden asignar empleados a un alojamiento desde la vista de edición.

Eliminar un alojamiento no borra el [historial de comunicaciones](#comunicaciones) de sus reservas hasta que expire el período de retención.

![Interfaz de alojamientos](images/administration/accommodations.png)

## Registros (Logs)

Este grupo de páginas permite a los administradores ver las cuentas del sistema, los registros de seguridad y los registros de comunicaciones con SES. Estas interfaces son de solo lectura; no se pueden modificar datos desde aquí.

Estas páginas también se pueden exportar a formato PDF o JSON para un análisis posterior utilizando el botón `Exportar` en la esquina superior derecha.

### Cuentas

Esta pantalla muestra las cuentas del sistema. Desde aquí, puedes acceder a los registros de seguridad asociados a cada cuenta y al empleado vinculado a ella, cuando corresponda.

![Interfaz de registros de cuentas](images/administration/logs_accounts.png)

### Seguridad

> \[!NOTE]
> Los registros de cuentas eliminadas siguen siendo visibles.

Esta pantalla muestra los registros de seguridad del sistema. Los registros se pueden filtrar por cuenta en el área superior derecha.

![Interfaz de registros de seguridad](images/administration/logs_security.png)

### Comunicaciones

> \[!NOTE]
> Los registros de alojamientos eliminados siguen siendo visibles, pero no se puede acceder al alojamiento ni a la reserva correspondientes desde la entrada del registro.

Esta pantalla muestra los registros de comunicaciones con SES. Los registros se pueden filtrar por alojamiento en el área superior derecha.

![Interfaz de registros de comunicaciones](images/administration/logs_communications.png)

## Panel de configuración

Esta pantalla permite al administrador configurar los ajustes del sistema. La configuración se divide en tres grupos: credenciales SES, funcionalidades y políticas de retención. Los ajustes se pueden cambiar en cualquier momento.

![Interfaz de configuración](images/administration/configuration.png)

### Credenciales SES

> \[!TIP]
> Si falla alguna comunicación, consulta el [registro de comunicaciones](#comunicaciones) para conocer la causa.

Esta sección permite a los administradores actualizar las credenciales utilizadas para conectarse a la API de Servicios Web de SES.

Para obtenerlas, sigue los pasos descritos en el [Anexo A](#anexo-a-obtención-de-credenciales-ses).

Cuando se cambian las credenciales, el sistema las valida automáticamente.\
Si la validación falla, **el sistema no intentará enviar comunicaciones hasta que se corrijan las credenciales.**

### Funcionalidades

Esta sección permite a los administradores habilitar o deshabilitar funciones del sistema. Las opciones disponibles son:

*   **Firma digital**:\
    Cuando está habilitada, el auto check-in requiere que el huésped proporcione una firma digital. Si está deshabilitada, se pueden utilizar las exportaciones de reservas para que los huéspedes firmen manualmente durante el check-in.

*   **Revisiones manuales**:\
    Cuando está habilitada, cada auto check-in requiere la verificación de un empleado antes de ser enviado a SES. Si está deshabilitada, el sistema envía el auto check-in automáticamente sin revisión manual.

### Políticas de retención

> \[!NOTE]
> Si se establece en `0`, los registros y las comunicaciones se conservan indefinidamente.\
> Esto no se recomienda, ya que puede aumentar el uso de almacenamiento y podría incumplir las normativas aplicables.

Estos valores se expresan en días. Los administradores pueden cambiarlos en cualquier momento, pero se recomienda mantener los valores predeterminados a menos que exista una necesidad operativa específica, ya que están diseñados para cumplir con las normativas vigentes (RGPD y RD 933/2021).

Los ajustes de retención disponibles son:

*   **Período de retención de registros de seguridad**:\
    Define cuánto tiempo se conservan los registros de seguridad en el sistema.\
    *El valor predeterminado es de 365 días (1 año).*

*   **Período de retención de reservas**:\
    Define cuánto tiempo se conservan los datos de las reservas y sus comunicaciones asociadas en el sistema.\
    *El valor predeterminado es de 1095 días (3 años).*

## Variables de configuración

El servicio `app` (backend + frontend) se puede configurar mediante variables de entorno o secretos de Docker. La siguiente tabla enumera las opciones disponibles, sus destinos de secretos de Docker y una breve descripción de cada una.

> \[!NOTE]
> La configuración de Sentry actualmente solo se aplica al servicio backend. El servicio frontend aún no se puede configurar mediante este ajuste.

| Variable                                    | Destino del secreto                             | Requerido      | Predeterminado                                            | Propósito                                                                                                                                                                                 |
| ------------------------------------------- | ----------------------------------------------- | -------------- | --------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `AUTOPARTE_OCR_URL`                         | `autoparte.ocr.url`                             | Sí             | —                                                         | URL del servicio OCR para escanear documentos de identidad.                                                                                                                               |
| `AUTOPARTE_SES_INITIAL_USERNAME`            | `autoparte.ses.initial-username`                | No             | —                                                         | Nombre de usuario SES inicial para configurar durante el despliegue.                                                                                                                      |
| `AUTOPARTE_SES_INITIAL_PASSWORD`            | `autoparte.ses.initial-password`                | No             | —                                                         | Contraseña SES inicial para configurar durante el despliegue.                                                                                                                             |
| `AUTOPARTE_SES_INITIAL_LANDLORD_CODE`       | `autoparte.ses.initial-landlord-code`           | No             | —                                                         | Código de arrendador SES inicial para configurar durante el despliegue.                                                                                                                   |
| `AUTOPARTE_SES_URL`                         | `autoparte.ses.url`                             | No             | URL de producción<sup>2</sup>                             | Punto de enlace del Servicio Web de SES para la comunicación.                                                                                                                             |
| `AUTOPARTE_SES_SENDER_TASK_CRON`            | `autoparte.ses.autoparte.ses.sender-task-cron`  | No             | `0 */10 * * * *`<br/>(cada 10 minutos)                    | Determina cuándo se envían las comunicaciones al WS de SES. Una mayor frecuencia permite una respuesta más rápida, pero realiza más solicitudes y más pequeñas, lo que puede causar limitación de velocidad (rate limiting). |
| `AUTOPARTE_SES_CHECKER_TASK_CRON`           | `autoparte.ses.autoparte.ses.checker-task-cron` | No             | `0 5/10 * * * *`<br/>(cada 10 minutos, desfasado 5 min)   | Determina cuándo se consulta el WS de SES para obtener actualizaciones sobre las comunicaciones enviadas. Se recomienda que esta tarea se ejecute desfasada después de la tarea de envío con la misma frecuencia. |
| `AUTOPARTE_SECURITY_INITIAL_ADMIN_PASSWORD` | `autoparte.security.initial-admin-password`     | No<sup>1</sup> | `admin`                                                   | Contraseña asignada a la cuenta de administrador inicial.                                                                                                                                 |
| `AUTOPARTE_SECURITY_DB_ENCRYTION_KEY`       | `autoparte.security.db-encryption-key`          | No<sup>1</sup> | `autoparte_autopa`                                        | Clave utilizada para cifrar datos confidenciales de la base de datos.                                                                                                                     |
| `SENTRY_*`                                  | `sentry.*`                                      | No             | Enviado al desarr.<sup>3</sup>                            | Configuración de Sentry en el backend para monitorización de errores. ([doc. externa](https://docs.sentry.io/platforms/java/guides/spring-boot/configuration/options/))                    |
| `SPRING_DATASOURCE_*`                       | `spring.datasource.*`                           | Sí             | —                                                         | Ajustes de conexión a la base de datos para la aplicación. ([doc. externa](https://docs.spring.io/spring-boot/appendix/application-properties/index.html#appendix.application-properties.data)) |

<sup>1</sup>: **Este valor debe cambiarse en producción.**

<sup>2</sup>: `https://hospedajes.ses.mir.es/hospedajes-web/ws/v1/comunicacion`

<sup>3</sup>: La configuración predeterminada de Sentry apunta a la cuenta de Sentry del desarrollador. Se recomienda cambiarla a tu propia cuenta de Sentry en producción. No se envía información de identificación personal (PII) de forma predeterminada.

***

## Anexo A: Obtención de credenciales SES

> \[!IMPORTANT]
> El nombre de usuario y la contraseña de SES son diferentes de las credenciales utilizadas para acceder a la plataforma con certificado digital. Son específicamente para la comunicación automatizada.

Las credenciales se pueden obtener siguiendo estos pasos:

1.  Accede a la [Sede Electrónica](https://sede.interior.gob.es/portal/sede/tramites?idAgrupacion=18) del Ministerio del Interior.
2.  Ve a la sección `Acceso al registro de establecimientos y entidades` y selecciona **Acceso**.
3.  Abre `Mis datos registrados` y revisa la información de tu entidad y alojamientos.
4.  Activa la opción `Servicio Web (WS)` para el envío de comunicaciones.
5.  Recibirás las credenciales WS por correo electrónico, incluyendo el nombre de usuario SES, la contraseña, el código de arrendador y el/los código(s) de establecimiento.
6.  Consulta o actualiza las credenciales más adelante en la sección `Usuario Servicio Web / Credenciales`.