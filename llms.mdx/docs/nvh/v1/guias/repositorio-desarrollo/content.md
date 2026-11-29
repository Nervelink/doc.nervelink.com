# Repositorio de desarrollo (/docs/nvh/v1/guias/repositorio-desarrollo)



# Repositorio de desarrollo [#repositorio-de-desarrollo]

Nvh mantiene dos tipos de copias locales. Aunque ambas proceden de una fuente Git, tienen propósitos y reglas de conservación diferentes.

## Caché y Desarrollo [#caché-y-desarrollo]

<Cards>
  <Card title="Caché · Temporal">
    Se utiliza para obtener fuentes durante instalaciones y actualizaciones. Puede eliminarse y descargarse de nuevo.
  </Card>

  <Card title="Desarrollo · Persistente">
    Se utiliza para preparar y publicar productos. Puede contener cambios locales y debe conservarse.
  </Card>
</Cards>

| Tipo       | Finalidad             | Tratamiento                         |
| ---------- | --------------------- | ----------------------------------- |
| Caché      | Descarga temporal     | Recreable.                          |
| Desarrollo | Trabajo y publicación | Conservar; revisar cambios locales. |

## Cómo obtiene Nvh una copia [#cómo-obtiene-nvh-una-copia]

<Tabs items="['Desarrollo nuevo', 'Desarrollo existente']">
  <Tab value="Desarrollo nuevo">
    ```text
    Fuente configurada
         ↓
    Clone (partial / single branch)
         ↓
    Sparse Checkout
         ↓
    Rutas necesarias disponibles
    ```

    Cuando Desarrollo no existe, el gestor clona la fuente con partial clone y Sparse Checkout.
  </Tab>

  <Tab value="Desarrollo existente">
    ```text
    Copia local existente
         ↓
    Conservar archivos y cambios
         ↓
    Añadir rutas a Sparse Checkout
         ↓
    Copia preparada
    ```

    Si ya existe, el gestor conserva sus archivos y cambios locales y añade las rutas necesarias a Sparse Checkout. Obtener una copia existente no ejecuta automáticamente `git pull`.
  </Tab>
</Tabs>

## Sparse Checkout [#sparse-checkout]

Sparse Checkout limita las rutas de trabajo materializadas dentro de la copia local. Nvh combina la carpeta interna configurada en la fuente con las rutas lógicas declaradas por el producto.

El partial clone permite diferir la descarga de parte del contenido Git; no significa que no se descargue ningún objeto ni metadato del repositorio.

## Protección del trabajo local [#protección-del-trabajo-local]

<Callout title="Desarrollo no es una caché" type="warn">
  No borres Desarrollo ni ejecutes `reset --hard`, `clean` o una reclonación para resolver un error. Comprueba primero el estado Git y conserva el trabajo local.
</Callout>

La publicación exige que Desarrollo esté limpio antes de sincronizar el contenido. Si existen cambios o archivos sin seguimiento, se detiene para evitar sobrescribir trabajo ajeno.

## Qué revisar antes de publicar [#qué-revisar-antes-de-publicar]

1. La rama y el remoto corresponden a la fuente esperada.
2. Las rutas del producto están incluidas en Sparse Checkout.
3. No existen cambios locales que deban conservarse.
4. Los archivos sin seguimiento se han revisado.
5. Se dispone de permisos para publicar en la rama remota.

## API [#api]

`GestorRepositorios.ObtenerDesarrolloAsync(FuenteRepositorio, CancellationToken)`.

## Relacionado [#relacionado]

[Publicar un producto](/docs/nvh/v1/guias/publicar-producto) explica cómo se utiliza Desarrollo para sincronizar, confirmar y enviar los cambios.
