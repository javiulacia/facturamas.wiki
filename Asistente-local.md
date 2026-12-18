Para compilar la integración con Apple Intelligence necesitas el SDK de macOS 26 o posterior. Comprueba la versión con `xcrun --show-sdk-version`. En tiempo de ejecución se comprueban macOS 26 o posterior, la disponibilidad del modelo local y el idioma español. Si falta algún requisito, los formularios manuales siguen disponibles desde macOS 14.

## Borradores con Apple Intelligence

1. En **Configuración → Apple Intelligence**, comprueba el estado del modelo y activa el asistente en el perfil deseado. La opción empieza desactivada. Si el Mac es incompatible, se deshabilita y se oculta el acceso lateral.
2. En **Asistente**, elige **Factura** o **Presupuesto**. También puedes pulsar **Crear con IA** en un formulario nuevo.
3. Escribe una sola línea, por ejemplo «Para Taller Norte, 8 horas de soporte a 65 por hora, con un plazo de 30 días». Usa cifras y la moneda configurada en el perfil. Pulsa **Preparar borrador**.
4. Comprueba el cliente, el concepto, las cantidades, las fechas y los impuestos. Si hay varias coincidencias o falta información, completa la ficha. Solo se guarda al confirmar el formulario.

El modelo puede equivocarse. La frase permanece en memoria durante la revisión. El asistente local funciona sin claves de API ni servicios de IA externos.
