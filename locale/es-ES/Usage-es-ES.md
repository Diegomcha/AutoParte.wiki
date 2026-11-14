Esta guía explica cómo los empleados utilizan la aplicación y detalla el proceso de auto check-in de los huéspedes para que el personal pueda asistir a los clientes cuando sea necesario. La guía sigue el ciclo de vida estándar y el flujo de trabajo de una reserva dentro de la aplicación.

***

# Flujo de trabajo de la reserva

Esta sección describe el ciclo de vida completo de una reserva, detallando cada etapa desde su creación hasta su finalización, incluyendo los procesos de confirmación, auto check-in, check-in y cancelación.

## 0. Pantalla principal

La pantalla principal es el centro de control que muestra todos los alojamientos asignados y sus respectivas reservas.

> ![Pantalla principal](images/usage/0_main_screen.png)
>
> 1.  **Menú de cuenta** — Permite cambiar la contraseña del usuario y cerrar sesión en la aplicación.
> 2.  **Calendario / Selector de fecha** — Permite navegar por la vista del calendario a un mes, semana o día diferente. Por defecto muestra la vista de la fecha actual.
> 3.  **Calendario / Selector de vista** — Alterna entre las disposiciones de calendario mensual, semanal y diario.
> 4.  **Calendario** — Muestra las reservas de los alojamientos asignados dentro del rango de fechas seleccionado.
> 5.  **Calendario / Reserva** — Las reservas aparecen como bloques de colores que muestran el número de huéspedes y el nombre del titular. Los colores de los bloques indican el estado de la reserva (p. ej., borrador, confirmada, cancelada). Haz clic en una reserva para abrir el editor, arrástrala para cambiar las fechas o cambia su tamaño para ajustar la duración.
> 6.  **Tabla** — Muestra las reservas del calendario en un formato tabular estructurado para revisar la información en detalle.
> 7.  **Tabla / Movimiento de columnas** — Reordena las columnas arrastrando los encabezados a una nueva posición. Las preferencias se guardan automáticamente.
> 8.  **Tabla / Ordenación de columnas** — Ordena las columnas haciendo clic en las flechas del encabezado. La dirección indica el orden, el cual se guarda para futuras sesiones.
> 9.  **Tabla / Filtrado de columnas** — Filtra las columnas mediante el icono de embudo en el encabezado. La tabla y el calendario se actualizan dinámicamente, guardando las preferencias para futuras sesiones.
> 10. **Divisor (Splitter)** — Cambia el tamaño de las vistas de tabla y calendario arrastrando la línea divisoria entre ambas.

## 1. Creación de reservas

Las reservas se crean directamente desde la pantalla principal haciendo clic y arrastrando (1) a través de la cuadrícula del calendario para seleccionar el rango de fechas y el alojamiento deseados. Esto genera una nueva reserva vacía dentro de los parámetros especificados.

![Creación de reservas](images/usage/1_booking_creation/1.png)

## 2. Editor de reservas

El editor de reservas se abre al hacer clic en cualquier reserva en el calendario o en la tabla, permitiendo al personal modificar los datos de los huéspedes, las fechas y el estado.

### 2.1. Editor de reservas con cambios sin guardar (Dirty)

El editor tiene cambios pendientes cuando existen modificaciones sin guardar.

> ![Editor de reservas con cambios sin guardar](images/usage/2_booking_editor/1.png)
>
> 1.  **Diálogo** — Ventana modal centrada que contiene la interfaz del editor de reservas.
> 2.  **Encabezado / Botón de volver** — Cierra el editor y vuelve a la pantalla principal.
> 3.  **Encabezado / Botón Guardar-Descartar** — Guarda o descarta los cambios pendientes realizados en la reserva.
> 4.  **Editor / Detalles de la reserva** — Campos editables para la información principal de la reserva.
> 5.  **Editor / Detalles de pago** — Campos editables para el seguimiento de los pagos.
> 6.  **Registros de comunicaciones** — Historial de comunicaciones enviadas a SES (confirmaciones, check-ins, cancelaciones).
> 7.  **Editor / Campos obligatorios** — Identifica los campos obligatorios para la reserva.
> 8.  **Editor / Campos obligatorios para Confirmación-Check-in** — Indicadores codificados por colores para los campos requeridos antes de la confirmación o el check-in. Al pasar el cursor por encima se muestra el momento específico en que se requieren.
> 9.  **Botones de acción** — Desencadenan acciones como confirmar, hacer check-in, cancelar o solicitar el auto check-in.

