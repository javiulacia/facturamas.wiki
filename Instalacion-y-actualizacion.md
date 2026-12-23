Para instalar **Facturamas 4.0.0** desde GitHub, compila el código en un Mac con Apple Silicon y macOS 14 o posterior. Si ya tienes la aplicación y quieres conservar el trabajo de otro Mac, sigue también [Trasladar perfiles a otro Mac](https://github.com/javiulacia/facturamas/wiki/Cambiar-de-Mac).

## Qué necesitas

| Para | Requisitos |
| --- | --- |
| Ejecutar la aplicación ya compilada | Apple Silicon, macOS 14 o posterior y acceso a la cuenta de macOS. El paquete lleva el motor de datos local. |
| Compilar desde GitHub | Lo anterior, herramientas de línea de comandos de Xcode, Git, Node.js 24 o posterior con npm, Go 1.26 o posterior e internet para descargar dependencias. |
| Programar copias en la nube | iCloud Drive disponible para esa cuenta. Es opcional. |

Para compilar la integración con Apple Intelligence necesitas el SDK de macOS 26 o posterior. Comprueba la versión con `xcrun --show-sdk-version`. En tiempo de ejecución se comprueban macOS 26 o posterior, la disponibilidad del modelo local y el idioma español. Si falta algún requisito, los formularios manuales siguen disponibles desde macOS 14.

Para generar las cuatro acciones de Siri y Atajos, instala Xcode completo en `/Applications/Xcode.app` o configura `DEVELOPER_DIR` con su carpeta `Contents/Developer`. El paquete generado solo con las herramientas de línea de comandos permite abrir las mismas vistas mediante enlaces de Atajos. [Consulta las frases y los enlaces](https://github.com/javiulacia/facturamas/wiki/Asistente-local).

Si faltan las herramientas de Xcode, ejecuta `xcode-select --install` y deja que termine la instalación. Puedes instalar [Node.js](https://nodejs.org/es/download) y [Go](https://go.dev/dl/) para macOS. Comprueba el entorno en Terminal.

```bash
uname -m
sw_vers -productVersion
xcode-select -p
git --version
node --version
npm --version
go version
```

El primer comando debe mostrar `arm64`. La versión de escritorio actual se desarrolla únicamente para macOS.

## Instalar la versión publicada

Las descargas **Source code** de [GitHub Releases](https://github.com/javiulacia/facturamas/releases/tag/v4.0.0) contienen las fuentes. Elige uno de estos dos puntos de partida.

- **Con Git**, abre Terminal en la carpeta donde quieras conservar el proyecto y ejecuta los comandos de abajo.
- **Con el ZIP de código fuente**, descomprímelo y abre en Terminal la carpeta que contiene `backend`, `desktop` y `frontend`. Pasa directamente al paso de instalación de dependencias.

```bash
git clone --branch v4.0.0 https://github.com/javiulacia/facturamas.git
cd facturamas
```

### Instalar dependencias y compilar

```bash
npm ci --prefix frontend
npm ci --prefix desktop
npm run package:mac --prefix desktop
```

El último comando compila la interfaz, la API y los auxiliares Swift de Hacienda y del asistente, verifica la descarga de MongoDB y firma el paquete localmente. Comprueba el resultado antes de instalarlo.

```bash
app="desktop/out/Facturamas-darwin-arm64/Facturamas.app"
codesign --verify --deep --strict --verbose=1 "$app"
plutil -extract CFBundleShortVersionString raw "$app/Contents/Info.plist"
```

Espera una verificación correcta y la versión `4.0.0`. Si aparece un error, consulta [Solución de problemas](https://github.com/javiulacia/facturamas/wiki/Solucion-de-problemas).

### Instalar en Aplicaciones

Guarda los borradores y sal de la aplicación anterior con **⌘Q**. Ejecuta desde la misma carpeta del proyecto los siguientes comandos, abriendo la aplicación cuando el instalador confirme el éxito.

```bash
bash desktop/scripts/install-mac.sh
open /Applications/Facturamas.app
```

Para compilar e instalar de una vez después de instalar las dependencias, puedes utilizar `npm run install-app --prefix desktop`. Este comando vuelve a compilar.

La firma local es ad hoc. Si trasladas el paquete a otro equipo, [Gatekeeper puede bloquear la apertura](https://support.apple.com/es-es/102445). Para distribuir una aplicación compilada, consulta [Firma y publicación](https://github.com/javiulacia/facturamas/wiki/Publicacion-de-versiones).

## Actualizar sin perder datos

1. [Descarga una copia por perfil](https://github.com/javiulacia/facturamas/wiki/Copias-y-restauracion). Comprueba que cada archivo se ha guardado, termina los borradores y sal con **⌘Q**.
2. Para instalar una versión concreta, obtén las fuentes de su etiqueta en otra carpeta y repite la instalación. Si trabajas con Git y prefieres seguir la rama `main`, comprueba primero `git status` y guarda cualquier cambio local. Ejecuta el bloque siguiente desde el clon del proyecto.
3. Tras abrir la aplicación, revisa el perfil activo, las últimas facturas y el estado de las copias.

```bash
git switch main
git pull --ff-only origin main
npm ci --prefix frontend
npm ci --prefix desktop
npm run update-app --prefix desktop
```

El instalador necesita permiso de escritura en `/Applications`. Al actualizar, las dos aplicaciones deben estar en el mismo volumen. El intercambio conserva la versión anterior en `desktop/out/install.XXXXXXXX/Facturamas.app`. Guarda la ruta que imprime el instalador. Los [datos de trabajo](https://github.com/javiulacia/facturamas/wiki/Seguridad-y-datos) se mantienen en tu cuenta de macOS, separados de ambas aplicaciones.

**Siguiente paso** · [Crear un perfil y emitir la primera factura](https://github.com/javiulacia/facturamas/wiki/Primeros-pasos)
