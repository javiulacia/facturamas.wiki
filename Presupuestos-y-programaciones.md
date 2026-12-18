Usa **Presupuestos** para preparar una oferta y convertirla en factura cuando lo decidas. Usa **Programaciones** para emitir facturas periódicas a partir de una fecha.

## Preparar una oferta

1. Abre **Presupuestos → Nuevo Presupuesto**. Busca y selecciona un [cliente guardado](https://github.com/javiulacia/facturamas/wiki/Agenda-y-finanzas).
2. Revisa la fecha de emisión y, si la oferta caduca, indica **Válido hasta**.
3. Elige la unidad en **Presupuestar por**, añade las líneas y comprueba el total.
4. Pulsa **Crear presupuesto**. El estado inicial es **Borrador**. Puedes elegir **Enviado**, **Aceptado** o **Rechazado** para registrar el seguimiento. Marcarlo como enviado no envía un correo.

Los presupuestos tienen numeración propia. Con la serie de facturas `TALLER`, el primer presupuesto será `PRES-TALLER-00001`. **Duplicar** crea otro borrador con la fecha de hoy y conserva la fecha de validez original. Revísala antes de reutilizar la oferta.

## Convertir un presupuesto

Desde el listado o el detalle, pulsa **Convertir en factura** y confirma. Se crea una [factura](https://github.com/javiulacia/facturamas/wiki/Facturas) en estado **Emitida**, con su propio número, el cliente, las líneas, la moneda y las notas del presupuesto.

La fecha de emisión y el vencimiento inicial son los del día de la conversión. Si has pactado otro plazo, edita la factura. El presupuesto queda marcado como **Convertido** y la aplicación impide volver a convertirlo.

## Programar una factura recurrente

1. Abre **Programaciones** o pulsa **Programar** en **Facturas**. Asigna un nombre y selecciona el cliente.
2. Elige la frecuencia e indica **Cada cuánto**. Por ejemplo, **Semanal** con valor `2` emite cada dos semanas.
3. Define **Primera emisión** y, si procede, **Fin de la programación**. La fecha final admite una emisión ese mismo día. Para una serie mensual, revisa la próxima fecha si eliges el día 29, 30 o 31. Los meses más cortos pueden desplazar la emisión al mes siguiente.
4. **Vencimiento en días** empieza en 30. Usa `0` para que venza el día de emisión. Revisa el estado inicial, la moneda y las líneas.
5. Comprueba **Activar emisión automática, incluidas las fechas pendientes** antes de pulsar **Crear programación**. La casilla empieza marcada.

## Pausar y recuperar pendientes

Al iniciar el servicio y al consultar facturas o programaciones, Facturamas comprueba las fechas pendientes. Una programación activa con fecha anterior puede generar **varias facturas de una vez**, cada una con su fecha prevista. **Crear pendientes** permite solicitar la comprobación manual.

Para pausar, pulsa **Editar**, desmarca la emisión automática y guarda. Antes de reactivarla, revisa **Próxima emisión** para decidir desde qué fecha continuar.
