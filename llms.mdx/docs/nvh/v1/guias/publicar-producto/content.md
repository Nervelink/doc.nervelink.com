# Publicar un producto (/docs/nvh/v1/guias/publicar-producto)



# Publicar un producto [#publicar-un-producto]

La publicación sincroniza el contenido declarado por el producto desde el proyecto Unity hacia su repositorio de Desarrollo, crea un commit y publica el HEAD en la rama configurada.

## Requisitos previos [#requisitos-previos]

El producto debe tener una fuente válida, rutas existentes y un mensaje de commit. El repositorio de Desarrollo debe estar limpio. Si Git informa de cambios locales o archivos sin seguimiento, la publicación se detiene para evitar sobrescribir trabajo ajeno.

## Repositorio Git [#repositorio-git]

Nvh prepara copias temporales de las rutas declaradas, conserva el contenido anterior y sustituye únicamente esas rutas en Desarrollo. También conserva los archivos `.meta` asociados. Después prepara para Git las rutas del producto, crea el commit y ejecuta push.

## UnityPackage [#unitypackage]

Nvh exporta las rutas lógicas a un archivo `<paqueteID>.unitypackage` dentro del directorio de la fuente. El parámetro `incluirDependencias` controla si el exportador incluye dependencias del contenido.

## Errores [#errores]

Si el commit se crea pero falla el push, el commit permanece localmente en Desarrollo y la publicación no se considera completada. Si el push tiene éxito pero falla el guardado de la versión, el contenido ya está publicado: comprueba el remoto y el catálogo antes de reintentar.

## Incremento de versión [#incremento-de-versión]

Después de un push exitoso, Nvh incrementa el componente micro de la versión del catálogo y conserva los demás componentes.

## API [#api]

`OperacionesPublicacion.PublicarAsync(Paquete, string mensaje, bool incluirDependencias = true, CancellationToken)`.

<Callout title="Operación remota" type="warn">
  Publicar modifica un repositorio persistente y un remoto. No ejecutes commits ni push sin autorización expresa.
</Callout>
