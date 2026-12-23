Elige el entorno según el cambio que vas a probar. Para modificar un formulario basta con Vite y la API de desarrollo. Para comprobar un bloqueo, los menús o el puente con macOS necesitas Electron.

## Preparar el entorno

Trabaja desde la raíz de un clon del proyecto. La versión 4.0.0 utiliza macOS 14 o posterior en Apple Silicon, las herramientas de línea de comandos de Xcode, Node.js 24 o posterior con npm y Go 1.26 o posterior.

```bash
npm ci --prefix frontend
npm ci --prefix desktop
```

| Entorno | Interfaz | API | MongoDB |
| --- | --- | --- | --- |
| Escritorio | `5174` | `3001` | `27027` |
| Aplicación web de desarrollo | `5173` | `3000` | `27017` por defecto |

Mantén los servicios de desarrollo accesibles solo desde el equipo local. Utiliza perfiles y documentos ficticios. El modo de desarrollo de Electron puede compartir el directorio de datos de la aplicación instalada.

## Probar la interfaz y la API

Con una instancia de MongoDB de desarrollo que escuche en `127.0.0.1:27017`, arranca Go en una primera terminal. Este ejemplo selecciona una base específica y guarda los archivos que se generen en un directorio temporal.

```bash
cd backend
datos="$(mktemp -d)"
MONGODB_URI=mongodb://127.0.0.1:27017 DB_NAME=facturamas_dev \
  PDF_OUTPUT_DIR="$datos/pdfs" LOGO_STORAGE_DIR="$datos/logos" \
  go run ./cmd
```

Los registros de `facturamas_dev` permanecen en la instancia que hayas elegido. La carpeta temporal contiene únicamente los archivos. Si quieres conservarlos entre ejecuciones, utiliza rutas estables reservadas para desarrollo.

