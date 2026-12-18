Para compilar la integración con Apple Intelligence necesitas el SDK de macOS 26 o posterior. Comprueba la versión con `xcrun --show-sdk-version`. En tiempo de ejecución se comprueban macOS 26 o posterior, la disponibilidad del modelo local y el idioma español. Si falta algún requisito, los formularios manuales siguen disponibles desde macOS 14.

## Borradores con Apple Intelligence

1. En **Configuración → Apple Intelligence**, comprueba el estado del modelo y activa el asistente en el perfil deseado. La opción empieza desactivada. Si el Mac es incompatible, se deshabilita y se oculta el acceso lateral.
2. En **Asistente**, elige **Factura** o **Presupuesto**. También puedes pulsar **Crear con IA** en un formulario nuevo.
3. Escribe una sola línea, por ejemplo «Para Taller Norte, 8 horas de soporte a 65 por hora, con un plazo de 30 días». Usa cifras y la moneda configurada en el perfil. Pulsa **Preparar borrador**.
4. Comprueba el cliente, el concepto, las cantidades, las fechas y los impuestos. Si hay varias coincidencias o falta información, completa la ficha. Solo se guarda al confirmar el formulario.

El modelo puede equivocarse. La frase permanece en memoria durante la revisión. El asistente local funciona sin claves de API ni servicios de IA externos.

## Consultas de facturación

En **Asistente → Consultar facturas** escribe una pregunta completa. Prueba «¿Cuánto he facturado este trimestre?», «Facturas pendientes de octubre de 2026» o «Principales clientes del año pasado». Comprueba encima de cada resultado el estado, el cliente, el periodo y el importe mínimo interpretados.

- Las fechas se refieren a la emisión. Un mes sin año usa el año actual. Los importes son los totales finales en cada moneda. Una factura vencida sigue pendiente y su plazo ya ha pasado.
- El filtro de cliente busca parte del nombre o NIF. Abre una fila para consultar el documento o pulsa **Descargar ZIP** si todas las filas son del mismo cliente.
- Cada pregunta parte de cero. La pestaña conserva las últimas cinco respuestas hasta que salgas del modo de consulta o pulses **Limpiar conversación**. Repite la pregunta para actualizar los datos.

## Digitalizar gastos

En **Gastos**, pulsa **Digitalizar con IA** o arrastra un único PDF, PNG o JPEG al recuadro. El límite es de 6 MiB, tres páginas para un PDF y 24 megapíxeles con un máximo de 8192 píxeles por lado para imágenes. Usa un documento por gasto.

Comprueba el proveedor, el NIF, el número, la fecha, la moneda, la base, el IVA, el total y la categoría propuesta. Si faltan campos, complétalos antes de pulsar **Guardar**. También puedes cancelar la lectura o introducir el gasto manualmente.

La digitalización conserva solo los campos que confirmas. Guarda el justificante original aparte. Los PDF existentes de copias restauradas siguen disponibles.
