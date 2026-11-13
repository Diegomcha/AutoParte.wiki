This page describes the administrative functions of the application and the configuration settings that can be defined before or during deployment.

# Administration panel

The administration panel allows the `admin` account to manage users, accommodations, logs, retention policies, and system configuration.

## Accessing the panel

To access the administration panel, sign in with an account that has administrator privileges.\
Then, in the top-right corner of the interface, click the user profile icon and select `Administration mode` from the dropdown menu.

![Accessing the administration panel](images/administration/accessing.png)

## General tips

*   Use the rightmost column buttons to edit, delete, or perform other actions for a specific item.
*   Print pages using the browser's print function. Only the visible content will be printed.
*   Click on a column header to sort the table or move/resize columns as needed.

## Employee management

> \[!NOTE]
> Each employee email address must be unique.

From this panel, you can create, edit, delete, activate, deactivate, and restore the password of employees. Employees can also be assigned to different accommodations, they will only be able to operate within the scope of their assigned accommodations.

When an employee account is created or its password is reset, the system generates a temporary password that must be changed after the next login. The username is the employee's email address.

Deleting an employee, does not remove their associated [security logs](#security) the retention period expires.

![Employees interface](images/administration/employees.png)

## Accommodation management

> \[!NOTE]
> Each accommodation name and SES code must be unique.

From this panel, you can create, edit, and delete accommodations. Employees can also be assigned to an accommodation from the edit view.

Deleting an accommodation does not remove the [communication history](#communications) of its bookings until the retention period expires.

![Accommodations interface](images/administration/accommodations.png)

## Logs

This group of pages allows administrators to view system accounts, security logs, and SES communication logs. These interfaces are read-only; no data can be modified from here.

These pages can also be exported to PDF or JSON format for further analysis by using the `Export` button in the top-right corner.

### Accounts

This screen shows the system accounts. From here, you can access the security logs associated with each account and the employee linked to it, when applicable.

![Logs account interface](images/administration/logs_accounts.png)

### Security

> \[!NOTE]
> Logs from deleted accounts remain visible.

This screen shows the system's security logs. The logs can be filtered by account in the top-right area.

![Logs security interface](images/administration/logs_security.png)

### Communications

> \[!NOTE]
> Logs from deleted accommodations remain visible, but the corresponding accommodation and booking cannot be accessed from the log entry.

This screen shows the SES communication logs. The logs can be filtered by accommodation in the top-right area.

![Logs communications interface](images/administration/logs_communications.png)

## Configuration panel

This screen allows the administrator to configure the system settings. The configuration is divided into three groups: SES credentials, functionalities, and retention policies. Settings can be changed at any time.

![Configuration interface](images/administration/configuration.png)

### SES credentials

> \[!TIP]
> If any communication fails, check the [communications log](#communications) for the cause.

This section allows administrators to update the credentials used to connect to the SES Web Services API.

To obtain these follow the steps described in [Annex A](#annex-a-obtaining-ses-credentials).

When credentials are changed, the system validates them automatically.\
If validation fails, **the system will not attempt to send communications until the credentials are corrected.**

### Functionalities

This section allows administrators to enable or disable system features. The available options are:

*   **Digital signature**:\
    When enabled, self-check-in requires the guest to provide a digital signature. If disabled, booking exports can be used so guests can sign manually during check-in.

*   **Manual reviews**:\
    When enabled, each self-check-in requires employee verification before it is sent to SES. If disabled, the system sends the self-check-in automatically without manual review.

### Retention policies

> \[!NOTE]
> If set to `0`, logs and communications are kept indefinitely.\
> This is not recommended because it may increase storage usage and may not comply with applicable regulations.

These values are expressed in days. Administrators can change them at any time, but it is recommended to keep the default ones unless there is a specific operational need, as these are intended to comply with applicable regulations (GDPR & RD 933/2021).

The available retention settings are:

*   **Security log retention period**:\
    Defines how long security logs are kept in the system.\
    *The default is 365 days (1 year).*

*   **Booking retention period**:\
    Defines how long booking data and its associated communications are kept in the system.\
    *The default is 1095 days (3 years).*

## Configuration variables

The `app` service (backend + frontend) can be configured using environment variables or Docker secrets. The table below lists the available options, their Docker secret targets, and a brief description of each one.

> \[!NOTE]
> The Sentry configuration currently applies only to the backend service. The frontend service cannot yet be configured through this setting.

| Variable                                    | Secret target                                   | Required       | Default                                                   | Purpose                                                                                                                                                                                 |
| ------------------------------------------- | ----------------------------------------------- | -------------- | --------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `AUTOPARTE_OCR_URL`                         | `autoparte.ocr.url`                             | Yes            | —                                                         | OCR service URL for scanning ID documents.                                                                                                                                              |
| `AUTOPARTE_SES_INITIAL_USERNAME`            | `autoparte.ses.initial-username`                | No             | —                                                         | Initial SES username to configure during deployment.                                                                                                                                    |
| `AUTOPARTE_SES_INITIAL_PASSWORD`            | `autoparte.ses.initial-password`                | No             | —                                                         | Initial SES password to configure during deployment.                                                                                                                                    |
| `AUTOPARTE_SES_INITIAL_LANDLORD_CODE`       | `autoparte.ses.initial-landlord-code`           | No             | —                                                         | Initial SES landlord code to configure during deployment.                                                                                                                               |
| `AUTOPARTE_SES_URL`                         | `autoparte.ses.url`                             | No             | Production URL<sup>2</sup>                                | SES Web Service endpoint for communication.                                                                                                                                             |
| `AUTOPARTE_SES_SENDER_TASK_CRON`            | `autoparte.ses.autoparte.ses.sender-task-cron`  | No             | `0 */10 * * * *`<br/>(every 10 minutes)                   | Determines when communications are sent to the SES WS. More frequency allows faster feedback but makes more and smaller requests which may cause rate limiting.                         |
| `AUTOPARTE_SES_CHECKER_TASK_CRON`           | `autoparte.ses.autoparte.ses.checker-task-cron` | No             | `0 5/10 * * * *`<br/>(every 10 minutes, offset 5 minutes) | Determines when the SES WS is checked for updates on sent communications. It is recommended that this task runs offset after the sender task at the same frequency.                     |
| `AUTOPARTE_SECURITY_INITIAL_ADMIN_PASSWORD` | `autoparte.security.initial-admin-password`     | No<sup>1</sup> | `admin`                                                   | Password assigned to the initial admin account.                                                                                                                                         |
| `AUTOPARTE_SECURITY_DB_ENCRYTION_KEY`       | `autoparte.security.db-encryption-key`          | No<sup>1</sup> | `autoparte_autopa`                                        | Key used to encrypt sensitive database data.                                                                                                                                            |
| `SENTRY_*`                                  | `sentry.*`                                      | No             | Sent to dev<sup>3</sup>                                   | Backend Sentry configuration for error monitoring. ([external docs](https://docs.sentry.io/platforms/java/guides/spring-boot/configuration/options/))                                   |
| `SPRING_DATASOURCE_*`                       | `spring.datasource.*`                           | Yes            | —                                                         | Database connection settings for the application. ([external docs](https://docs.spring.io/spring-boot/appendix/application-properties/index.html#appendix.application-properties.data)) |

<sup>1</sup>: **This value should be changed in production.**

<sup>2</sup>: `https://hospedajes.ses.mir.es/hospedajes-web/ws/v1/comunicacion`

<sup>3</sup>: The default Sentry configuration is set to the Sentry account of the developer. It is recommended to change it to your own Sentry account in production. No PII is sent by default.

***

## Annex A: Obtaining SES credentials

> \[!IMPORTANT]
> The SES username and password are different from the credentials used to access the platform with a digital certificate. They are specifically for automated communication.

The credentials can be obtained by following these steps:

1.  Access the [Electronic Office](https://sede.interior.gob.es/portal/sede/tramites?idAgrupacion=18) of the Ministry of the Interior.
2.  Go to the section for `Access to the register of establishments and entities` and select **Access**.
3.  Open `My registered data` and review the information for your entity and accommodations.
4.  Activate the `Web Service (WS)` option for sending communications.
5.  Receive the WS credentials by email, including the SES username, password, landlord code, and establishment code(s).
6.  View or update the credentials later in the `User Web Service / Credentials` section.
