Para cambiar de Mac, mueve las [copias JSON por perfil](https://github.com/javiulacia/facturamas/wiki/Copias-y-restauracion). Instalar Facturamas o copiar su aplicación transfiere el programa. Los clientes, las facturas y el resto de la actividad siguen en la cuenta de origen hasta que los restaures.

## 1. Preparar el equipo de origen

1. Guarda los formularios pendientes. Identifica todos los perfiles desde el selector de la esquina inferior izquierda.
2. En cada perfil anota el último número de factura de cada serie, el último presupuesto y la próxima fecha de las programaciones activas. Guarda estas notas en un lugar privado.
3. En **Configuración → Copias de seguridad**, pulsa **Descargar copia del perfil**. Repite el proceso con cada emisor. Distingue los archivos por perfil y fecha y conserva los originales.
4. Si utilizas iCloud Drive para moverlos, comprueba en Finder que los archivos hayan terminado de sincronizarse y se puedan descargar en el destino.
5. Sal de la aplicación en el Mac de origen con **⌘Q**. Evita seguir emitiendo documentos allí durante el traslado.

El ZIP de facturas de un cliente contiene PDF para consulta. Para recuperar las fichas, contadores y programaciones necesitas el JSON.

## 2. Recuperar cada perfil en el destino

[Instala Facturamas](https://github.com/javiulacia/facturamas/wiki/Instalacion-y-actualizacion) y abre la aplicación. Si ya hay datos en el destino, exporta también una copia de cada perfil de ese Mac antes de continuar.

| Situación | Procedimiento |
| --- | --- |
| El Mac está vacío | En **Crea tu primer perfil**, pulsa **Restaurar una copia**. Selecciona el primer JSON. |
| Quieres incorporar otro emisor | Abre **Configuración → Copias de seguridad → Restaurar una copia**. Una copia individual con un identificador nuevo añade ese perfil. |
| El perfil ya existe | Selecciónalo antes de importar. La restauración individual sustituye sus registros por los de la copia. |
| El aviso identifica una copia general antigua | Detente y revisa el alcance. Si confirmas, se sustituirán todos los perfiles del destino. |

Mantén marcada **Pausar las facturas programadas al restaurar**. Comprueba el nombre del archivo, el alcance y las cantidades del resumen antes de confirmar. Después de cada recarga, verifica qué perfil está activo.

## 3. Comprobar la continuidad

- [ ] Los nombres, los identificadores fiscales y las series coinciden con los del origen.
- [ ] La última factura de cada serie se ve en el listado y el PDF se abre. Evita crear una factura real como prueba.
- [ ] Se conservan clientes, contactos, presupuestos, gastos y movimientos. Comprueba una muestra de los adjuntos disponibles.
- [ ] Has revisado las [próximas emisiones](https://github.com/javiulacia/facturamas/wiki/Presupuestos-y-programaciones) antes de volver a activar cada programación.
- [ ] Has configurado las copias automáticas en el Mac de destino y has probado **Hacer copia ahora** en cada perfil.
- [ ] Has revisado [Hacienda](https://github.com/javiulacia/facturamas/wiki/Hacienda) por perfil y ejercicio. Las respuestas y anotaciones del calendario fiscal quedan fuera del JSON. Si usas un certificado, vuelve a seleccionarlo en el nuevo Mac.

## 4. Elegir el equipo de trabajo

Las copias en iCloud Drive son archivos de recuperación. Si dos Macs emiten facturas desde la misma copia, cada uno utiliza sus propios contadores y puede repetir números o generar dos veces una factura recurrente. Continúa la actividad en un solo Mac y conserva el respaldo original hasta verificar el traslado.
