# Publicar un producto (/docs/nvh/v1/guias/publicar-producto)



# Publicar un producto [#publicar-un-producto]

La publicación sincroniza el contenido declarado por el producto desde el proyecto Unity hacia su repositorio de Desarrollo, crea un commit y publica el HEAD en la rama configurada.

<Callout title="Operación remota" type="warn">
  Publicar modifica un repositorio persistente y un remoto. No ejecutes commits ni push sin autorización expresa.
</Callout>

## Requisitos previos [#requisitos-previos]

* El producto debe tener una fuente válida.
* Las rutas declaradas deben existir.
* Debe proporcionarse un mensaje de commit.
* El repositorio de Desarrollo debe estar limpio.
* La credencial Git debe disponer de permisos de escritura en la rama de destino.

Si Git informa de cambios locales o archivos sin seguimiento, la publicación se detiene para evitar sobrescribir trabajo ajeno.

## Flujo de publicación [#flujo-de-publicación]

<div className="fd-steps">
  <div className="fd-step">
    ### Obtener Desarrollo \[step] [#1-obtener-desarrollo-step]

    Nvh prepara u obtiene la copia persistente asociada a la fuente.
  </div>

  <div className="fd-step">
    ### Sincronizar las rutas \[step] [#2-sincronizar-las-rutas-step]

    Prepara copias temporales de las rutas declaradas desde el proyecto Unity y conserva el contenido anterior en Desarrollo.
  </div>

  <div className="fd-step">
    ### Conservar metadatos \[step] [#3-conservar-metadatos-step]

    Sustituye únicamente las rutas del producto y conserva los archivos `.meta` asociados.
  </div>

  <div className="fd-step">
    ### Preparar el commit \[step] [#4-preparar-el-commit-step]

    Añade a Git sólo las rutas declaradas del producto y crea un commit con el mensaje indicado.
  </div>

  <div className="fd-step">
    ### Publicar \[step] [#5-publicar-step]

    Ejecuta push sobre la rama configurada.
  </div>

  <div className="fd-step">
    ### Actualizar la versión \[step] [#6-actualizar-la-versión-step]

    Después de un push correcto, Nvh incrementa el componente micro de la versión del catálogo y conserva los demás componentes.
  </div>
</div>

## Métodos de distribución [#métodos-de-distribución]

<Tabs items="['Repositorio Git', 'UnityPackage']">
  <Tab value="Repositorio Git">
    Nvh sincroniza las rutas lógicas declaradas con la copia de Desarrollo, prepara el commit y publica en la rama configurada. No debe incorporar archivos ajenos al producto.
  </Tab>

  <Tab value="UnityPackage">
    Nvh exporta las rutas lógicas a un archivo `<paqueteID>.unitypackage` dentro del directorio de la fuente. El parámetro `incluirDependencias` controla si el exportador incluye dependencias del contenido.
  </Tab>
</Tabs>

## Qué ocurre si falla [#qué-ocurre-si-falla]

| Punto del fallo                             | Estado que debes comprobar                                                                     |
| ------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| Antes del commit                            | No hay una publicación confirmada; revisa la sincronización y el estado de Desarrollo.         |
| Después del commit, antes del push correcto | El commit puede permanecer localmente en Desarrollo.                                           |
| Después del push, al guardar la versión     | El contenido ya está publicado en remoto, pero el catálogo local puede no haberse actualizado. |

<Callout title="No repitas la publicación a ciegas" type="warn">
  Si el push falla, revisa el historial local y remoto antes de repetir. Si el push tuvo éxito pero falló el guardado de la versión, comprueba primero el remoto y el catálogo para evitar publicar dos veces.
</Callout>

## API [#api]

`OperacionesPublicacion.PublicarAsync(Paquete, string mensaje, bool incluirDependencias = true, CancellationToken)`.

## Relacionado [#relacionado]

<Cards>
  <Card title="Repositorio de desarrollo" href="/docs/nvh/v1/guias/repositorio-desarrollo">
    Reglas de conservación y estado Git.
  </Card>

  <Card title="Versiones y dependencias" href="/docs/nvh/v1/fundamentos/versionado-y-dependencias">
    Formato de versión e incremento tras publicar.
  </Card>
</Cards>
