Para trasladar tu trabajo a otro Mac, descarga un JSON por cada perfil. Cada copia incluye los datos fiscales, clientes, contactos, facturas, presupuestos, facturas programadas, gastos, movimientos bancarios y contadores del perfil, además de los PDF, adjuntos y logotipo locales disponibles.

El JSON v5 incluye los originales de los justificantes guardados en la base de datos. Para recuperar imágenes de gastos usa la versión 3.9.2 o posterior. Las rutas y autorizaciones de Finder son propias de cada Mac. Restaurar el JSON permite descargar los adjuntos desde **Gastos** y conserva las carpetas existentes sin copiar en bloque los ficheros restaurados.

En [Hacienda](https://github.com/javiulacia/facturamas/wiki/Hacienda), las respuestas del cuestionario, las anotaciones manuales y la referencia al certificado se guardan en este Mac y quedan fuera de las copias JSON, incluidas las programadas. Revisa esos ajustes después de restaurar un perfil.

## Descargar una copia manual

1. Comprueba el perfil activo y guarda los cambios pendientes.
2. En **Configuración → Copias de seguridad**, localiza **Copia manual** y comprueba el nombre del emisor.
3. Pulsa **Descargar copia del perfil**. Conserva el JSON en una ubicación privada y repite el proceso para cada perfil.

Los JSON se guardan sin cifrado adicional. Conserva una copia independiente antes de actualizar la aplicación o restaurar datos.

## Programar copias en iCloud Drive

La programación empieza desactivada. Cada perfil tiene sus propios ajustes en este Mac.

1. Abre **Copias de seguridad** y comprueba que iCloud Drive aparece como **Disponible**. Si no está disponible, revisa el acceso a iCloud Drive y pulsa el indicador para volver a comprobarlo.
2. Activa **Programar copias**. Elige frecuencia diaria, semanal o mensual, la hora local y, si corresponde, el día. Si eliges el día 31, en meses más cortos se usa el último día.
3. Conserva `iCloud Drive/Facturamas` o pulsa **Elegir carpeta** dentro de iCloud Drive. Cada perfil tendrá su propia subcarpeta `Perfil-<identificador>`.
4. Pulsa **Guardar programación**. Prueba **Hacer copia ahora** y comprueba el archivo en Finder. **Última copia** indica cuándo se escribió el archivo localmente. macOS gestiona la sincronización.

Si la aplicación estaba cerrada o bloqueada, el siguiente desbloqueo comprueba todos los perfiles. Aunque hayan vencido varios plazos, se genera una sola copia actual por perfil pendiente. Si falla una copia vencida, se reintenta a los 15 minutos o al siguiente desbloqueo.

## Restaurar sin mezclar perfiles

1. Guarda los borradores y exporta los datos actuales. En **Restaurar una copia**, mantén marcada **Pausar las facturas programadas al restaurar** para evitar emisiones pendientes inesperadas.
2. Pulsa **Seleccionar archivo JSON**. En una instalación vacía también puedes entrar desde **Crea tu primer perfil → Restaurar una copia**.
3. Revisa el nombre, las cantidades y el alcance antes de confirmar.

| Tipo de copia | Resultado |
| --- | --- |
| Individual de un perfil existente | Selecciona ese perfil antes de restaurar. Se sustituyen sus datos y se mantienen los demás. |
| Individual de un perfil ausente | Se recupera como perfil independiente. |
| General antigua | **Sustituye todos los perfiles**, incluso los que no figuran en el archivo. |

Tras la recarga, comprueba los documentos y las programaciones. En un Mac nuevo, configura de nuevo las copias de iCloud Drive.

La importación admite formatos compatibles de las versiones 1 a 5 del JSON. El formato individual corresponde a la versión 5 y conserva el historial contable. Restaurar una copia anterior que eliminaría parte de ese historial o reduciría la numeración queda bloqueado. El límite de importación es 512 MiB y cada PDF adjunto admite hasta 15 MiB. Si falla, conserva el archivo original y consulta [Solución de problemas](https://github.com/javiulacia/facturamas/wiki/Solucion-de-problemas).
