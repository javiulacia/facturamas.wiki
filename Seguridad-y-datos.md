Pulsa **⌃⌘L** antes de alejarte del Mac para ocultar el espacio de trabajo sin cerrar tus pestañas. Si vas a salir de la aplicación o a actualizarla, guarda antes los borradores.

## Desbloquear y ajustar el tiempo de espera

Al abrir Facturamas, macOS solicita autorización antes de iniciar la base de datos y el servicio local. Usa Touch ID si está disponible o el método que ofrezca macOS en el diálogo del sistema. Si cancelas, la aplicación queda bloqueada. Para volver a intentarlo, pulsa **Desbloquear con Touch ID** o **Desbloquear con macOS**.

En la barra de menús, abre **Facturamas → Bloquear tras inactividad**. Puedes elegir 1, 5, 15 o 30 minutos. El valor inicial es de cinco minutos sin interactuar con Facturamas. El bloqueo también se activa cuando el Mac entra en reposo o bloqueas la sesión.

Al bloquearse, se cierran las vistas previas de PDF, se ocultan las pestañas y se detienen los servicios locales. Los borradores permanecen en memoria mientras se conserva la ventana. Cerrar la ventana o salir con **⌘Q** puede descartar cambios pendientes.

Un aviso del Llavero que mencione **Safe Storage** corresponde al almacenamiento de Electron. Puede aparecer por separado, especialmente tras cambiar la firma de la aplicación. La autenticación se realiza en macOS.

## Localizar los datos

En Finder, pulsa **⇧⌘G**, escribe `~/Library/Application Support/Facturamas/` y pulsa Intro. Esa carpeta pertenece a tu cuenta del Mac y se conserva al sustituir `Facturamas.app`.

| Elemento | Contenido |
| --- | --- |
| `mongo-data/` | Base de datos local de los perfiles. |
| `pdfs/` y `logos/` | Documentos generados e imágenes locales. |
| `backup-schedules.json` | Preferencias de copias automáticas de este Mac. |
| `lock-minutes` | Tiempo de bloqueo elegido. |
| `upgrade-backups/` | Hasta cinco copias previas de la base de datos, PDF y logotipos al cambiar de versión. |

Evita modificar los archivos internos, especialmente mientras la aplicación esté abierta. Para trasladar datos a otro Mac, utiliza las [copias por perfil](https://github.com/javiulacia/facturamas/wiki/Copias-y-restauracion).

## Qué protege el bloqueo

El bloqueo controla el acceso desde la aplicación. La autenticación de la sesión no cifra por sí sola la base de datos ni los archivos exportados. Los perfiles de facturación comparten la misma sesión de macOS. Una persona que desbloquee la aplicación puede cambiar de perfil. Protege también tu cuenta del Mac y el acceso a los PDF, ZIP y JSON que descargues.

Puedes facturar sin conexión con la aplicación empaquetada. Algunas funciones utilizan la red, entre ellas la consulta de versiones disponibles, la descarga de un logotipo remoto y la sincronización de iCloud Drive cuando la configuras.

## Límites del asistente local

La preferencia para activar Apple Intelligence se guarda en el Mac por perfil. La disponibilidad se comprueba de nuevo en el propio equipo al desbloquear, al recuperar el foco y antes de generar una respuesta. Si no está disponible, los formularios manuales y la revisión bancaria siguen funcionando.

El modelo recibe una petición de texto o el contenido extraído de un justificante. En las consultas solo interpreta la pregunta. La API calcula los informes y la interfaz muestra las facturas, sin incluirlas en la conversación con el modelo. El bloqueo interrumpe el proceso de generación. Las pestañas y sus borradores pueden seguir en memoria al desbloquear. Cierra la pestaña para descartar su contenido.

Los atajos admiten únicamente cuatro destinos fijos. No permiten incluir instrucciones, datos de cliente ni importes en el enlace. Los recordatorios solo se copian al portapapeles al pulsar el botón correspondiente. Revisa el contenido antes de pegarlo en otra aplicación.