En otra terminal, desde la raíz, verifica la [API local](https://github.com/javiulacia/facturamas/wiki/API-local) y abre Vite.

```bash
curl -fsS http://127.0.0.1:3000/health
VITE_API_URL=http://127.0.0.1:3000/api npm run dev --prefix frontend
```

Abre la dirección indicada por Vite. Si eliges otro puerto, incluye el origen correspondiente en `CORS_ALLOWED_ORIGINS` al arrancar Go.

Como alternativa, `./start.sh` levanta los tres servicios con Docker Compose y sus propios volúmenes. Si ya hay contenedores antiguos, revisa antes la [migración de logotipos](https://github.com/javiulacia/facturamas/blob/v4.0.0/README.md#migración-de-docker).

## Probar el escritorio

Para abrir la aplicación en desarrollo, usa `npm run dev --prefix desktop`. Este comando compila la interfaz y el binario Go antes de iniciar Electron. Puede descargar el ejecutable de MongoDB la primera vez. Para probar una instalación vacía, utiliza una cuenta de macOS separada.

La prueba `npm run test:mac:window --prefix desktop` utiliza una ventana de Electron con autenticación simulada. Comprueba que se liberan las áreas de arrastre y que el escritorio se puede recuperar tras la salida del proceso de la interfaz. La validación de Touch ID físico se realiza aparte.

## Ejecutar las comprobaciones

`bash scripts/check.sh` compara las versiones de ambos manifiestos y revisa Go, ESLint, Vitest, la compilación web, la sintaxis de los scripts y las pruebas de escritorio. También valida la configuración de Docker Compose si está disponible.

**Las pruebas de integración de MongoDB se omiten cuando falta `FACTURAMAS_TEST_MONGOD`.** Tras [compilar la aplicación](https://github.com/javiulacia/facturamas/wiki/Instalacion-y-actualizacion) en la ruta predeterminada, puedes ejecutarlas con el motor que incluye el paquete.

```bash
export FACTURAMAS_TEST_MONGOD="$PWD/desktop/out/Facturamas-darwin-arm64/Facturamas.app/Contents/Resources/app.asar.unpacked/bin/mongodb/mongod"
test -x "$FACTURAMAS_TEST_MONGOD" && bash scripts/check.sh
```

La variable debe apuntar al **ejecutable**. Las [pruebas de integración](https://github.com/javiulacia/facturamas/blob/v4.0.0/backend/internal/services/profile_backup_mongo_test.go) arrancan una instancia temporal en un puerto libre y crean sus propios datos.

Para aislar un fallo, ejecuta desde la raíz el comando más específico.

| Área | Comando |
| --- | --- |
| Alta de perfiles en la interfaz | `npm test --prefix frontend -- --run src/App.test.tsx` |
| Estado de las pestañas y cierre múltiple | `npm test --prefix frontend -- --run src/workspace/tabs.test.ts src/App.test.tsx` |
| Borradores y accesos a la configuración contable | `npm test --prefix frontend -- --run src/pages/Settings.test.tsx` |
| Pago, miniatura y selección del logotipo | `npm test --prefix frontend -- --run src/pages/ProfileLogo.test.tsx` |
| Logotipos en la API, el PDF y la copia del perfil | `go -C backend test ./internal/handlers ./internal/services -run Logo` |
| Trimestres, saldos, vencimientos y previsión anual | `npm test --prefix frontend -- --run src/pages/DashboardPage.test.tsx src/pages/dashboardMetrics.test.ts src/pages/dashboardForecast.test.ts` |
| Formularios de agenda y programaciones | `npm test --prefix frontend -- --run src/pages/RecordNavigation.test.tsx` |
| Primera alta en la API | `go -C backend test ./internal/handlers -run TestFirstProfileWithoutProfileHeader -v` |
| Integridad de facturas con MongoDB temporal | `go -C backend test -race -count=1 ./internal/services -run TestInvoiceIntegrityMongo -v` |
| Sesión, servidor local y copias | `npm run test:mac --prefix desktop` |

Las [pruebas de navegación](https://github.com/javiulacia/facturamas/blob/v4.0.0/frontend/src/pages/RecordNavigation.test.tsx) usan respuestas simuladas para comprobar que una edición mantiene el filtro del listado, que cancelar protege los borradores y que una lectura fallida impide sobrescribir una ficha. Para probar la interfaz a mano, busca una ficha, ábrela y cambia de pestaña antes de guardarla. Vuelve al borrador y confirma que mantiene lo escrito. Reduce el ancho de la ventana para comprobar la presentación en tarjetas.

Antes de [publicar una versión](https://github.com/javiulacia/facturamas/wiki/Publicacion-de-versiones), ejecuta `bash scripts/check.sh --audit` con `govulncheck` en el PATH y conexión a internet. Esta opción añade el análisis de Go y las auditorías completas de npm de ambos proyectos. El [script de verificación](https://github.com/javiulacia/facturamas/blob/v4.0.0/scripts/check.sh) contiene la secuencia exacta de comprobaciones.

## Pruebas del modelo local

Para compilar la integración con Apple Intelligence necesitas el SDK de macOS 26 o posterior. Comprueba la versión con `xcrun --show-sdk-version`. En tiempo de ejecución se comprueban macOS 26 o posterior, la disponibilidad del modelo local y el idioma español. Si falta algún requisito, los formularios manuales siguen disponibles desde macOS 14.

Desde desktop ejecuta `npm run build:assistant` y luego `FACTURAMAS_TEST_MODEL=1 FACTURAMAS_TEST_ASSISTANT="$PWD/bin/facturamas-assistant" npm run test:mac` en un Mac compatible. Las peticiones de prueba contienen datos ficticios.

## Probar Atajos

Compila con Xcode completo. Tras empaquetar, comprueba la firma y la presencia de `Contents/Extensions/FacturamasIntents.appex`. El proceso de compilación comprueba las cuatro acciones en los metadatos. La prueba `npm run test:mac:assistant --prefix desktop` simula la apertura desde el sistema en una ventana aislada. Para probar Siri de extremo a extremo, instala la aplicación, ábrela y espera a que Atajos registre las acciones. Comprueba las [frases y los enlaces](https://github.com/javiulacia/facturamas/wiki/Asistente-local) después de desbloquear.

## Pruebas contables

Desde la raíz, ejecuta `bash scripts/check.sh` con `FACTURAMAS_TEST_MONGOD` apuntando al binario local de MongoDB para incluir la batería de integración. El ejecutable debe poder escuchar en una dirección local temporal. Las pruebas crean sus propias carpetas de datos.

- `TestAcceptance` comprueba netos, IVA, sumas y saldos en cinco modalidades de perfil.
- `TestLedgerRecoveryAndIsolationMongo` simula un corte, una operación con revisión obsoleta y una restauración selectiva con dos perfiles.
- `TestYearEndAndFollowingYear` reconstruye el cierre y verifica la apertura en dos calendarios.
- `TestAdvanceAndLateBankStatement` y `TestSpecialPurchases` verifican anticipos, conciliación, divisas, impuestos, reversiones y repetición del historial.

El [plan y el seguimiento por versión](https://github.com/javiulacia/facturamas/blob/main/PLAN_CONTABILIDAD.md) distinguen los controles probados del trabajo de validación profesional pendiente.

## Comprobar el chat de la 3.9.0

Consulta el [plan y las mediciones del asistente](https://github.com/javiulacia/facturamas/blob/v4.0.0/PLAN_ASISTENTE.md). El banco de conversaciones ficticias se valida con `node scripts/assistant-eval.mjs --check`. La medida de la ruta elegida por Swift debe complementarse con pruebas en Electron y comprobaciones de los cálculos.

Prueba «hola» y comprueba que se recibe una bienvenida sin solicitar informes. Escribe «Quiero hacer una factura» y responde «Taller Norte», «soporte», «8 horas», «65» y «mejor 6 horas». Debe quedar una propuesta con seis horas a la misma tarifa, pendiente de revisión. Comprueba que **Limpiar conversación** retira el contexto y que cancelar una solicitud recupera el texto. Las pruebas de [interacción del chat](https://github.com/javiulacia/facturamas/blob/v4.0.0/frontend/src/assistant/Chat.test.tsx) automatizan esta secuencia con datos ficticios.

Las pruebas de interfaz cubren el contexto por perfil, las consultas contables, la recuperación de tarifas y las previsiones de recurrencia. En macOS, comprueba también el flujo de dos líneas con el modelo del sistema. La prueba intercepta el tráfico de la ventana aislada y comprueba que la revisión del borrador no escriba datos.

Desde la raíz del proyecto, ejecuta los comandos siguientes.

```bash
npm run build:desktop --prefix desktop
FACTURAMAS_TEST_MODEL=1 FACTURAMAS_TEST_ASSISTANT="$PWD/desktop/bin/facturamas-assistant" npm run test:mac:assistant --prefix desktop
```

### Comprobación de la 3.9.0

Usa dos clientes ficticios que compartan una parte de su nombre. Pide un presupuesto a ese nombre corto. Pide al asistente buscar y completar la razón social. Precisa la empresa con otra palabra del nombre y pregunta qué quedaba por hacer. Debe conservar el importe y el tipo de documento sin copiar al modelo el NIF de la ficha. Comprueba los escenarios de lectura fallida y búsqueda sin resultados en [ContextChat.test.tsx](https://github.com/javiulacia/facturamas/blob/v4.0.0/frontend/src/assistant/ContextChat.test.tsx).

### Resultados anteriores del asistente 3.4.0

El modelo escogió la operación esperada en 69 de 75 peticiones iniciales de documentos y 54 de 63 seguimientos. Las pruebas separadas de interfaz verifican la base de 390 €, la validez de 30 días y el cambio de cliente con confirmación. Consulta el [desglose por versión](https://github.com/javiulacia/facturamas/blob/v4.0.0/PLAN_ASISTENTE.md#mediciones-de-las-entregas) para interpretar los datos y las limitaciones. Para corregir una línea, especifica su número y revisa la vista previa.

### Memoria por perfil

Elige una ficha de prueba y registra un alias. Comprueba que otra empresa del mismo nombre requiere elegir y que el alias no aparece al cambiar de perfil. Un presupuesto con precio indicado debe conservar ese precio al aplicar la preferencia. Prueba también con precio cero y con una divisa distinta. Borra la memoria de prueba al finalizar.

### Informes de 3.9.0

Verifica el cambio de periodo, los abonos, las reversiones y un cobro parcial con [recorridos de conversación](https://github.com/javiulacia/facturamas/blob/v4.0.0/frontend/src/assistant/TaskJourneys.test.tsx) e [informes](https://github.com/javiulacia/facturamas/blob/v4.0.0/frontend/src/assistant/FinanceInsights.test.tsx). Las pruebas de interfaz simulan el modelo. Las [sesiones nativas](https://github.com/javiulacia/facturamas/blob/v4.0.0/tests/assistant-session-native.test.mjs) prueban por separado Apple Intelligence con datos ficticios.

En las conversaciones reservadas de 3.9.0 coincidieron 33 de 38 clasificaciones nativas. La sesión aislada no recibe los filtros y borradores que mantiene la interfaz. Consulta el [método y las diferencias](https://github.com/javiulacia/facturamas/blob/v4.0.0/PLAN_ASISTENTE.md#evaluación-de-390) y las comprobaciones en Electron antes de interpretar el resultado.

## Probar la seguridad de la 3.9.1

Ejecuta `npm run test:mac --prefix desktop` tras instalar las dependencias de escritorio y de interfaz. Las [pruebas de seguridad](https://github.com/javiulacia/facturamas/blob/v4.0.0/tests/mac-security.test.mjs) comprueban la autorización de los cambios, la espera por intentos fallidos y el inicio tras cerrar. Ejecuta `npm run test:mac:window --prefix desktop` para probar el puente y la pantalla con Electron, una carpeta de usuario temporal y autenticación simulada.

En un Mac de prueba, comprueba el desbloqueo real con macOS y cancela el guardado de un cambio para verificar que se conserva la configuración anterior. Con un PIN de prueba, desactiva la solicitud al inicio y comprueba la diferencia entre salir normalmente con la sesión abierta y salir tras pulsar **⌃⌘L**.

## Probar los justificantes de la 3.9.2

Ejecuta `node --test tests/documents.test.mjs` para comprobar los destinos, el aislamiento de perfiles, la desconexión de iCloud y los reintentos con archivos temporales. Las pruebas de Go con MongoDB temporal validan el alta, la edición, la sustitución, el hash y la restauración de los originales. Las pruebas de interfaz cubren la selección manual y la digitalización.

## Comprobar la eliminación de datos en la 3.9.3

Las [pruebas de Gestión de datos](https://github.com/javiulacia/facturamas/blob/v4.0.0/frontend/src/pages/DataActions.test.tsx) interceptan las peticiones para comprobar la confirmación escrita, la cancelación, el cambio de perfil y el envío único. Las pruebas de Go con MongoDB temporal comparan la copia completa del segundo perfil antes y después de cada operación sobre el primero. Usa únicamente perfiles ficticios en un entorno de prueba.

## Probar el logotipo en la 3.9.4

Usa dos perfiles ficticios, una base temporal y carpetas de desarrollo independientes para los PDF y los logotipos. Consulta el [contrato de la API](https://github.com/javiulacia/facturamas/wiki/API-local#logotipo-del-perfil).

1. En **Perfil y facturación**, elige una imagen en **Identidad**. Revisa la miniatura y pulsa **Descartar cambios**. Comprueba que se recupera el formulario sin enviar un `PUT`.
2. Guarda un PNG en el primer perfil. Mueve el archivo original y vuelve a abrir la configuración. Verifica que la miniatura sigue disponible. Modifica solo el IBAN en **Pago**, guarda y comprueba que `logoUrl` conserva la referencia local.
3. Emite una factura de prueba y revisa el logotipo en el PDF. Exporta una copia de ese perfil y compara los bytes del logotipo en `assets` con los del archivo seleccionado. El segundo emisor debe mantener su configuración anterior.
4. Prueba con un JPEG, un GIF y una URL pública directa de prueba. Verifica que la descarga se inicia al guardar. Intenta sustituir la imagen guardada por un archivo truncado o de más de 5 MiB y comprueba que se conserva la imagen anterior.
5. Pulsa **Quitar logotipo** y guarda. Comprueba que la siguiente factura de prueba sale sin imagen y que el PDF anterior sigue mostrando la que tenía al emitirse.

## Probar Hacienda en la 4.0.0

Desde la raíz, ejecuta las pruebas del calendario, de la interfaz, del puente con Electron y del auxiliar Swift.

```bash
npm test --prefix frontend -- --run src/hacienda
node --test tests/hacienda.test.mjs
npm run build:hacienda --prefix desktop
npm run test:mac:hacienda --prefix desktop
```

Usa dos perfiles ficticios. Guarda las respuestas de un ejercicio, abre el 4T de 2026 y revisa los [plazos por modelo](https://github.com/javiulacia/facturamas/blob/v4.0.0/PLAZOS_AEAT.md). Comprueba que una anotación manual no aparece en otro ejercicio ni en otro perfil. El calendario debe seguir disponible sin certificado y sin contabilidad.

Las pruebas automáticas usan identidades sintéticas y respuestas simuladas. El [procedimiento manual del Llavero](https://github.com/javiulacia/facturamas/blob/v4.0.0/desktop/LLAVERO_HACIENDA.md#comprobación-manual-pendiente) requiere una identidad elegida expresamente por el usuario. La comprobación HTTPS pública debe mantener pendiente la autenticación en la sede.
