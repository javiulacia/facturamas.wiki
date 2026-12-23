En **Configuración → Hacienda** puedes revisar las obligaciones de cada [perfil](https://github.com/javiulacia/facturamas/wiki/Perfiles-y-configuracion) y vincular una identidad del Llavero de macOS. El calendario de Facturamas 4.0.0 funciona sin conexión, sin certificado y con la contabilidad desactivada.

## Preparar el ejercicio

1. Comprueba el nombre del autónomo o de la sociedad en la cabecera. En **Obligaciones fiscales**, elige el ejercicio y confirma el territorio. El cuestionario se adapta a tus respuestas.
2. Introduce el **alta fiscal de la actividad**. Puede ser anterior al inicio de los libros. Si ya llevas la contabilidad, revisa las sugerencias de actividad, régimen o cierre. Los movimientos aportan indicios y un trimestre sin facturas sigue pudiendo tener obligaciones.
3. Revisa la periodicidad del IVA y la de las retenciones por separado. Distingue las retenciones practicadas al pagar a terceros de las que aplican los clientes al pagarte. Si falta un dato, elige **No lo sé** o deja la fecha en blanco.
4. Pulsa **Guardar respuestas** y después **Ver calendario**. Si modificas un ejercicio con anotaciones manuales, Facturamas pregunta si quieres retirarlas para volver a contrastar los resultados. Los otros ejercicios se conservan.

La [matriz de los 17 modelos](https://github.com/javiulacia/facturamas/blob/v4.0.0/MODELOS_AEAT.md) recoge las condiciones, excepciones y fuentes que utiliza la aplicación.

| Perfil | Modelos que se evalúan según el caso |
| --- | --- |
| Autónomo | Renta y pagos fraccionados del IRPF (100, 130, 131). |
| Sociedad | Impuesto sobre Sociedades y pagos fraccionados (200, 202). |
| Ambos | IVA (303, 390), retenciones y resúmenes (111, 190, 115, 180, 123, 193, 216, 296), operaciones con terceros e intracomunitarias (347, 349). |

La propuesta cubre el régimen común de la AEAT con IVA peninsular o balear. Revisa aparte los regímenes forales, la tributación compartida, Canarias, Ceuta y Melilla. Para los plazos municipales consulta al ayuntamiento o a la entidad recaudadora que te corresponda.

## Leer el calendario

Abre **Finanzas → Calendario fiscal**. Selecciona el ejercicio declarado, incluso cuando venza al año siguiente. Para revisar el último trimestre de 2026 elige **2026** y **4T**. Filtra por modelo o estado y compara las columnas de presentación y domiciliación. La domiciliación solo procede cuando corresponda efectuar un ingreso por esa vía.

Cada fila tiene un enlace a la AEAT. Abre **Por qué** para ver la regla, las instrucciones del modelo y el acceso a la pregunta pendiente, si la hay.

- **Aplica** y **No aplica** reflejan la propuesta local para ese supuesto y período.
- **Por confirmar** invita a revisar un dato o una excepción. Si el régimen cambió durante el año, contrasta cada período afectado.
- **Por determinar** indica que falta concretar el período o el cierre. **Pendiente de publicación** indica que la aplicación aún no dispone de una fecha revisada.

Los [plazos revisados](https://github.com/javiulacia/facturamas/blob/v4.0.0/PLAZOS_AEAT.md) abarcan los vencimientos de 2026 y 2027. La vista parcial de 2025 recoge los que vencen en 2026. Para el modelo 200 usa el año del cierre. Si este difiere del 31 de diciembre, revisa la nota de cálculo y los festivos aplicables.

## Vincular un certificado en el Mac

En **Configuración → Hacienda → Certificado digital**, elige **Seleccionar del Llavero** o **Importar .p12 o .pfx**. Para importar, selecciona un archivo protegido por contraseña, de hasta 8 MiB y con una única identidad. Introduce la contraseña en el diálogo nativo y revisa los datos antes de confirmar la incorporación al Llavero. En macOS 14 un archivo sin clave privada puede dejar un certificado público en el Llavero sin vincularlo.

Comprueba titular, emisor, caducidad y NIF enmascarado. Si actúas por una sociedad, comprueba también la entidad representada y tus facultades. Una coincidencia de NIF por sí sola no acredita la representación. Para sustituir la identidad, realiza una nueva selección. **Desvincular** conserva el certificado en el Llavero.

## Comprobar el acceso y contrastar el censo

Pulsa **Probar conexión con la AEAT**. Revisa la hora, el resultado y el siguiente paso de cada comprobación.

| Comprobación | Qué indica |
| --- | --- |
| Certificado local | Comprueba la vigencia, la confianza de macOS y el acceso a la clave privada. El Llavero puede pedir permiso para una prueba local. La revocación en tiempo real queda sin comprobar. |
| Conectividad | Comprueba por HTTPS si responde la sede pública. La petición no adjunta el certificado ni información fiscal. Se puede ejecutar sin vincular una identidad. |
| Identificación ante la AEAT | Queda **pendiente de comprobación manual**. Facturamas no ha identificado un servicio oficial de solo lectura que confirme de forma inequívoca la identidad autenticada. |

1. Pulsa **Abrir la sede para verificar el acceso**. Selecciona en el navegador la misma identidad y confirma el contribuyente. El navegador gestiona su propia sesión.
2. Sigue **Área personal → Mis datos censales → Mis obligaciones**. Contrasta los modelos, la periodicidad y la vigencia. Puedes marcar que has comprobado personalmente el acceso para esa prueba.
3. En **Calendario fiscal → Por qué → Comprobación manual**, indica lo que has verificado para ese modelo y período. La sugerencia local sigue visible. Usa **Con anotación manual** para ver tus comprobaciones y **Sin comprobar** para retirar una.

Las anotaciones son personales. Facturamas no genera, firma ni presenta declaraciones, ordena pagos ni modifica el censo.

## Qué queda guardado

Las respuestas y las anotaciones se guardan en la aplicación por perfil y ejercicio en este Mac. El vínculo del certificado usa una referencia local por perfil y equipo. El fichero, la contraseña y la clave privada quedan fuera del asistente, la API y las copias de Facturamas. Los resultados de la prueba de conexión y la confirmación personal del acceso son temporales.

Las [copias JSON](https://github.com/javiulacia/facturamas/wiki/Copias-y-restauracion) excluyen las respuestas, las anotaciones y el vínculo. Al [cambiar de Mac](https://github.com/javiulacia/facturamas/wiki/Cambiar-de-Mac), configura de nuevo cada ejercicio que necesites y vuelve a elegir expresamente la identidad.

[Guía de Hacienda y pruebas](https://github.com/javiulacia/facturamas/blob/v4.0.0/HACIENDA.md) · [Llavero y privacidad](https://github.com/javiulacia/facturamas/blob/v4.0.0/desktop/LLAVERO_HACIENDA.md) · [Solución de problemas](https://github.com/javiulacia/facturamas/wiki/Solucion-de-problemas#hacienda)
