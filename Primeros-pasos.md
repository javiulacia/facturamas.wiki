¿Vas a facturar por primera vez o ya tienes una copia? Tras [instalar Facturamas](https://github.com/javiulacia/facturamas/wiki/Instalacion-y-actualizacion), abre la aplicación desde **Aplicaciones** y autoriza el acceso en el diálogo de macOS la primera vez. Después puedes [personalizar el bloqueo](https://github.com/javiulacia/facturamas/wiki/Seguridad-y-datos).

## Elegir el punto de partida

| Situación | Qué hacer |
| --- | --- |
| Es tu primera instalación | En **Crea tu primer perfil**, elige **Sociedad** o **Autónomo**. |
| Tienes un JSON de otra instalación | Pulsa **Restaurar una copia**. Puedes [recuperar el perfil original](https://github.com/javiulacia/facturamas/wiki/Copias-y-restauracion) sin crear uno provisional. |
| Actualizaste la aplicación en este Mac | Comprueba el nombre del perfil en la esquina inferior izquierda. La aplicación recuerda el último perfil disponible. |
| Ves **No se pudieron cargar los perfiles** | Pulsa **Reintentar** y consulta el [diagnóstico de inicio](https://github.com/javiulacia/facturamas/wiki/Solucion-de-problemas). Conserva los archivos de datos existentes. |

## Preparar el emisor

El perfil identifica a quien emite la factura. El cliente identifica a quien la recibe. Si facturas por cuenta propia y también desde una sociedad, crea dos perfiles y comprueba siempre cuál está seleccionado.

1. Completa el nombre, el identificador fiscal, la dirección, el país y el correo de quien factura.
2. Revisa la serie sugerida y pulsa **Crear perfil**. El primer perfil queda activo. La instalación empieza sin clientes, documentos ni programaciones de ejemplo.
3. Abre **Configuración** con **⌘,** y revisa moneda, impuestos, datos de pago e identidad visual. Pulsa **Guardar configuración** si has hecho cambios. [Ver opciones de perfil](https://github.com/javiulacia/facturamas/wiki/Perfiles-y-configuracion).

## Crear la primera factura

1. En la bienvenida, pulsa **Añadir un cliente** para abrir la ficha en otra pestaña. También puedes entrar por **Clientes → Nuevo cliente**. Completa los [datos de facturación](https://github.com/javiulacia/facturamas/wiki/Agenda-y-finanzas) y pulsa **Crear cliente**.
2. Pulsa **⌘K**, escribe «Nueva factura» y elige esa vista.
3. Busca el cliente guardado, selecciona la coincidencia y revisa la dirección. Las fechas iniciales de emisión y vencimiento son las de hoy. Ajusta el plazo si corresponde.
4. Elige la unidad de facturación y rellena las líneas. Por ejemplo, dos horas a 50 € dan una base de 100 € antes de impuestos. Comprueba los importes, el estado y la moneda.
5. Pulsa **Crear factura** cuando estés listo para emitir. Comprueba el número y la vista PDF. Puedes recuperarla desde **Facturas**.

Para preparar una oferta antes de emitir, usa [Presupuestos](https://github.com/javiulacia/facturamas/wiki/Presupuestos-y-programaciones). Para hacer pruebas sin afectar la numeración de trabajo, usa un [entorno separado con datos ficticios](https://github.com/javiulacia/facturamas/wiki/Desarrollo-y-pruebas).

## Antes de terminar

- En [Resumen](https://github.com/javiulacia/facturamas/wiki/Espacio-de-trabajo#resumen-trimestral), elige el año, el trimestre y la moneda de la factura. Comprueba su base en **Facturado sin IVA** y su importe final en **Total facturas**.
- Descarga la primera [copia del perfil](https://github.com/javiulacia/facturamas/wiki/Copias-y-restauracion) y, si usas iCloud Drive, configura las siguientes.
- Usa **⌃⌘L** para bloquear temporalmente. Guarda los formularios antes de cerrar la ventana o salir con **⌘Q**.
