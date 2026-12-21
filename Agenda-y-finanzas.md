Elige **Clientes** para guardar a quien vas a facturar y **Contactos** para anotar personas de referencia. Comprueba el [perfil activo](https://github.com/javiulacia/facturamas/wiki/Perfiles-y-configuracion) antes de crear o editar una ficha.

## Preparar la agenda

En la barra lateral, abre el listado del perfil y pulsa el botón de alta. La ficha se abre en otra [pestaña](https://github.com/javiulacia/facturamas/wiki/Espacio-de-trabajo).

| Dónde empezar | Datos de la ficha | Cómo guardarla |
| --- | --- | --- |
| **Clientes → Nuevo cliente** | Nombre, NIF/CIF, dirección, ciudad, código postal y país. El correo es opcional. | Pulsa **Crear cliente**. Podrás elegir la ficha en facturas, presupuestos y programaciones. |
| **Contactos → Nuevo contacto** | Nombre obligatorio. Empresa, cargo, teléfono y correo opcionales. | Pulsa **Crear contacto**. |

Si una empresa tiene varios interlocutores, guarda una sola ficha fiscal de cliente y crea un contacto por persona.

### Encontrar y corregir una ficha

Busca por cualquiera de los datos de la tabla. Por ejemplo, en **Clientes** puedes escribir un código postal y en **Contactos** el nombre de la empresa para ver a sus interlocutores. La búsqueda admite texto sin tildes.

Pulsa el nombre o el lápiz **Editar**, corrige los datos y pulsa **Guardar cambios**. Los documentos existentes conservan los datos que tenían al crearlos. Revísalos por separado.

### Compartir fichas entre perfiles

En **Configuración → Gestión de datos**, pulsa **Sincronizar clientes y contactos** y confirma. La acción afecta a **todos los perfiles** y requiere al menos dos. Añade las fichas que faltan y conserva las existentes. No mantiene una sincronización continua.

Facturamas compara los clientes por identificador fiscal cuando está disponible. En los contactos compara correo, nombre, empresa y teléfono. Si una persona aparece dos veces, revisa si tiene teléfonos o correos distintos antes de volver a sincronizar.

## Registrar gastos y movimientos

| Acción | Datos obligatorios | Datos adicionales |
| --- | --- | --- |
| **Gastos → Nuevo gasto** | Proveedor, fecha, total y moneda | NIF, número de factura, categoría, base imponible e importe de IVA |
| **Banco → Nuevo movimiento** | Concepto, fecha, total y moneda | Cuenta y referencia |

Escribe la moneda con tres letras, por ejemplo `EUR`. Introduce el total directamente y pulsa **Guardar**. Desde **Detalle** puedes corregir un registro o eliminarlo con confirmación. Al eliminar un gasto, su adjunto se elimina de la base de datos. Las copias en Finder se conservan.

Combina el buscador con **Mes** para acotar la lista. **Total** en Gastos y **Neto** en Banco incluyen todos los resultados filtrados, separados por moneda, aunque estén repartidos en varias páginas.

### Consultar justificantes

En **Gastos → Nuevo gasto** pulsa **Adjuntar justificante** o arrastra un PDF, PNG o JPEG de hasta 6 MiB al formulario. En un Mac compatible también puedes [digitalizarlo con IA](https://github.com/javiulacia/facturamas/wiki/Asistente-local#digitalizar-gastos). Comprueba los campos y el archivo antes de pulsar **Guardar**. Cancelar el borrador descarta la selección.

Cada gasto admite un justificante. En la lista o en **Detalle**, pulsa **PDF**, **PNG** o **JPEG** para descargarlo desde Facturamas. Cambiar solo el importe o la fecha conserva el adjunto. **Sustituir justificante** permite cambiarlo al editar un gasto. Las restricciones de edición de gastos vinculados a la contabilidad se mantienen.

### Elegir dónde se guarda la copia

1. Comprueba el perfil y abre **Configuración → Gestión de datos → Justificantes de gastos**.
2. Elige **Disco local** o **iCloud Drive**. La aplicación propone una carpeta y añade una subcarpeta independiente para cada perfil.
3. Pulsa **Cambiar carpeta…** para elegir otra ubicación. Para volver a la inicial, pulsa **Usar carpeta predeterminada**. Guarda el cambio con **Guardar ubicación**.
4. Abre **Mostrar en Finder** para ver el destino efectivo.

| Destino | Carpeta predeterminada |
| --- | --- |
| Disco local, opción inicial | `~/Library/Application Support/Facturamas/Documentos/Gastos/Perfil-<id>` |
| iCloud Drive | `iCloud Drive/Facturamas/Gastos/Perfil-<id>` |

En la edición de la tienda, macOS pide autorizar la carpeta de iCloud Drive mediante el selector. El identificador del perfil separa las copias aunque dos empresas tengan el mismo nombre. Cada archivo incluye una referencia al gasto y al contenido para distinguir justificantes con nombres iguales.

**Copia pendiente** indica que el gasto y su original están en la base de datos, pero falta completar la copia en la carpeta. Comprueba los permisos, la disponibilidad del disco o iCloud y el espacio libre. En **Gastos** pulsa **Reintentar copia**. Evita crear otro gasto. La sincronización entre dispositivos depende de iCloud Drive.

Cambiar de carpeta afecta a los adjuntos nuevos y a los reintentos. Los documentos anteriores se quedan donde estaban. Si una versión antigua solo conservó los campos de un gasto, puedes adjuntar el original en **Detalle** si todavía lo tienes. En **Banco**, los registros que conservan información adicional permiten consultar **Datos originales del banco**.

## Calendario fiscal

La vista **Calendario fiscal** muestra una guía orientativa de 2026 según el tipo de perfil. Revisa el año y consulta **Fuentes oficiales** antes de usar las fechas. La aplicación no presenta declaraciones.

### Revisar conciliación

En **Banco** abre **Revisar conciliación**. Compara los ingresos con facturas pendientes de la misma moneda e importe emitidas hasta esa fecha. El número de factura tiene prioridad sobre el nombre o NIF. Revisa las ambigüedades en **Avisos** y las entradas sin asociar en **Ingresos sin coincidencia**. Ninguna sugerencia modifica el estado de cobro.

## Vincular movimientos a la contabilidad

Con el perfil contable activo, entra en **Revisión contable** y elige el movimiento. Si el cobro o pago ya figura en el Diario, puedes vincularlo cuando coinciden la fecha y el importe neto. También puedes distribuirlo entre facturas y registrar una comisión. En **Cobros y pagos** puedes consultar el vínculo y justificar su retirada si se creó después del asiento. [Guía de contabilidad](https://github.com/javiulacia/facturamas/wiki/Contabilidad).
