Empieza por comprobar la versión, el perfil activo y la operación que estabas realizando. Conserva los archivos originales. Evita borrar la carpeta de datos o utilizar las opciones de eliminación como método de diagnóstico.

## Instalación y apertura

| Síntoma | Qué comprobar |
| --- | --- |
| El ZIP contiene carpetas de código y falta `Facturamas.app` | Has descargado las fuentes. Sigue [Compilar e instalar](https://github.com/javiulacia/facturamas/wiki/Instalacion-y-actualizacion) desde la carpeta que contiene `desktop/`. |
| Terminal no encuentra `node`, `npm`, `go` o `swift` | Comprueba las herramientas y sus versiones en la [guía de instalación](https://github.com/javiulacia/facturamas/wiki/Instalacion-y-actualizacion). Abre una terminal nueva tras instalarlas. |
| Falla la verificación SHA-256 de MongoDB | Si has definido `MAC_MONGODB_TGZ`, revisa la versión y la arquitectura. Para descargar el archivo oficial, quita esa variable con `unset MAC_MONGODB_TGZ` y repite la compilación. Mantén activa la verificación. |
| El instalador pide cerrar la aplicación | Guarda y sal con **⌘Q**. Cerrar la última ventana puede mantener el proceso en el Dock. |
| El intercambio de aplicaciones falla | Comprueba que tienes permisos de escritura en Aplicaciones y que el proyecto y la instalación están en el mismo volumen. Conserva la versión anterior hasta verificar la nueva. |
| macOS muestra una advertencia de seguridad | Revisa la procedencia y la firma de la aplicación. Para una compilación local consulta las [indicaciones de Apple](https://support.apple.com/es-es/102445). |
| He olvidado mi PIN o mi contraseña | En la pantalla de bloqueo elige el acceso con macOS y cambia la credencial en [Configuración → Seguridad](https://github.com/javiulacia/facturamas/wiki/Seguridad-y-datos). |
| Desactivé el bloqueo al inicio y me pide identificación | Comprueba si saliste con la aplicación bloqueada o forzaste el cierre. El inicio directo solo se permite después de salir normalmente con la sesión desbloqueada. |
| Aparece un aviso sobre **Safe Storage** | Pertenece al Llavero de macOS. Puede aparecer aparte del diálogo de [desbloqueo de Facturamas](https://github.com/javiulacia/facturamas/wiki/Seguridad-y-datos). |

### Los servicios locales no arrancan

Cierra otras instancias de desarrollo y pulsa **Desbloquear** de nuevo. Si el error persiste, comprueba la versión de la aplicación instalada y qué procesos están escuchando en los puertos del escritorio.

```bash
plutil -extract CFBundleShortVersionString raw /Applications/Facturamas.app/Contents/Info.plist
lsof -nP -iTCP:5174 -iTCP:3001 -iTCP:27027 -sTCP:LISTEN
```

El segundo comando solo consulta los puertos. Si la aplicación está abierta y desbloqueada, es normal que aparezcan sus propios procesos. Cuando está cerrada o bloqueada, el listado puede quedar vacío.

## Perfiles y documentos

**Esperaba ver mis datos y aparece el alta inicial.** Comprueba la cuenta de macOS y si has abierto la instalación habitual. Si cambiaste de equipo, sigue [Cambiar de Mac](https://github.com/javiulacia/facturamas/wiki/Cambiar-de-Mac). Ante un error de carga de perfiles usa **Reintentar**. Mantén intacta la [carpeta de datos](https://github.com/javiulacia/facturamas/wiki/Seguridad-y-datos).

**Acabo de guardar una ficha y no la encuentro.** En Clientes, Contactos o Programaciones, borra la búsqueda y comprueba el perfil activo. El [listado conserva el filtro](https://github.com/javiulacia/facturamas/wiki/Espacio-de-trabajo) y el nombre puede haber cambiado. Si al editar aparece **Reintentar**, vuelve a cargar la ficha antes de crear otra.

**No veo las columnas para ordenar.** Al estrechar la ventana, las filas se convierten en tarjetas. Amplía la ventana o pliega la barra lateral con **⌘B** para dejar más espacio a la tabla.

**No veo el logotipo.** Al pegar una URL, la miniatura aparece después de guardar. Comprueba que el enlace abre directamente la imagen sin iniciar sesión. Si el sitio exige acceso, elige un archivo del Mac en [Identidad](https://github.com/javiulacia/facturamas/wiki/Perfiles-y-configuracion#logotipo-del-perfil). Si la imagen de internet ha cambiado, vuelve a pegar el enlace y guarda para actualizar la copia local.

**No sé si se guardó una factura.** Tras un corte o una espera larga, comprueba el perfil y busca el documento antes de volver a emitirlo. Si existe y falla la vista previa, vuelve a solicitar el PDF desde el detalle de la factura. **Duplicar** genera una factura distinta con otro número.

**No aparece Descargar todas.** En **Facturas**, busca por nombre del cliente. Si hay varias coincidencias, elige el cliente, revisa el identificador fiscal y comprueba la cantidad de PDF. Busca por separado a cada cliente.

**El resumen no coincide con los cobros.** Comprueba el año y la divisa. El [resumen anual](https://github.com/javiulacia/facturamas/wiki/Espacio-de-trabajo) incluye documentos emitidos y previsiones. Los cobros se revisan aparte.

## Hacienda

| Síntoma | Qué comprobar |
| --- | --- |
| Falta el 4T de 2026 entre los plazos de 2027 | En [Calendario fiscal](https://github.com/javiulacia/facturamas/wiki/Hacienda#leer-el-calendario), elige el ejercicio **2026**, el período **4T** y todos los estados. Revisa la periodicidad si falta un modelo. |
| Un modelo aparece **Por confirmar** | Abre **Por qué**, revisa la pregunta pendiente y contrasta el período con tus obligaciones censales. |
| El certificado ya no aparece al cambiar de Mac o al renovarlo | En **Configuración → Hacienda**, vuelve a elegir expresamente la identidad con clave privada del perfil activo. |
| Falla la importación | Comprueba que sea un único certificado con clave privada en un .p12 o .pfx protegido por contraseña, de hasta 8 MiB. Introduce la contraseña de exportación en el diálogo nativo. Si la identidad ya está en el Llavero, selecciónala allí. |
| Hay conexión pero la autenticación está pendiente | Es el resultado esperado de la comprobación pública. [Abre la sede](https://github.com/javiulacia/facturamas/wiki/Hacienda#comprobar-el-acceso-y-contrastar-el-censo) y confirma la identidad y el contribuyente en el navegador. |

## Copias e iCloud Drive

- **No disponible**. Comprueba que iCloud Drive sea accesible en Finder. Pulsa el indicador para volver a comprobarlo y selecciona una carpeta dentro de iCloud Drive. Mientras tanto puedes descargar un JSON manual.
- **No aparece Hacer copia ahora**. Si has editado las preferencias, pulsa **Guardar programación** o **Descartar**. Comprueba que no haya otra copia en curso.
- **La copia venció mientras el Mac estaba apagado**. Abre y desbloquea Facturamas. Revisa **Última copia** y el archivo en Finder. Si la escritura falla, se reintenta a los 15 minutos o al desbloquear.
- **La importación falla**. Comprueba que sea un JSON de Facturamas, que el perfil de destino sea el correcto y que el archivo se haya descargado por completo. Verifica los [límites y tipos de copia](https://github.com/javiulacia/facturamas/wiki/Copias-y-restauracion). Modificar identificadores o adjuntos a mano puede invalidar el archivo.

## Comunicar un problema

Antes de [abrir una incidencia pública](https://github.com/javiulacia/facturamas/issues), intenta reproducir el problema con datos ficticios. Incluye la versión de Facturamas y de macOS, los pasos, el resultado esperado y el observado. Oculta nombres, direcciones y rutas personales. Evita adjuntar copias JSON, facturas, credenciales, IBAN o identificadores fiscales.

## El asistente no aparece

En Configuración → Apple Intelligence consulta el motivo. Si el modelo aún se descarga, espera y pulsa **Volver a comprobar**. Comprueba también el SDK con el que se compiló la aplicación. La activación se recuerda por perfil en cada Mac.
