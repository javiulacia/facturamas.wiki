Elige **Clientes** para guardar a quien vas a facturar y **Contactos** para anotar personas de referencia. Comprueba el [perfil activo](https://github.com/javiulacia/facturamas/wiki/Perfiles-y-configuracion) antes de crear o editar una ficha.

## Preparar la agenda

| Vista | Datos que puedes guardar | Cómo reutilizarlos |
| --- | --- | --- |
| **Clientes** | Nombre, NIF/CIF, dirección, ciudad, código postal y país. El correo es opcional. | Pulsa **Crear cliente**. Podrás elegir la ficha en facturas, presupuestos y programaciones. |
| **Contactos** | Nombre obligatorio. Empresa, cargo, teléfono y correo opcionales. | Pulsa **Crear contacto**. Puedes buscar por cualquiera de esos campos. |

Si una empresa tiene varios interlocutores, guarda una sola ficha fiscal de cliente y crea un contacto por persona. Para corregir una ficha, búscala, pulsa **Editar** y después **Guardar cambios**. Revisa los documentos existentes por separado, ya que conservan los datos que tenían al crearlos.

### Compartir fichas entre perfiles

En **Configuración → Gestión de datos**, pulsa **Sincronizar clientes y contactos** y confirma. La acción afecta a **todos los perfiles** y requiere al menos dos. Añade las fichas que faltan y conserva las existentes. No mantiene una sincronización continua.

Facturamas compara los clientes por identificador fiscal cuando está disponible. En los contactos compara correo, nombre, empresa y teléfono. Si una persona aparece dos veces, revisa si tiene teléfonos o correos distintos antes de volver a sincronizar.

## Registrar gastos y movimientos

| Acción | Datos obligatorios | Datos adicionales |
| --- | --- | --- |
| **Gastos → Nuevo gasto** | Proveedor, fecha, total y moneda | NIF, base imponible e importe de IVA |
| **Banco → Nuevo movimiento** | Concepto, fecha, total y moneda | Cuenta y referencia |

Escribe la moneda con tres letras, por ejemplo `EUR`. Introduce el total directamente y pulsa **Guardar**. Desde **Detalle** puedes corregir un registro o eliminarlo con confirmación. Al eliminar un gasto se borra también su posible adjunto.

Combina el buscador con **Mes** para acotar la lista. **Total** en Gastos y **Neto** en Banco incluyen todos los resultados filtrados, separados por moneda, aunque estén repartidos en varias páginas.

### Consultar justificantes

Si una [copia restaurada](https://github.com/javiulacia/facturamas/wiki/Copias-y-restauracion) incluye el justificante, usa **PDF** en la fila del gasto o en **Detalle**. En la versión 1.7.0 el formulario de gasto no permite subir un PDF nuevo. En **Banco**, los registros que conservan información adicional permiten consultar **Datos originales del banco**.

## Calendario fiscal

La vista **Calendario fiscal** muestra una guía orientativa de 2026 según el tipo de perfil. Revisa el año y consulta **Fuentes oficiales** antes de usar las fechas. La aplicación no presenta declaraciones.
