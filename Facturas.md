**Perfiles con contabilidad activada** · Registra los pagos en [Cobros y pagos](https://github.com/javiulacia/facturamas/wiki/Contabilidad). La factura emitida queda protegida frente a edición y borrado. Las instrucciones de cambio manual del estado corresponden a perfiles sin contabilidad.

Para emitir una factura, comprueba el perfil activo y selecciona un [cliente guardado en la agenda](https://github.com/javiulacia/facturamas/wiki/Agenda-y-finanzas). El perfil determina quién factura, la moneda inicial y la serie de numeración.

## Emitir una factura

1. Abre **Facturas → Nueva Factura**.
2. En **Buscar cliente guardado**, escribe parte del nombre, el NIF o la dirección. Pulsa una coincidencia y comprueba los datos fiscales. Si cambias el texto, vuelve a seleccionar la ficha.
3. Las fechas de emisión y vencimiento se rellenan con la fecha local de hoy. Si cambias la emisión de una factura nueva, el vencimiento se ajusta automáticamente hasta que lo modificas a mano.
4. Elige **Horas**, **Días** o **Servicio** en **Facturar por**. Completa la descripción, la cantidad y el precio de cada línea. En **Servicio**, cada línea cuenta como una unidad.
5. Comprueba los impuestos y el total. Elige **Emitida** o **Pagada**, añade las notas que necesites y pulsa **Crear factura**.

Al guardar, Facturamas asigna un número dentro del perfil y la serie. Por ejemplo, la primera factura de la serie `TALLER` será `TALLER-00001`. El documento conserva los datos del emisor y del cliente que se usaron al crearlo.

## Revisar importes y descuentos

El servidor redondea la base, el IVA y la retención de cada línea a dos decimales. Suma el IVA y resta la retención. Los perfiles de sociedad mantienen la retención a cero.

Por ejemplo, dos horas a 50 € dan una base de 100 €. Con un IVA del 21 % y una retención del 15 %, el total es **106 €**.

Para descontar 10 € de la base al facturar por horas o días, pulsa **Añadir línea**, escribe «Descuento», indica cantidad `-1` y precio `10`. Revisa los porcentajes de esa línea.

## Consultar documentos y registrar un cobro

- Pulsa el número para abrir el detalle. En **Vista PDF** puedes **Abrir PDF** o **Regenerar PDF**. Para guardar una copia, usa **Descargar PDF** en el listado.
- Cuando cobres, cambia **Emitida** a **Pagada** en la fila de la factura.
- **Editar** conserva el número. **Duplicar** crea inmediatamente otra factura emitida con número nuevo y fecha de hoy. Revisa su vencimiento.
- Para facturar cada semana o mes, pulsa **Programar** junto a **Nueva Factura**. Se abre una [programación nueva](https://github.com/javiulacia/facturamas/wiki/Presupuestos-y-programaciones) en otra pestaña. Selecciona el cliente y añade las líneas del servicio.

## Descargar los PDF de un cliente

Busca por **nombre del cliente**. Una búsqueda que solo coincide con el número de factura no activa la descarga conjunta. Si hay varias coincidencias, elige el cliente por su NIF y comprueba el recuento.

Pulsa **Descargar todas**. El ZIP lleva el nombre del cliente y contiene un PDF por cada factura filtrada del perfil activo. Si algún PDF falla, la descarga se detiene para evitar entregar un ZIP incompleto.

## Redacción y recordatorios

Con [Apple Intelligence activado para el perfil](https://github.com/javiulacia/facturamas/wiki/Asistente-local), usa **Mejorar descripción** al escribir una línea y elige si deseas aplicar el cambio. Para una factura pendiente con importe positivo, abre su vista de lectura y pulsa **Redactar recordatorio de cobro**. El borrador se puede copiar o descartar. Ninguna de estas acciones cambia el estado de pago.
