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

1. Pulsa **Programaciones → Nueva programación**. También puedes abrir el formulario directamente desde **Facturas → Programar**.
2. En **Calendario de emisión**, da un nombre a la programación y selecciona el cliente en los resultados. Si no encuentras su ficha, pulsa **Nuevo cliente** en el desplegable sin coincidencias. Tras guardarla, vuelve a la pestaña de la programación, busca el cliente y selecciónalo.
3. Elige **Frecuencia** e indica el intervalo. Por ejemplo, **Semanal** con **Intervalo (semanas)** igual a `2` emite cada dos semanas.
4. Define **Primera emisión** y, si procede, **Fin de la programación**. La fecha final admite una emisión ese mismo día. Para una serie mensual, revisa la próxima fecha si eliges el día 29, 30 o 31. Los meses más cortos pueden desplazar la emisión al mes siguiente.
5. En **Factura recurrente**, revisa el estado inicial, la unidad y la moneda. **Vencimiento en días** empieza en 30. Usa `0` para que venza el día de emisión. Añade las líneas y comprueba el **Total estimado**.
6. La casilla **Activar emisión automática, incluidas las fechas pendientes** empieza marcada. Si quieres dejar la programación en pausa, desmárcala antes de pulsar **Crear programación**.

## Pausar y recuperar pendientes

Al iniciar el servicio y al consultar facturas o programaciones, Facturamas comprueba las fechas pendientes. Una programación activa con fecha anterior puede generar **varias facturas de una vez**, cada una con su fecha prevista. En las filas activas, el botón **Crear pendientes** permite solicitar la comprobación manual.

En **Programaciones**, busca por nombre, cliente, NIF, frecuencia o estado. Por ejemplo, escribe «En pausa» para revisar las series detenidas. Pulsa el nombre o **Editar** para abrir la ficha.

Para pausar, desmarca la emisión automática y pulsa **Guardar cambios**. Antes de reactivarla, revisa **Próxima emisión** para decidir desde qué fecha continuar. Si dejas ese campo intacto, Facturamas conserva la fecha que tenga registrada al guardar, aunque se hayan emitido facturas mientras editabas.

### Preparar una programación con IA

Con el [asistente local](https://github.com/javiulacia/facturamas/wiki/Asistente-local) activo puedes pulsar **Crear con IA** en una nueva programación. Los borradores se abren en pausa. Comprueba la primera emisión, el intervalo, el vencimiento y el importe antes de activar la programación y guardarla.