### 2.2. Editor de reservas sin cambios pendientes (Clean)

El editor está limpio cuando no existen cambios sin guardar.

> ![Editor de reservas limpio](images/usage/2_booking_editor/2.png)
>
> 1.  **Botón de exportar** — Disponible cuando no hay cambios sin guardar; exporta los detalles de la reserva a formato PDF o JSON (consulta la [Sección de Exportación](#9-exportación)).
> 2.  **Botones de acción** — Botones contextuales que aparecen según el estado de la reserva. En esta vista, se cumplen todos los requisitos para el auto check-in, mostrando el botón "Solicitar auto check-in".
> 3.  **Botón del editor de personas** — Abre el editor de personas para gestionar los datos de los huéspedes.

## 3. Editor de personas

Se accede desde el editor de reservas mediante el botón situado junto al campo del número de huéspedes; el editor de personas gestiona la información de los huéspedes.\
Solo se requiere la presencia del titular para la confirmación de la reserva.

### 3.1. Editor

Permite al personal editar los datos de los huéspedes, incluyendo el nombre, la información de contacto y los datos del documento.

> ![Editor de personas](images/usage/3_person_editor/1.png)
>
> 1.  **Diálogo** — Ventana modal centrada para la gestión de huéspedes.
> 2.  **Botón de escanear** — Rellena automáticamente los datos del huésped escaneando un documento de identidad (funciona de manera similar al [paso de escaneo](#221-escanear-el-documento) en el auto check-in).
> 3.  **Botón Descartar/Guardar** — Descarta o guarda los cambios en el perfil del huésped.
> 4.  **Asterisco de obligatorio** — Indica los campos obligatorios necesarios para guardar.
> 5.  **Campos obligatorios para Confirmación/Check-in** — Marcadores codificados por colores que indican los campos requeridos para la confirmación o el check-in. Pasa el cursor para ver los detalles.
> 6.  **Métodos de contacto obligatorios** — Indica que al menos un método de contacto es obligatorio.

### 3.2. Selector

> \[!NOTE]
> La primera persona en el selector siempre se designa como el titular de la reserva.

Situado en la parte superior del editor de personas, el selector permite al personal seleccionar, añadir o eliminar huéspedes de la reserva.

> ![Editor de personas - 2](images/usage/3_person_editor/2.png)
>
> 1.  **Selector de personas** — Enumera los huéspedes de la reserva para su selección. El titular aparece primero. Haz clic en el botón "+" para añadir un nuevo huésped.
> 2.  **Selector de personas / Persona seleccionada** — Muestra el nombre del huésped con una línea indicadora azul cuando está seleccionado.
> 3.  **Selector de personas / Eliminar persona** — Elimina el registro del huésped adyacente.
> 4.  **Selector de personas / Botón de nueva persona** — Añade un nuevo perfil de huésped a la reserva.

## 4. Confirmación

### 4.1. Solicitar confirmación

Una vez que una reserva contiene todos los datos requeridos para su confirmación, haz clic en el botón "Confirmar" en el editor de reservas.

> ![Solicitar confirmación](images/usage/4_confirmation/1.png)
>
> 1.  **Botón Confirmar** — Abre el cuadro de diálogo de solicitud de confirmación.
> 2.  **Diálogo de confirmación** — Describe las consecuencias de confirmar la reserva e inicia la solicitud.

### 4.2. Confirmación pendiente

> \[!NOTE]
> Ten en cuenta que el proceso de confirmación es asíncrono y puede tardar **hasta 15 minutos en completarse**.  
> Además, este retraso puede variar dependiendo de la configuración realizada por el administrador.

Tras la solicitud, los detalles de la reserva se transmiten a SES. El estado se actualiza a "Pendiente de confirmación" y la reserva se bloquea contra futuras ediciones.

> ![Confirmación pendiente](images/usage/4_confirmation/2.png)
>
> 1.  **Indicador de solo lectura** — Muestra que la reserva está bloqueada mientras espera la respuesta de SES.
> 2.  **Estado pendiente de confirmación** — Resalta que la confirmación está en curso con SES.
> 3.  **Registro de comunicaciones / Solicitud de confirmación** — Muestra el estado de la solicitud de confirmación saliente (aquí pendiente de transmisión).
> 4.  **Botones de acción** — Deshabilitados durante la confirmación pendiente para evitar ediciones. La única acción disponible es cancelar la reserva, lo que anulará la solicitud de confirmación pendiente.

### 4.3. Rechazo de confirmación

Si existen errores, SES rechaza la confirmación, revirtiendo el estado a "Lista para confirmar". El registro de comunicaciones detalla el motivo del rechazo, permitiendo al personal corregir los errores y volver a solicitar la confirmación.

> ![Rechazo de confirmación](images/usage/4_confirmation/3.png)
>
> 1.  **Editable** — Indica que la reserva está desbloqueada y es modificable.
> 2.  **Estado lista para confirmar** — Muestra que la reserva está lista para volver a enviarse.
> 3.  **Registro de comunicaciones / Rechazo de confirmación** — Muestra los comentarios específicos del rechazo.
> 4.  **Botón Confirmar** — Reinicia la solicitud de confirmación.

### 4.4. Confirmación exitosa

Tras una confirmación exitosa, el estado se actualiza a "Confirmada" y la reserva se desbloquea para futuras ediciones.

> ![Confirmación exitosa](images/usage/4_confirmation/4.png)
>
> 1.  **Estado confirmada** — Confirma la finalización exitosa del proceso de confirmación.
> 2.  **Registro de comunicaciones / Confirmación exitosa** — Registra la transmisión exitosa.

## 5. Solicitar auto check-in

> \[!NOTE]
> El proceso de auto check-in orientado al huésped se detalla en el [Anexo A](#anexo-a-proceso-de-auto-check-in).

### 5.1. Solicitar auto check-in

Genera una URL segura que permite a los huéspedes introducir de forma independiente sus datos personales.

> ![Solicitar auto check-in](images/usage/5_request_self_check_in/1.png)
>
> 1.  **Botón Solicitar auto check-in** — Inicia el proceso de generación del enlace.
> 2.  **Diálogo de solicitud de auto check-in** — Explica las implicaciones del proceso y permite la confirmación.
> 3.  **Diálogo de solicitud de auto check-in / Alerta de fecha de inicio de reserva** — Aparece si la fecha de inicio de la reserva difiere de la fecha actual. Permite continuar, aunque las normativas suelen exigir la transmisión en la fecha de inicio.

### 5.2. Enlace de acceso al auto check-in

Una vez solicitado, se genera un enlace único para la introducción de datos del huésped que se puede copiar y compartir con los huéspedes.

> ![Solicitar auto check-in - 2](images/usage/5_request_self_check_in/2.png)
>
> 1.  **Aviso de seguridad** — Advierte que el enlace otorga acceso directo para modificar los detalles de la reserva y debe mantenerse privado.
> 2.  **Enlace** — La URL única de auto check-in. Al hacer clic se copia directamente al portapapeles.

## 6. Revisión del auto check-in

> \[!NOTE]
> Si tu administrador desactiva la revisión manual, las reservas realizan el check-in automáticamente tras completarlo el huésped, por lo que esta sección no es aplicable.

### 6.1. Auto check-in completado

Cuando los huéspedes completan el auto check-in, el estado se actualiza a listo para check-in (azul) y el auto check-in se desactiva para bloquear el enlace de acceso del huésped.

> ![Auto check-in completado](images/usage/6_review_self_check_in/1.png)
>
> 1.  **Cambio de color en el calendario** — El color de la reserva cambia a azul indicando que está lista para el check-in.
> 2.  **Auto check-in solicitado** — Cambia a "no", deshabilitando futuras modificaciones a través del enlace de acceso inicial.
> 3.  **Estado listo para check-in** — Indica que la reserva está preparada para el check-in final.

### 6.2. Revisión de los datos de los huéspedes

Al acceder al editor de personas se muestra toda la información completada de los huéspedes para su revisión y posible modificación.

> ![Revisión de los datos de los huéspedes](images/usage/6_review_self_check_in/2.png)
>
> 1.  **Información de todos los huéspedes completada** — Muestra la lista completa de huéspedes.
> 2.  **Botón Ver firma** — Abre un diálogo que muestra la imagen de la firma enviada por el huésped.

### 6.3. Visualización de la firma del huésped

Al acceder al visor de firmas, el personal puede revisar la firma digital enviada por el huésped durante el auto check-in.

> ![Visualización de la firma del huésped](images/usage/6_review_self_check_in/3.png)
>
> 1.  **Diálogo de firma** — Modal que muestra la imagen de la firma enviada.
> 2.  **Imagen de la firma** — La firma gráfica proporcionada por el huésped.
> 3.  **Metadatos de la firma** — Marca de tiempo y detalles del envío.

## 7. Check-in

### 7.1. Solicitar check-in

Una vez cumplidos todos los requisitos, se puede solicitar el check-in desde el editor de reservas.

> ![Solicitar check-in](images/usage/7_check_in/1.png)
>
> 1.  **Botón Check-in** — Abre el diálogo de confirmación de check-in.
> 2.  **Diálogo de check-in** — Explica las implicaciones del proceso e inicia el check-in.
> 3.  **Diálogo de check-in / Alerta de fecha de inicio de reserva** — Advierte si la fecha de inicio difiere de la de hoy, permitiendo continuar con el proceso.
> 4.  **Diálogo de check-in / Botones** — Controles para enviar el check-in o cancelar.

### 7.2. Check-in pendiente

> \[!NOTE]
> Ten en cuenta que el proceso de check-in es asíncrono y puede tardar **hasta 15 minutos en completarse**.  
> Además, este retraso puede variar dependiendo de la configuración realizada por el administrador.

Tras el envío a SES, el estado se actualiza a "Pendiente de check-in" y el registro se bloquea para su edición.

> ![Check-in pendiente](images/usage/7_check_in/2.png)
>
> 1.  **Indicador de solo lectura** — Muestra que la reserva está bloqueada a la espera de respuesta de SES.
> 2.  **Estado pendiente de check-in** — Indica que el procesamiento del check-in está activo.
> 3.  **Registro de comunicaciones / Solicitud de check-in** — Muestra el estado de la solicitud (aquí pendiente de transmisión).

### 7.3. Check-in exitoso

> \[!NOTE]
> Los fallos en el check-in siguen los mismos pasos de resolución que el [rechazo de confirmación](#43-rechazo-de-confirmación).

Tras un check-in exitoso, el estado cambia a "Check-in realizado" y permanece bloqueado permanentemente como paso final del flujo de trabajo.

> ![Check-in - 3](images/usage/7_check_in/3.png)
>
> 1.  **Indicador de solo lectura** — Indica que el registro está bloqueado permanentemente.
> 2.  **Estado check-in realizado** — Confirma la finalización exitosa del check-in.
> 3.  **Registro de comunicaciones / Check-in exitoso** — Registra la transmisión exitosa.

## 8. Cancelación

> \[!WARNING]
> Si no se intentaron comunicaciones previas (confirmación/check-in), la reserva se elimina permanentemente en lugar de cancelarse.\
> El botón cambia de naranja ("Cancelar") a rojo ("Eliminar") con el correspondiente diálogo de advertencia.

### 8.1. Solicitar cancelación

Solicita la cancelación de una reserva, que luego se transmite a SES para su procesamiento.

> ![Solicitar cancelación](images/usage/8_cancellation/1.png)
>
> 1.  **Botón Cancelar** — Abre el diálogo de cancelación.
> 2.  **Diálogo de cancelación** — Explica las consecuencias de la cancelación.
> 3.  **Diálogo de cancelación / Alerta de acción irreversible** — Advierte que la cancelación no se puede deshacer.
> 4.  **Diálogo de cancelación / Botones** — Opciones para confirmar la cancelación o abortar.

### 8.2. Cancelación pendiente

> \[!NOTE]
> Si no hay comunicaciones exitosas con SES, la cancelación se produce de inmediato.

La solicitud de cancelación aún no ha sido validada por SES.

#### 8.2.1. Cancelación no enviada

La solicitud de cancelación está pendiente de transmisión a SES.

> ![Cancelación no enviada](images/usage/8_cancellation/2.png)
>
> 1.  **Estado pendiente de cancelación** — Indica que está a la espera de transmisión a SES.
> 2.  **Registro de comunicaciones / Solicitud de cancelación** — Muestra el estado de solicitud pendiente.

#### 8.2.2. Cancelación enviada

La solicitud de cancelación ha sido enviada a SES y está esperando respuesta. Cualquier comunicación previa exitosa (confirmación/check-in) está pendiente de anulación.

> ![Cancelación enviada](images/usage/8_cancellation/3.png)
>
> 1.  **Registro de comunicaciones / Solicitud de cancelación** — Muestra la solicitud enviada a SES, esperando respuesta.
> 2.  **Registro de comunicaciones / Otras solicitudes exitosas** — Indica que las comunicaciones exitosas previas están pendientes de anulación debido a la cancelación.

### 8.3. Cancelación exitosa

La solicitud de cancelación ha sido procesada con éxito por SES y la reserva ahora está marcada como cancelada.

> ![Cancelación exitosa](images/usage/8_cancellation/4.png)
>
> 1.  **Registro de comunicaciones / Otras comunicaciones anuladas** — Confirma que las comunicaciones previas están anuladas.
> 2.  **Registro de comunicaciones / Cancelación exitosa** — Confirma la cancelación exitosa.
> 3.  **Sin botones de acción** — Indica que no hay más acciones disponibles en las reservas canceladas.

### 8.4. Apariencia de las reservas canceladas

Las reservas canceladas aparecen atenuadas (en gris) en las vistas de calendario y tabla. Siguen siendo accesibles para ver los detalles, pero no aceptan más acciones. Se pueden filtrar mediante el filtro de la columna de estado.

![Reservas canceladas](images/usage/8_cancellation/5.png)

## 9. Exportación

### 9.1. Menú de exportación

Cuando no hay cambios sin guardar, el botón de exportar está disponible en el editor de reservas.

> ![Menú de exportación](images/usage/9_export/1.png)
>
> 1.  **Botón Exportar** — Abre el menú de formatos de exportación.
> 2.  **Menú de exportación** — Menú de selección para los formatos de exportación PDF o JSON.

### 9.2. Exportar a JSON

Cuando se selecciona JSON, un diálogo muestra los datos de la reserva en una estructura de árbol jerárquica, lo que facilita la navegación y la copia.

> ![Exportar a JSON](images/usage/9_export/2.png)
>
> 1.  **Árbol JSON** — Estructura de árbol jerárquica que muestra los datos de la reserva.
> 2.  **Botones expandir/contraer** — Controles para navegar por la profundidad del JSON.
> 3.  **Botón Copiar** — Copia los datos JSON sin procesar al portapapeles.

### 9.3. Exportar a PDF

> \[!NOTE]
> Si el administrador desactiva las firmas digitales o el check-in omitió el auto check-in, el PDF reemplaza la firma digital con un recuadro de firma física.\
> Esto permite que los huéspedes firmen el documento físicamente a su llegada, garantizando el cumplimiento de los requisitos legales.

Abre un diálogo visor de PDF que muestra los documentos de reserva formateados.

![Exportar a PDF](images/usage/9_export/3.png)

***

# Anexo A: Proceso de auto check-in

Esta sección describe el flujo de trabajo del auto check-in del huésped, permitiendo al personal ayudar a los clientes cuando solicitan asistencia.

## 1. Verificación de los detalles de la reserva

> ![Verificación de los detalles de la reserva](images/usage/a_self_check_in/1_booking_verification/1.png)
>
> 1.  **Indicador de paso actual** — Resalta el paso activo en el flujo de trabajo.
> 2.  **Indicador de pasos (Stepper)** — Muestra los pasos de progreso restantes.
> 3.  **Contenido del paso** — Área de contenido principal para el paso actual.
> 4.  **Contenido del paso / Calendario** — Muestra las fechas de la reserva.
> 5.  **Contenido del paso / Detalles** — Resumen de los parámetros de la reserva.
> 6.  **Contenido del paso / Confirmación de verificación** — Casilla de verificación obligatoria que confirma que los detalles de la reserva son correctos.
> 7.  **Contenido del paso / Botón Siguiente** — Avanza al paso siguiente.

## 2. Introducción de datos de los huéspedes

### 2.1. Selector de modo de entrada predeterminado

> ![Selector de modo de entrada predeterminado](images/usage/a_self_check_in/2_info_input/1.png)
>
> 1.  **Selector** — Control principal de selección para el modo de entrada.
> 2.  **Selector / Modo escaneo** — Selecciona el escaneo automatizado de documentos de identidad.
> 3.  **Selector / Modo manual** — Selecciona la introducción manual mediante formulario.

### 2.2. Modo escaneo

> \[!NOTE]
> Se omite automáticamente si se selecciona el modo manual.

#### 2.2.1. Escanear el documento

> ![Escanear el documento](images/usage/a_self_check_in/2_info_input/2.png)
>
> 1.  **Resumen de detalles de la reserva** — Descripción general de los parámetros de la reserva.
> 2.  **Sub-indicador de pasos** — Realiza un seguimiento del progreso de entrada de los huéspedes.
> 3.  **Escáner** — Visor de cámara con marco para el documento.
> 4.  **Escáner / Instrucciones de escaneo** — Instrucciones en pantalla para la alineación.
> 5.  **Escáner / Botones de escaneo** — Captura los datos del documento o cambia al modo manual.

#### 2.2.2. Fallo de escaneo

> ![Fallo de escaneo](images/usage/a_self_check_in/2_info_input/3.png)
>
> 1.  **Mensaje de error** — Indica un fallo en el escaneo y ofrece opciones de reintento o modo manual.

### 2.3. Modo manual

> ![Modo manual](images/usage/a_self_check_in/2_info_input/4.png)
>
> 1.  **Editor de personas** — Formulario de entrada de datos del huésped.
> 2.  **Editor de personas / Campos obligatorios** — Resalta los campos obligatorios según el tipo de documento.
> 3.  **Editor de personas / Mensajes de error** — Explica los errores de validación.
> 4.  **Editor de personas / Botón Escanear** — Vuelve al escaneo de documentos.
> 5.  **Editor de personas / Botón Descartar/Siguiente** — Descarta los cambios o avanza al siguiente paso.

## 3. Firma y envío

> \[!NOTE]
> Se omite si el administrador desactiva las firmas digitales.

### 3.1. Lista de huéspedes que requieren firma

> ![Lista de huéspedes que requieren firma](images/usage/a_self_check_in/3_digital_signature/1.png)
>
> 1.  **Lista de huéspedes que requieren firma** — Muestra los huéspedes pendientes de firma digital.
> 2.  **Lista de huéspedes que requieren firma / Botón Firmar** — Abre el panel de firma digital.

### 3.2. Panel de firma

> ![Panel de firma](images/usage/a_self_check_in/3_digital_signature/2.png)
>
> 1.  **Panel de firma** — Lienzo digital de captura de firma táctil o con ratón.
> 2.  **Descargo de responsabilidad** — Texto de aceptación legal.
> 3.  **Botones de acción** — Descarta o envía la firma.

### 3.3. Visor de firma

> ![Visor de firma](images/usage/a_self_check_in/3_digital_signature/3.png)
>
> 1.  **Imagen de la firma** — Renderizado de la firma enviada.
> 2.  **Metadatos de la firma** — Marca de tiempo y detalles del envío.

### 3.4. Envío

> ![Envío](images/usage/a_self_check_in/3_digital_signature/4.png)
>
> 1.  **Lista de firmas completadas** — Confirma que todos los huéspedes han firmado.
> 2.  **Botón de envío** — Envía los datos de los huéspedes y las firmas al alojamiento.

## 4. Finalización

Pantalla de confirmación que indica la finalización exitosa del proceso de auto check-in. Los huéspedes ya pueden salir de la aplicación.

![Finalización](images/usage/a_self_check_in/4_completion.png)

# Anexo B: Ciclo de vida de la reserva

El siguiente diagrama ilustra el ciclo de vida de una reserva, mostrando sus diversos estados (codificados por colores según el estado) y las acciones disponibles representadas como flechas dirigidas entre estados.

*Nota: Este diagrama es puramente informativo para ayudar al personal a comprender el flujo de trabajo operativo.*

![Ciclo de vida de la reserva](images/usage/booking_states.png)