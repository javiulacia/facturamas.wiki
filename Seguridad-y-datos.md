Pulsa **⌃⌘L** antes de alejarte del Mac para ocultar el espacio de trabajo sin cerrar tus pestañas. Si vas a salir de la aplicación o a actualizarla, guarda antes los borradores.

## Personalizar la seguridad

Abre **Configuración → Seguridad** en la aplicación de macOS. El bloqueo se aplica a todos los perfiles de tu cuenta en ese Mac. Puedes consultar el método actual antes de pulsar **Bloquear ahora**.

1. En **Cuándo bloquear**, decide si quieres identificarte al iniciar Facturamas. Si lo desactivas, sal normalmente con la aplicación desbloqueada para que el próximo inicio sea directo. Si sales con la aplicación bloqueada o fuerzas el cierre, tendrás que desbloquearla al volver.
2. Activa o desactiva **Bloquear por inactividad**. Puedes elegir 1, 5, 10, 15, 30 o 60 minutos. El valor inicial es de cinco minutos. Al actualizar se mantiene el intervalo anterior. El menú **Facturamas → Bloquear tras inactividad** cambia el mismo ajuste.
3. Decide si quieres bloquear al suspender el Mac o bloquear la pantalla. Aunque desactives esta opción, el tiempo de inactividad sigue contando si lo activaste. Cambiar de usuario en macOS siempre bloquea Facturamas.
4. En **Cómo desbloquear**, elige la autenticación de macOS con Touch ID si está disponible, un PIN de 6 a 12 dígitos o una contraseña de Facturamas de 10 a 128 caracteres. Introduce dos veces la nueva credencial. Se usará el mismo método al iniciar y al volver a una sesión bloqueada.
5. Pulsa **Guardar seguridad** y confirma el cambio en el diálogo de macOS. Si cancelas, los ajustes anteriores siguen vigentes. Comprueba el resultado con **⌃⌘L**.

## Recuperar el acceso

Si olvidas tu PIN o contraseña de Facturamas, usa la opción de macOS en la pantalla de bloqueo. Una vez dentro, abre **Seguridad** y selecciona **Cambiar PIN** o **Cambiar contraseña**. El desbloqueo con macOS conserva tu credencial anterior hasta que la reemplaces.

Tras tres intentos erróneos comienza una espera de cinco segundos. Con cada nuevo error la espera se duplica hasta cinco minutos. Reiniciar la aplicación mantiene el plazo. La recuperación con macOS sigue disponible durante la espera.

Al bloquearse, se cierran las vistas previas de PDF, se ocultan las pestañas y se detienen los servicios locales. Los borradores permanecen en memoria mientras se conserva la ventana. Cerrar la ventana o salir con **⌘Q** puede descartar cambios pendientes.

Un aviso del Llavero que mencione **Safe Storage** corresponde al almacenamiento de Electron. Puede aparecer por separado, especialmente tras cambiar la firma de la aplicación. La autenticación se realiza en macOS.

## Localizar los datos

En Finder, pulsa **⇧⌘G**, escribe `~/Library/Application Support/Facturamas/` y pulsa Intro. Esa carpeta pertenece a tu cuenta del Mac y se conserva al sustituir `Facturamas.app`.

| Elemento | Contenido |
| --- | --- |
| `mongo-data/` | Base de datos local de los perfiles. |
| `pdfs/` y `logos/` | Documentos generados e imágenes locales. |
| `backup-schedules.json` | Preferencias de copias automáticas de este Mac. |
| `hacienda-identities/` | Referencia local del certificado elegido por perfil en este equipo. |
| `Documentos/Gastos/Perfil-<id>/` | Carpeta local inicial para los justificantes que adjuntas al guardar gastos. |
| `expense-documents-<id>.json` | Preferencias de destino del perfil en este Mac y autorización de carpeta si procede. |
| `security.bin` | Ajustes y estado del bloqueo cifrados mediante el Llavero del Mac. Para el PIN o la contraseña se guarda un verificador derivado con scrypt. Se excluye de las copias JSON. |
| `lock-minutes` | Intervalo de versiones anteriores que se conserva al actualizar. |
| `upgrade-backups/` | Hasta cinco copias previas de la base de datos, PDF y logotipos al cambiar de versión. |

Evita modificar los archivos internos, especialmente mientras la aplicación esté abierta. Para trasladar datos a otro Mac, utiliza las [copias por perfil](https://github.com/javiulacia/facturamas/wiki/Copias-y-restauracion).

## Qué protege el bloqueo

El bloqueo controla el acceso desde la aplicación. La autenticación de la sesión no cifra por sí sola la base de datos ni los archivos exportados. Los perfiles de facturación comparten la misma sesión de macOS. Una persona que desbloquee la aplicación puede cambiar de perfil. Protege también tu cuenta del Mac y el acceso a los PDF, ZIP y JSON que descargues.

Las copias de justificantes en disco local o iCloud Drive se pueden abrir desde Finder aunque Facturamas esté bloqueada. Elige una ubicación privada y comprueba con quién la compartes.

Puedes facturar sin conexión con la aplicación empaquetada. Algunas funciones utilizan la red, entre ellas la consulta de versiones disponibles, la descarga de un logotipo remoto y la sincronización de iCloud Drive cuando la configuras.

## Certificado de Hacienda

En [Hacienda](https://github.com/javiulacia/facturamas/wiki/Hacienda), la selección de identidad, la elección de archivos y la contraseña de importación se gestionan en diálogos nativos. **Desvincular** retira la referencia y conserva la identidad en el Llavero. El archivo, la contraseña y la clave privada quedan fuera del asistente, la API y las copias de Facturamas.

**Probar conexión con la AEAT** comprueba el certificado local y realiza una petición pública HTTPS sin adjuntarlo. La identificación en la sede se realiza en el navegador. Los resultados son temporales. Las respuestas y anotaciones del calendario se conservan en el almacenamiento local de la aplicación por perfil y ejercicio.

## Límites del asistente local

La preferencia para activar Apple Intelligence se guarda en el Mac por perfil. La disponibilidad se comprueba de nuevo en el propio equipo al desbloquear, al recuperar el foco y antes de generar una respuesta. Si no está disponible, los formularios manuales y la revisión bancaria siguen funcionando.

El modelo recibe una petición de texto o el contenido extraído de un justificante. En las consultas solo interpreta la pregunta. La API calcula los informes y la interfaz muestra las facturas, sin incluirlas en la conversación con el modelo. El bloqueo interrumpe el proceso de generación. Las pestañas y sus borradores pueden seguir en memoria al desbloquear. Cierra la pestaña para descartar su contenido.

Los atajos admiten únicamente cuatro destinos fijos. No permiten incluir instrucciones, datos de cliente ni importes en el enlace. Los recordatorios solo se copian al portapapeles al pulsar el botón correspondiente. Revisa el contenido antes de pegarlo en otra aplicación.
