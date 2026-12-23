Crea un perfil por cada persona o sociedad que emita facturas. Puedes gestionar, por ejemplo, tu actividad como autónomo y la de una empresa en el mismo Mac, cada una con su propia serie, documentos y agenda.

En [Configuración → Seguridad](https://github.com/javiulacia/facturamas/wiki/Seguridad-y-datos) se gestiona el acceso de todos los perfiles de tu cuenta en este Mac. Cambiar de emisor o restaurar una copia JSON mantiene esos ajustes.

En **Configuración → Gestión de datos**, el [destino de los justificantes](https://github.com/javiulacia/facturamas/wiki/Agenda-y-finanzas#consultar-justificantes) se elige por perfil y por Mac. Es independiente del destino de las copias JSON programadas.

## Dar de alta un perfil

1. Si la aplicación aún no tiene perfiles, verás **Crea tu primer perfil**. Si ya tienes uno, pulsa su nombre en la esquina inferior izquierda, o su icono si la barra está plegada, y elige **Nuevo perfil**.
2. Elige **Sociedad** o **Autónomo**. Revisa la elección antes de guardar. La pantalla de configuración conserva el tipo elegido al crear el perfil.
3. Escribe la razón social o el nombre y apellidos, el identificador fiscal, la dirección fiscal, el código postal, la ciudad, el país y el correo electrónico.
4. Revisa la **Serie de facturas**. Se sugiere el año en curso para autónomos y el prefijo `SOC-` seguido del año para sociedades. Puedes editarla. La numeración se lleva por perfil y serie.
5. Pulsa **Crear perfil**. El primero se activa y abre el resumen. Al añadir otro, normalmente se abre su configuración. Si hay borradores sin guardar, permanecen abiertos en el perfil anterior. Guarda tu trabajo y cambia de perfil desde el menú cuando estés listo.

## Revisar los datos antes de facturar

Pulsa **⌘,** para abrir **Configuración**. En **Perfil y facturación**, comprueba el nombre del emisor en la cabecera.

| Apartado | Qué revisar |
| --- | --- |
| Datos fiscales y contacto | Identidad, domicilio, correo y teléfono opcional. |
| Facturación | Serie y moneda. Puedes elegir EUR, USD o GBP. |
| Impuestos | Al crear un perfil, el programa propone un IVA del 21 % y, para autónomos, una retención del 15 %. Son valores iniciales de la aplicación. En sociedades guarda la retención predeterminada a cero. Revisa los valores para tu actividad. |
| Pago | IBAN opcional de la cuenta que aparecerá en las facturas. |
| Identidad | [Logotipo del perfil](#logotipo-del-perfil) desde un archivo o una URL. Es opcional. |

Pulsa **Guardar configuración** y espera el mensaje **Configuración guardada**. Las preferencias de [copias de seguridad](https://github.com/javiulacia/facturamas/wiki/Copias-y-restauracion) se guardan por separado.

## Logotipo del perfil

Abre **Configuración → Perfil y facturación → Identidad**. Usa una imagen PNG, JPEG o GIF de hasta **5 MiB** y **16 megapíxeles**, con un máximo de **8192 píxeles por lado**.

- **Desde el Mac**. Pulsa **Elegir archivo**, selecciona la imagen y comprueba la miniatura antes de guardar. Para sustituirla, pulsa **Cambiar archivo**.
- **Desde una URL**. Pega el enlace público directo a la imagen en **URL del logotipo**. Verás **Desde URL** hasta que pulses **Guardar configuración**. Facturamas descarga la imagen al guardar y después muestra la miniatura.

Al elegir un archivo o pegar una URL sustituyes la selección anterior del formulario. Pulsa **Guardar configuración** para aplicar el cambio. La aplicación conserva una copia local para ese emisor. Puedes mover el archivo original y seguir facturando sin conexión. La [copia de seguridad del perfil](https://github.com/javiulacia/facturamas/wiki/Copias-y-restauracion) incluye el logotipo local disponible.

Para dejar de usar la imagen en las nuevas facturas, pulsa **Quitar logotipo** y guarda. Si cambias de opinión antes de guardar, **Descartar cambios** recupera los últimos valores guardados de todo el formulario, incluido el IBAN. Cambiar solo el IBAN conserva el logotipo.

## Configuración contable

Pulsa **⌘,** y elige la segunda pestaña, **Configuración contable**. Los accesos anteriores a esta sección siguen funcionando. Puedes alternar entre ella y **Perfil y facturación** sin perder lo escrito. Un punto marca los apartados con cambios pendientes. Guarda cada formulario por separado antes de cerrar.

1. Comprueba el nombre del perfil. En **Actividad y ejercicio** revisa la actividad, la fecha de inicio de los libros y el primer mes del ejercicio.
2. En **Cuentas y registro → Plan contable** puedes elegir **Plan General de Contabilidad** o **PGC de Pymes**. Revisa la cuenta bancaria y las opciones de registro y de revisión del IVA.
3. Pulsa **Activar contabilidad** para iniciar los libros en euros de ese perfil. Si ya están activos, pulsa **Guardar configuración** para aplicar los cambios. **Ver cuentas** abre las cuentas del perfil.

Si existen asientos, inmovilizado o cierres, quedan bloqueados el inicio, el régimen, el primer mes del ejercicio y el plan contable. Consulta la [guía de contabilidad](https://github.com/javiulacia/facturamas/wiki/Contabilidad) antes de activar los libros.

## Hacienda

En [Configuración → Hacienda](https://github.com/javiulacia/facturamas/wiki/Hacienda), elige el ejercicio y revisa el territorio, el alta fiscal y las preguntas de tu actividad. Puedes aceptar o corregir las sugerencias contables. Pulsa **Guardar respuestas → Ver calendario**. Si cambias de emisor se muestran sus propias obligaciones.

La vinculación de un certificado es opcional. Se guarda por perfil y por Mac. La identificación ante la AEAT requiere comprobación manual en el navegador.

## Cambiar de perfil

Guarda los borradores antes de cambiar de perfil. El cambio cierra las pestañas actuales. En el menú inferior izquierdo, localiza el emisor por su nombre y su identificador fiscal. La marca de selección indica el perfil activo.

Las agendas de los perfiles son independientes. Las fichas que se habían copiado a otros perfiles en versiones anteriores permanecen en ellos.

## Eliminar datos del perfil

En **Configuración → Gestión de datos**, localiza **Eliminar datos** debajo de **Justificantes de gastos**. Comprueba el nombre del perfil y usa el acceso a [Copias de seguridad](https://github.com/javiulacia/facturamas/wiki/Copias-y-restauracion) para descargar su JSON antes de continuar.

| Acción | Consecuencia |
| --- | --- |
| Eliminar facturas | Elimina las facturas del perfil y reinicia su numeración. La contabilidad activa impide el reinicio. |
| Eliminar clientes | Elimina las fichas de clientes del perfil. Las facturas se conservan. |
| Eliminar contactos | Elimina los contactos del perfil. Los clientes se conservan. |

La primera pulsación abre un diálogo con el nombre del perfil y la acción elegida. Para continuar, escribe exactamente `ELIMINAR` y pulsa el botón final de esa categoría. La operación es irreversible. Si pulsas **Cancelar** o **Escape**, cambias de perfil o bloqueas Facturamas antes de confirmar, la operación se cancela.

## Apple Intelligence

El estado del modelo local se consulta en **Configuración → Apple Intelligence**. Habilita el asistente por separado en cada perfil del Mac. La opción queda deshabilitada si el equipo, el sistema, el idioma o la descarga del modelo impiden utilizarlo. [Guía del asistente](https://github.com/javiulacia/facturamas/wiki/Asistente-local).
