Para probar la API de Facturamas 4.0.0 utiliza un [entorno de desarrollo aislado](https://github.com/javiulacia/facturamas/wiki/Desarrollo-y-pruebas) con datos ficticios. El servidor de desarrollo escucha por defecto en `http://127.0.0.1:3000`.

## Comprobar la conexión

```bash
curl -fsS http://127.0.0.1:3000/health
curl -fsS http://127.0.0.1:3000/api/profiles
```

El primer comando devuelve `{"status":"OK"}`. En una base nueva, el segundo devuelve `[]`. El escritorio utiliza un servidor independiente en el puerto `3001` y gestiona su propia credencial. Para verificar la conexión usa `GET /health`. **Consultar el listado de facturas puede emitir facturas programadas pendientes**.

## Hacienda

En el escritorio, [Hacienda](https://github.com/javiulacia/facturamas/wiki/Hacienda) consulta `GET /api/accounting` para obtener sugerencias del perfil. Electron valida la sesión y el perfil mediante `GET /api/profiles/:id` y la cabecera de respuesta `X-Facturamas-Instance`. El cuestionario y las comprobaciones manuales quedan en la aplicación. La API de Go no recibe el archivo del certificado, su contraseña ni su clave privada.

## Perfil activo

`POST /api/profiles` acepta un único objeto JSON sin campos adicionales. Los tipos admitidos son `company` y `self_employed`. Este ejemplo muestra la estructura de un alta ficticia.

```json
{
  "type": "company",
  "name": "Empresa de prueba",
  "taxId": "TEST-001",
  "address": "Calle de ejemplo, 1",
  "postalCode": "28001",
  "city": "Madrid",
  "country": "España",
  "email": "prueba@example.org",
  "defaultSeries": "PRUEBA"
}
```

La respuesta de alta tiene estado `201` e incluye el `id` asignado. El primer perfil queda marcado con `isDefault: true`. Usa su identificador de 24 caracteres hexadecimales en la cabecera `X-Profile-Id` al consultar sus datos. En este ejemplo, sustituye el valor por uno obtenido del servidor de desarrollo.

```bash
perfil="0123456789abcdef01234567"
curl -fsS -H "X-Profile-Id: $perfil" http://127.0.0.1:3000/api/clients
```

En las rutas que aceptan `profileId` en la URL, la cabecera tiene prioridad. La subida de un logotipo, la descarga ZIP y la exportación de una copia individual requieren la cabecera explícita.

## Rutas por recurso

Las rutas de esta sección y de la siguiente llevan el prefijo `/api`. Para acceder a un documento, añade `/:id` a la colección. Por ejemplo, `GET /api/clients/:id` consulta un cliente. Sustituye `:id` por el identificador real.

| Recurso | Colección | Documento |
| --- | --- | --- |
| `/profiles` | `GET`, `POST` | `GET`, `PUT` en `/:id` |
| `/clients` y `/contacts` | `GET`, `POST` | `GET`, `PUT`, `DELETE` en `/:id` |
| `/invoices` y `/budgets` | `GET`, `POST` | `GET`, `PUT`, `DELETE` en `/:id` |
| `/invoice-schedules` | `GET`, `POST` | `GET`, `PUT`, `DELETE` en `/:id` |
| `/expenses` y `/bank-movements` | `GET`, `POST` | `PUT`, `DELETE` en `/:id` |

Los listados financieros devuelven un objeto con `rows` y `attached`. El segundo campo contiene los identificadores con adjunto disponible.

| Operación | Método y ruta |
| --- | --- |
| Ver o descargar una factura | `GET /invoices/:id/pdf` o `GET /invoices/:id/pdf/download` |
| Descargar un lote | `POST /invoices/download-zip` |
| Duplicar | `POST /invoices/:id/duplicate` o `POST /budgets/:id/duplicate` |
| Convertir un presupuesto | `POST /budgets/:id/convert-to-invoice` |
| Procesar emisiones pendientes | `POST /invoice-schedules/:id/generate-due` devuelve `generatedCount` y `schedule` |
| Descargar el justificante PDF, PNG o JPEG | `GET /expenses/:id/pdf` con el tipo MIME del adjunto |
| Confirmar la escritura en la carpeta del perfil | `POST /expenses/:id/copied` con `sha256` del fichero verificado |
| Consultar un logotipo | `GET /assets/logos/:filename` |
| Leer o actualizar la configuración del perfil | `GET /settings`, `PUT /settings` |

Al crear o actualizar un gasto se admite `attachment` con `filename` y `data` en Base64, hasta 6 MiB de datos binarios. Omitirlo al editar conserva el original. La lista de gastos devuelve `attached`, `attachmentTypes` y `pendingCopies` sin los binarios. El escritorio comprueba el identificador de instancia, el perfil, el tipo, la longitud y el SHA-256 antes de confirmar la copia. Si se sustituyó el adjunto, una confirmación obsoleta devuelve 409.

En perfiles sin contabilidad, para cambiar solo el estado de una factura, `PUT /invoices/:id` admite `{"status":"paid"}` o `{"status":"issued"}`. La [descarga ZIP](https://github.com/javiulacia/facturamas/blob/v4.0.0/backend/internal/handlers/invoice_zip.go) recibe `ids`, `clientName` y `taxId`. Se comprueba que los identificadores sean distintos y correspondan al mismo perfil y cliente antes de entregar el archivo.

## Logotipo del perfil

Lee `GET /api/settings` y envía la configuración completa a `PUT /api/settings` con el mismo `X-Profile-Id`. La subida de un archivo requiere una única cabecera de perfil y, si el cuerpo contiene `id`, debe coincidir con ella.

| Operación | `logoUrl` | `logoData` |
| --- | --- | --- |
| Subir un archivo | Cadena vacía | Base64 estándar de la imagen sin el prefijo `data:`. |
| Usar un enlace | URL pública directa HTTP o HTTPS | Omitir. |
| Mantener la imagen al cambiar otros campos | Referencia local que devolvió la API para ese perfil | Omitir. |
| Retirar la imagen | Cadena vacía | Omitir. |

El [servicio](https://github.com/javiulacia/facturamas/blob/v4.0.0/backend/internal/services/logo_asset.go) acepta imágenes PNG, JPEG y GIF de hasta 5 MiB, 16 megapíxeles y 8192 píxeles por lado. El servidor descarga la URL al guardar. El perfil y la respuesta solo guardan la referencia local en `logoUrl`. Para recuperar los bytes, solicita esa ruta con `GET`. Una [copia individual](https://github.com/javiulacia/facturamas/wiki/Copias-y-restauracion) incluye la imagen local disponible en `assets`, con `kind` igual a `logo` y el identificador de perfil en `reference`.

## Edición de fichas y próxima emisión

Los formularios de **Clientes**, **Contactos** y **Programaciones** consultan `GET /clients/:id`, `GET /contacts/:id` y `GET /invoice-schedules/:id`, respectivamente. Envía el identificador de perfil en cada petición. Si la ficha no se puede leer, comprueba el identificador y el perfil seleccionado antes de volver a intentarlo.

Usa `POST /invoice-schedules/generate-due` para procesar las pendientes del perfil. Las consultas GET son de lectura. Para cargar una sola programación, la ruta con `/:id` lee únicamente esa ficha. Al actualizarla por `PUT`, envía la ficha completa y omite `nextRunDate` si el usuario no ha cambiado la fecha. El [servicio de programaciones](https://github.com/javiulacia/facturamas/blob/v4.0.0/backend/internal/services/invoice_schedule.go) conserva así la fecha actual del servidor, que puede haber avanzado desde que se abrió el formulario.

## Copias y operaciones de sustitución

- `GET /settings/backup?scope=profile` exporta un perfil. Verifica que la cabecera de respuesta `X-Facturamas-Profile-Id` coincida con el perfil solicitado.
- **Omitir `scope` exporta todos los perfiles**, incluso si se ha enviado la cabecera de perfil.
- `POST /settings/import-backup?scope=profile&profileId=…` comprueba que el alcance y el identificador coincidan con el JSON. Las copias generales antiguas pueden sustituir el conjunto completo de datos.
- Con contabilidad activa se bloquea el reinicio de facturas. Los controles de reinicio `POST /settings/reset-invoices`, `POST /settings/reset-clients` y `POST /settings/reset-contacts` eliminan datos del perfil seleccionado. Requieren `X-Profile-Id`. La interfaz pide confirmación escrita antes de enviar la petición con el perfil mostrado. Para validar una restauración, trabaja sobre una base temporal.

## Diagnóstico

| Estado HTTP | Qué revisar |
| --- | --- |
| `400` | Campos, identificadores, tipo de perfil o alcance de la copia. |
| `401` | La sesión de escritorio está bloqueada o carece de autorización. |
| `403` | El origen de la petición no figura en `CORS_ALLOWED_ORIGINS`. |
| `404` | El documento o el adjunto no existe en el perfil consultado. |
| `413` | El límite ordinario es de 4 MiB. `PUT /settings` admite hasta 11 MiB en total y 4 MiB de configuración sin el logotipo. El alta o edición de gastos admite hasta 12 MiB y una importación hasta 512 MiB, incluidos los adjuntos codificados. |

Consulta el [registro de rutas](https://github.com/javiulacia/facturamas/blob/v4.0.0/backend/cmd/main.go), las [rutas financieras](https://github.com/javiulacia/facturamas/blob/v4.0.0/backend/internal/handlers/finance.go) y los [límites de petición](https://github.com/javiulacia/facturamas/blob/v4.0.0/backend/internal/middleware/session.go) para confirmar los contratos de esta versión.

## Informes de facturas

Usa `GET /api/reports/invoices` con `X-Profile-Id` explícito para consultar sin ejecutar programaciones pendientes. Admite fechas de emisión inclusivas `from` y `to` en formato AAAA-MM-DD, `status` (paid, issued u overdue), `client` (parte del nombre o NIF) y `min` (importe estrictamente superior). La respuesta separa `items`, `totals` y `ranking`. Los importes se agrupan por moneda. El parámetro opcional `metric` admite `total` (por defecto), `base`, `vat` o `withholding`. Se usa en la suma, la clasificación y el mínimo. La búsqueda de cliente admite tildes y espacios repetidos.

## Contabilidad

Indica `X-Profile-Id` en cada solicitud. `GET /accounting` devuelve los libros y pendientes. `POST /accounting` acepta una operación, su `revision` de partida y un `requestId` estable por intento lógico. Consulta `GET /accounting/export?from=2026-01-01&to=2026-03-31` para descargar el XLSX. Las fechas son civiles ISO y los importes son céntimos enteros.

Los comandos `match` y `unmatch` permiten conciliar un pago existente sin volver a generar su asiento. Una recibida de tipo `purchase` admite el objeto `special` para indicar su tratamiento. Los anticipos usan `sale` con cuenta 438 y la factura final utiliza `advanceId`. `yearEnd` registra la operación de cierre y apertura. Antes de solicitarla, revisa `nextYear.issues` y los cierres definitivos de `years`. Para preparar una integración consulta los [tipos contables](https://github.com/javiulacia/facturamas/blob/main/backend/internal/accounting/types.go).

### Historial de conceptos

`GET /api/reports/history` requiere la sesión local y una única cabecera `X-Profile-Id` válida. No admite parámetros ni perfil implícito. Devuelve una fila por factura emitida o cobrada con identidad, fecha, unidad, divisa, cliente y conceptos con cantidad y tarifa. Excluye borradores, notas, datos bancarios, adjuntos y direcciones. Una consulta no genera facturas programadas.
