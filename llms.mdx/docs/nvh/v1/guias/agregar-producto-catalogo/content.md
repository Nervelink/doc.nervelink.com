# Agregar un producto al catálogo (/docs/nvh/v1/guias/agregar-producto-catalogo)



# Agregar un producto al catálogo [#agregar-un-producto-al-catálogo]

Un producto se registra en el asset `CatalogoPaquetes`. Antes de darlo de alta, prepara el repositorio remoto o el archivo UnityPackage que distribuirá su contenido.

## Datos básicos [#datos-básicos]

Completa la definición `Paquete`:

* `paqueteID`: identificador único.
* `nombre` y `descripcion`: información visible.
* `version`: versión válida.
* `categoria`: Base, Modulo, Integracion o Experimental.
* `metodoInstalacion`: RepositorioGit o UnityPackage.
* `dependencias`: identificadores y versiones mínimas requeridas.
* `etiquetas`, `nombreAutor`, `sitioAutor` e `icono`: metadatos de presentación.
* `rutasLogica`: contenido que pertenece al producto.
* `fuente`: nombre local, URL, rama y directorio interno.

## Rutas Git [#rutas-git]

Las rutas lógicas se expresan desde la raíz del proyecto Unity y deben comenzar por `Assets/`. El directorio de la fuente identifica la carpeta interna del repositorio. Nvh combina ambos valores al configurar Sparse Checkout y localizar el contenido.

Evita rutas absolutas, segmentos `.` o `..`, duplicados y solapamientos.

## UnityPackage [#unitypackage]

El archivo debe llamarse exactamente `<paqueteID>.unitypackage` y estar dentro del directorio configurado en la fuente.

## Registrar y validar [#registrar-y-validar]

La API `NervhubInicializador.OperacionesPaquetes` ofrece:

* `Agregar(Paquete)`: registra una definición nueva.
* `Actualizar(Paquete)`: sustituye una definición existente.
* `Eliminar(string)`: elimina una definición del catálogo.

El alta valida identificador, nombre, versión, categoría y método. La instalación y la publicación realizan validaciones adicionales sobre fuente, rutas y dependencias.

Prueba la instalación y desinstalación en un proyecto de desarrollo antes de distribuir el producto. Las rutas declaradas deben pertenecer al producto y no compartir contenido administrado por otro paquete.
