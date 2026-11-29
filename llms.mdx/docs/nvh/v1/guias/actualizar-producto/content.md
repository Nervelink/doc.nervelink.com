# Actualizar un producto (/docs/nvh/v1/guias/actualizar-producto)



# Actualizar un producto [#actualizar-un-producto]

La actualización se divide en preparación y aplicación.

## Preparar [#preparar]

`PrepararAsync` comprueba que el producto esté instalado, que la versión del catálogo sea superior, valida dependencias y descarga la fuente a Caché. Esta fase no modifica los archivos instalados.

## Aplicar [#aplicar]

`AplicarAsync` valida que el repositorio preparado corresponda a la fuente esperada, comprueba las rutas, crea un respaldo temporal, retira el contenido anterior e incorpora la nueva versión. Después refresca AssetDatabase y actualiza versión, método, rutas y dependencias del manifiesto.

## Recuperación [#recuperación]

Si falla la sustitución, Nvh intenta retirar las rutas nuevas y restaurar el respaldo anterior. Si la restauración también falla, conserva el directorio temporal e informa de su ubicación.

## Restricciones [#restricciones]

* La versión nueva debe ser estrictamente superior.
* La instalación debe tener rutas registradas.
* Las rutas deben ser válidas y no presentar solapamientos no permitidos.
* Las dependencias deben seguir cumpliéndose.
* No elimines un respaldo de una operación fallida antes de comprobar el estado del proyecto.

## API [#api]

* `OperacionesActualizacion.PrepararAsync(Paquete, CancellationToken)`
* `OperacionesActualizacion.AplicarAsync(Paquete, RepositorioLocal, CancellationToken)`
