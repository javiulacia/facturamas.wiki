Esta guía describe cómo mantener el historial de Facturamas en GitHub. Las nuevas publicaciones contienen las fuentes y las notas de versión. Las compilaciones locales quedan fuera de Git y de los adjuntos de las releases.

## Preparar el cambio

1. Parte de la rama `main` actualizada. Revisa el alcance del cambio y elige una versión aún sin publicar.
2. Mantén el mismo número en `frontend/package.json` y `desktop/package.json`. Actualiza también los dos archivos `package-lock.json`. El escritorio utiliza su propio manifiesto para la versión de la interfaz, el instalador y el paquete.
3. Actualiza [README](https://github.com/javiulacia/facturamas/blob/main/README.md), [guía rápida](https://github.com/javiulacia/facturamas/blob/main/GUIA_RAPIDA.md), notas y las páginas de esta wiki afectadas por el cambio. Identifica las limitaciones conocidas.
4. Ejecuta las [pruebas y auditorías](https://github.com/javiulacia/facturamas/wiki/Desarrollo-y-pruebas). Comprueba el primer inicio y una actualización desde la última versión con datos ficticios en un entorno separado.

## Comprobar la compilación local

```bash
npm run package:mac --prefix desktop
app="desktop/out/Facturamas-darwin-arm64/Facturamas.app"
codesign --verify --deep --strict --verbose=1 "$app"
plutil -extract CFBundleShortVersionString raw "$app/Contents/Info.plist"
plutil -extract CFBundleIdentifier raw "$app/Contents/Info.plist"
```

El identificador debe seguir siendo `com.deepcom.facturamas`. Si cambias el motor de datos, revisa también la versión, la huella SHA-256, los avisos de licencia y la compatibilidad mínima en los [scripts de empaquetado](https://github.com/javiulacia/facturamas/tree/v2.4.0/desktop/scripts).

La firma local ad hoc permite verificar la integridad del paquete local. Para una distribución externa de la aplicación compilada, consulta el [procedimiento independiente de Developer ID y notarización](https://github.com/javiulacia/facturamas/blob/v2.4.0/desktop/README.md#firma-y-notarización). Guarda certificados y credenciales fuera del repositorio.

## Revisar el commit y etiquetar

Revisa los archivos concretos antes de añadirlos. En especial, excluye `.app`, `.asar`, ejecutables, instaladores, ZIP, directorios de salida, bases de datos y copias. Comprueba también que las pruebas usen datos ficticios.

```bash
git status --short --branch
git diff --cached --stat
git diff --cached --check
```

Una vez aprobados y confirmados los cambios en `main`, determina el nombre de la etiqueta a partir del manifiesto. Comprueba que la rama activa sea `main`, que el árbol esté limpio, que `origin` sea el repositorio correcto y que el nombre esté libre tanto localmente como en GitHub.

```bash
version=$(node -p "require('./desktop/package.json').version")
tag="v$version"
git remote get-url origin
git log -1 --oneline
git tag --list "$tag"
git ls-remote --tags origin "refs/tags/$tag"
```

Si la etiqueta ya existe, conserva su destino y revisa la versión propuesta. Para una **nueva** versión con las fuentes completas, el mantenedor puede crear la etiqueta anotada y enviar conjuntamente la rama y esa etiqueta.

```bash
git tag -a "$tag" -m "Facturamas $tag para macOS" HEAD &&
git push --atomic origin main "refs/tags/$tag"
```

## Publicar las notas con GitHub CLI

Prepara un Markdown con los cambios visibles, requisitos, migraciones y comprobaciones. En el enlace de instalación usa la etiqueta publicada. Sustituye la ruta de ejemplo por el archivo revisado.

```bash
gh release create "$tag" --repo javiulacia/facturamas \
  --verify-tag --target main --title "Facturamas $tag" \
  --notes-file "/ruta/a/notas-revisadas.md"
gh release view "$tag" --repo javiulacia/facturamas \
  --json tagName,isDraft,isPrerelease,assets,url
```

Revisa que la publicación apunte a la etiqueta correcta y que `assets` esté vacío. GitHub ofrece automáticamente las descargas del código fuente. Las [versiones históricas](https://github.com/javiulacia/facturamas/wiki/Historial-de-versiones) se conservan tal como se publicaron.

## Mantener esta wiki

La wiki tiene un repositorio Git propio. La rama de la wiki es `master` y la del proyecto es `main`. Para editar la documentación, clona la wiki y comprueba sus referencias antes de cambiar nada.

```bash
git clone https://github.com/javiulacia/facturamas.wiki.git
cd facturamas.wiki
git status --short --branch
```

Actualiza las páginas afectadas, el historial y los enlaces a la etiqueta en las guías técnicas. Al cambiar de versión revisa también `Home.md`, `_Sidebar.md` y `_Footer.md`. Conserva las referencias históricas. Publica únicamente los Markdown de la wiki y comprueba la navegación en GitHub.

Las ramas de versión `release/X.Y.Z` identifican las entregas desde la 1.8.0. Comprueba que cada etiqueta anotada apunta al mismo commit que su rama y que pertenece al historial de `main`. Publica conjuntamente las referencias del repositorio principal y comprueba por separado la actualización de la wiki y las notas de la release. Mantén fuera de Git las compilaciones de Swift, Electron y la extensión de Atajos.
