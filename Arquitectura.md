En Facturamas 4.0.0, Electron gestiona la sesión de macOS, React presenta el espacio de trabajo y la API de Go aplica las reglas de facturación. Los tres se ejecutan en el Mac del usuario.

La sesión y el almacenamiento viven en el Mac. Las líneas discontinuas indican la copia opcional que macOS puede sincronizar y la comprobación pública de la sede a petición del usuario.

```mermaid
flowchart TD
    A["Control de acceso local"] --> B["Electron · sesión y ventanas"]
    B --> C["Interfaz React · 5174"]
    C -->|"Peticiones del perfil"| D["API Go · 3001"]
    D --> E[("MongoDB local · 27027")]
    D --> F["Archivos PDF y logotipos"]
    B --> G["Programador de copias"]
    G -->|"Solicita una exportación"| D
    D -->|"JSON del perfil"| G
    G -.-> H["Carpeta de iCloud Drive"]
    C --> I["Calendario y respuestas por ejercicio"]
    B --> J["Auxiliar Swift de Hacienda"]
    J --> K["Llavero de macOS"]
    B -.-> L["Sede pública de la AEAT · HTTPS"]
```

## Procesos y responsabilidades

| Componente | Dónde empezar a leer | Responsabilidad |
| --- | --- | --- |
| Escritorio | [desktop/main.mjs](https://github.com/javiulacia/facturamas/blob/v4.0.0/desktop/main.mjs) | Gestiona la instancia de la aplicación, la ventana, los menús, los procesos locales y las solicitudes de la sesión. |
| Puente con macOS | [desktop/preload.cjs](https://github.com/javiulacia/facturamas/blob/v4.0.0/desktop/preload.cjs) | Expone las opciones de seguridad, órdenes de teclado y operaciones de Hacienda y de copias de iCloud a la interfaz mediante IPC. |
| Justificantes | [desktop/mac/documents.mjs](https://github.com/javiulacia/facturamas/blob/v4.0.0/desktop/mac/documents.mjs) | Gestiona el selector nativo por perfil y verifica la escritura de un adjunto confirmado por la API. |
| Interfaz | [frontend/src/App.tsx](https://github.com/javiulacia/facturamas/blob/v4.0.0/frontend/src/App.tsx) | Carga perfiles, muestra el alta inicial y mantiene las pestañas de cada espacio de trabajo. |
| API | [backend/cmd/main.go](https://github.com/javiulacia/facturamas/blob/v4.0.0/backend/cmd/main.go) | Conecta MongoDB, crea servicios y repositorios y registra las rutas de Gin. |
| Persistencia | [Configuración del servidor](https://github.com/javiulacia/facturamas/blob/v4.0.0/backend/internal/config/config.go) | Define la conexión a MongoDB y las carpetas para PDF y logotipos. |

## Del desbloqueo a la primera vista

1. Electron aplica las [preferencias locales](https://github.com/javiulacia/facturamas/blob/v4.0.0/desktop/mac/security.mjs) antes de abrir los servicios. La [ventana de bloqueo](https://github.com/javiulacia/facturamas/blob/v4.0.0/desktop/mac/window.mjs) admite macOS, PIN o contraseña. Si se permite el inicio directo, solo se omite la identificación tras salir normalmente con la sesión abierta.
2. Una vez autorizado el acceso, Electron inicia el servidor de archivos de la interfaz. Si detecta un cambio de versión con datos anteriores, prepara una copia antes de abrir MongoDB.
3. Arranca MongoDB con almacenamiento persistente y luego el servicio Go. Electron comprueba que `/health` responde con el identificador de la instancia que acaba de iniciar.
4. React consulta `GET /api/profiles`. Una lista vacía abre el alta inicial. Si hay perfiles, se selecciona el guardado cuando sigue disponible y, en su defecto, el predeterminado o el primero de la lista.
5. Con el espacio de trabajo abierto, el [programador de copias](https://github.com/javiulacia/facturamas/blob/v4.0.0/desktop/mac/backup-scheduler.mjs) comprueba las tareas pendientes de cada perfil.

El escritorio usa la dirección local `127.0.0.1`. La interfaz escucha en el puerto `5174`, la API en `3001` y MongoDB en `27027`. La ruta de datos de la cuenta es `~/Library/Application Support/Facturamas/`. Sustituir el paquete de la aplicación conserva esa carpeta.

## Del listado al formulario

Cada [pestaña](https://github.com/javiulacia/facturamas/blob/v4.0.0/frontend/src/workspace/ViewPane.tsx) mantiene su propia ruta. En Clientes, Contactos y Programaciones, [RecordList](https://github.com/javiulacia/facturamas/blob/v4.0.0/frontend/src/components/RecordList.tsx) conserva el texto de búsqueda y el criterio de ordenación mientras esté abierto. El alta usa la ruta `/new` de la sección y la edición usa `/:id/edit`.

El [formulario de agenda](https://github.com/javiulacia/facturamas/blob/v4.0.0/frontend/src/pages/AddressBookForm.tsx) y el [formulario de programación](https://github.com/javiulacia/facturamas/blob/v4.0.0/frontend/src/pages/InvoiceScheduleForm.tsx) cargan la ficha por identificador. Si la consulta falla, ofrecen reintentar la lectura. Cuando se vuelve a una pestaña de edición, el formulario conserva el borrador en memoria. Al guardar, la aplicación vuelve al listado y actualiza sus datos. Si el usuario cerró el listado, la pestaña del formulario pasa a mostrarlo.

## Hacienda y calendario fiscal

La [vista fiscal](https://github.com/javiulacia/facturamas/blob/v4.0.0/frontend/src/pages/FiscalCalendarPage.tsx) combina las [reglas por perfil](https://github.com/javiulacia/facturamas/blob/v4.0.0/frontend/src/hacienda/rules.ts) con [calendarios anuales](https://github.com/javiulacia/facturamas/blob/v4.0.0/frontend/src/hacienda/calendars.ts) incluidos en la aplicación. Las [respuestas y anotaciones](https://github.com/javiulacia/facturamas/blob/v4.0.0/frontend/src/hacienda/records.ts) usan una clave de almacenamiento local por perfil, tipo y ejercicio.

El [proceso principal](https://github.com/javiulacia/facturamas/blob/v4.0.0/desktop/mac/hacienda.mjs) valida origen, sesión desbloqueada, perfil activo e instancia local. El [auxiliar Swift](https://github.com/javiulacia/facturamas/blob/v4.0.0/desktop/native/hacienda/Command.swift) gestiona las operaciones con el Llavero. La [comprobación HTTPS](https://github.com/javiulacia/facturamas/blob/v4.0.0/desktop/mac/aeat.mjs) se limita a una petición pública sin certificado ni redirecciones. La [identificación ante la AEAT](https://github.com/javiulacia/facturamas/wiki/Hacienda#comprobar-el-acceso-y-contrastar-el-censo) se confirma manualmente en el navegador.

## Logotipo por perfil

El [selector de imagen](https://github.com/javiulacia/facturamas/blob/v4.0.0/frontend/src/pages/ProfileLogo.tsx) permite previsualizar un archivo en memoria. Al guardar, el [formulario](https://github.com/javiulacia/facturamas/blob/v4.0.0/frontend/src/pages/Settings.tsx) envía la imagen en Base64 o la URL a la [API local](https://github.com/javiulacia/facturamas/wiki/API-local#logotipo-del-perfil). La API gestiona la descarga de las imágenes remotas.

El [servicio de logotipos](https://github.com/javiulacia/facturamas/blob/v4.0.0/backend/internal/services/logo_asset.go) valida la imagen y guarda el original en `logos/` con un nombre que identifica el perfil y el contenido. MongoDB conserva la referencia local en `logoUrl`. El generador de PDF lee la imagen local y la [copia del perfil](https://github.com/javiulacia/facturamas/blob/v4.0.0/backend/internal/services/backup_logo.go) incluye el original disponible con su huella SHA-256.

## Cómo se guarda una factura

El [cliente HTTP de React](https://github.com/javiulacia/facturamas/blob/v4.0.0/frontend/src/services/api.ts) envía el identificador del perfil activo en `X-Profile-Id`. Antes de que salga la petición, Electron añade la credencial de la sesión. La [API local](https://github.com/javiulacia/facturamas/wiki/API-local) comprueba la autorización y resuelve el perfil.

El [servicio de facturas](https://github.com/javiulacia/facturamas/blob/v4.0.0/backend/internal/services/invoice.go) reserva un número para esa combinación de perfil y serie, guarda los datos del emisor y del cliente con la factura y recalcula los importes. El [repositorio](https://github.com/javiulacia/facturamas/blob/v4.0.0/backend/internal/repositories/invoice.go) actualiza el contador de forma atómica en la colección `counters`. Cuando se recuperan documentos antiguos, también tiene en cuenta el número impreso.

- **Si falla la inserción tras la reserva**, puede quedar un hueco en la numeración.
- **Si falla la generación del PDF tras guardar la factura**, la factura sigue registrada y el servicio vuelve a intentarlo al descargarla. Comprueba el listado antes de volver a emitir.
- **Si se reintenta una conversión o emisión programada**, una clave estable permite reconocer la factura generada por esa operación.

Las listas que permanecen abiertas en otras pestañas conservan su búsqueda y su desplazamiento. Al volver a una pestaña, la [lógica de actualización](https://github.com/javiulacia/facturamas/blob/v4.0.0/frontend/src/workspace/refresh.ts) detecta si hubo escrituras y recarga los datos necesarios.

## Qué ocurre al bloquear

El controlador desvincula la vista de trabajo, cierra las previsualizaciones de PDF e invalida la credencial. Electron detiene el programador de copias, espera a que termine el servicio Go y después cierra MongoDB. El siguiente desbloqueo espera a que acabe ese proceso. Los borradores en memoria se conservan durante el bloqueo y se pierden al cerrar la ventana sin guardarlos.

## Borradores con Apple Intelligence

El ejecutable Swift `bin/facturamas-assistant` se compila con `npm run build:assistant` desde desktop. Foundation Models se enlaza de forma débil. El proceso comprueba versión, disponibilidad e idioma en cada solicitud. El puente IPC solo acepta el marco principal desbloqueado del origen local. Una sesión nueva procesa cada texto por entrada estándar, con un límite de 4000 caracteres y 60 segundos. El bloqueo cancela las tareas. Los datos del borrador pasan por un esquema de validación y la API conserva el control de numeración e impuestos.

## Consultas de facturación

El modelo interpreta la pregunta sin recibir los registros de facturación. El cliente valida los filtros, calcula las fechas de calendario y consulta `GET /api/reports/invoices`. Go comprueba el identificador de perfil explícito, suma céntimos por moneda y devuelve una proyección sin líneas ni direcciones. La consulta evita la emisión de programaciones pendientes.

## Digitalizar gastos

El lector local usa PDFKit para el texto de un PDF y Vision para imágenes y páginas escaneadas. Lee como máximo los primeros y últimos 2000 caracteres si el documento supera los 4000. Foundation Models extrae una propuesta que se contrasta con el texto antes de presentarla. El proceso acepta un documento en base64 por entrada estándar y se cancela al bloquear la sesión. La API recibe los campos confirmados, sin el archivo ni el texto reconocido.

## Conciliación, análisis y programaciones

Las sugerencias se calculan sobre los movimientos del perfil y las facturas pendientes del informe. Los avisos de importe inusual comparan contra tres veces la mediana de al menos cinco movimientos del mismo signo y moneda. Las comparativas anuales emplean céntimos enteros y omiten el porcentaje cuando la base es cero o negativa. La frecuencia y el calendario se obtienen del texto explícito, separados de la extracción de conceptos. Los borradores de programación bloquean las fechas de inicio pasadas.

## Siri, Atajos y redacción asistida

Con Xcode completo, `scripts/build-intents-mac.mjs` compila y valida los metadatos de cuatro acciones de [App Intents](https://developer.apple.com/documentation/appintents/app-extension). Se firma la extensión aislada en `Contents/Extensions/FacturamasIntents.appex`. El empaquetador busca Xcode en `DEVELOPER_DIR` o en `/Applications/Xcode.app`. Con solo las herramientas de línea de comandos se mantienen los enlaces locales. Solo se admiten cuatro URL exactas, sin datos ni parámetros. Se entrega el último destino durante dos minutos tras recibir la petición, cuando la sesión y el perfil estén disponibles. La integración con Apple Intelligence sigue sujeta al estado real del modelo en el equipo.

## Persistencia contable

La colección `accounting_events` conserva la secuencia y el identificador de solicitud de cada perfil. La API reconstruye los libros a partir de esos eventos. La copia v5 incluye los eventos y comprueba su correspondencia con los documentos antes de restaurar.

## Consultas y operaciones del asistente

En Chat, el puente de Electron asigna un proceso Swift a cada conversación y valida el origen, el perfil y el turno. El modelo mantiene contexto en memoria con una sesión de Foundation Models y propone una operación de una lista cerrada. La interfaz valida los argumentos y muestra la ayuda progresivamente. Al bloquear se cierran los procesos y se invalidan las respuestas pendientes. El componente [Queries](https://github.com/javiulacia/facturamas/blob/v4.0.0/frontend/src/assistant/Queries.tsx) conserva hasta 20 intercambios en memoria. Las correcciones del borrador pasan por la validación de campos y moneda antes de abrir el formulario. La interfaz comprueba los filtros y realiza lecturas con el perfil explícito. Los importes se obtienen de los documentos y de las funciones de cálculo de los libros. La memoria de tarifas es una consulta voluntaria al historial y no añade una base de datos.

La repetición de facturas valida emisor, moneda, NIF y totales antes de pasar las líneas al formulario de alta. Las previsiones leen las programaciones sin activar la generación de vencidas. La API sigue asignando la numeración al emitir desde el formulario.

## Herramientas de lectura financiera

La sesión nativa propone una fuente. La aplicación valida los filtros antes de consultar los datos y conserva el periodo en la pestaña. [Resumen trimestral](https://github.com/javiulacia/facturamas/blob/v4.0.0/frontend/src/assistant/quarterTools.ts) y [comparación de ventas](https://github.com/javiulacia/facturamas/blob/v4.0.0/frontend/src/assistant/salesCompare.ts) realizan lecturas acotadas al perfil y calculan las variaciones localmente. Al preguntar por el IVA tras una consulta de ventas se preservan los filtros del informe. La comparación de libros sigue el trimestre seleccionado.

## Propuesta de documento por pestaña

[editProposal](https://github.com/javiulacia/facturamas/blob/v4.0.0/frontend/src/assistant/editProposal.ts) interpreta una modificación del último mensaje. Si hace falta identificar un valor en lenguaje libre, comprueba el fragmento propuesto por Apple antes de aplicar el cambio. [draftTurns](https://github.com/javiulacia/facturamas/blob/v4.0.0/frontend/src/assistant/draftTurns.ts) verifica las unidades, los importes y las líneas. El formulario vuelve a comprobar la propuesta. El NIF seleccionado pertenece al perfil activo y no se añade a la sesión del modelo. Solo se conserva un paso de deshacer.

## Memoria del chat desde 3.9.0

La propuesta vive en el [estado de trabajo de la pestaña](https://github.com/javiulacia/facturamas/blob/v4.0.0/frontend/src/assistant/workContext.ts), separado del último resultado de lectura. El asistente local recibe los turnos recientes, los campos que faltan y el estado de búsqueda. El [adaptador de clientes](https://github.com/javiulacia/facturamas/blob/v4.0.0/frontend/src/assistant/customerTool.ts) valida el término y aplica la identidad localmente. Una ficha ambigua o un error de lectura mantienen los campos previos.
