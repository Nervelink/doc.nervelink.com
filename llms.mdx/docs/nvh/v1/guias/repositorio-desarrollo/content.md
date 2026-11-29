# Repositorio de desarrollo (/docs/nvh/v1/guias/repositorio-desarrollo)



# Repositorio de desarrollo [#repositorio-de-desarrollo]

Nvh mantiene dos tipos de copias locales. **Caché** contiene descargas temporales utilizadas por instalaciones y actualizaciones. **Desarrollo** es persistente y se utiliza para preparar y publicar productos.

Cuando Desarrollo no existe, el gestor clona la fuente con partial clone y Sparse Checkout. Si ya existe, conserva sus archivos y cambios locales y añade las rutas necesarias al Sparse Checkout. Obtener una copia existente no ejecuta automáticamente `git pull`.

| Tipo       | Finalidad             | Tratamiento                                       |
| ---------- | --------------------- | ------------------------------------------------- |
| Caché      | Descarga temporal     | Puede eliminarse y descargarse de nuevo.          |
| Desarrollo | Trabajo y publicación | Debe conservarse; puede contener cambios locales. |

No borres Desarrollo ni ejecutes `reset --hard`, `clean` o una reclonación para resolver un error. Comprueba primero el estado Git y conserva el trabajo local.

La publicación exige que Desarrollo esté limpio antes de sincronizar el contenido. Si existen cambios o archivos sin seguimiento, se detiene.

API: `GestorRepositorios.ObtenerDesarrolloAsync(FuenteRepositorio, CancellationToken)`.
