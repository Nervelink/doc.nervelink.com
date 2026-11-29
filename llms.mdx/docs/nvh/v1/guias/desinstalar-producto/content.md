# Desinstalar un producto (/docs/nvh/v1/guias/desinstalar-producto)



# Desinstalar un producto [#desinstalar-un-producto]

La desinstalación retira las rutas guardadas en `InstalacionPaquete.rutasInstaladas` y elimina la instalación del manifiesto.

<Callout title="La operación retira contenido del proyecto" type="warn">
  Antes de desinstalar, revisa qué rutas pertenecen al producto y conserva una copia de seguridad del proyecto. Nvh valida la propiedad de las rutas antes de retirarlas.
</Callout>

## Validaciones previas [#validaciones-previas]

Nvh comprueba que:

* El producto exista una sola vez en el manifiesto.
* No tenga productos dependientes.
* Las rutas sean válidas y no estén duplicadas.
* Las rutas no se solapen.
* Las rutas no pertenezcan a otra instalación.

## Proceso [#proceso]

<div className="fd-steps">
  <div className="fd-step">
    ### Localizar la instalación \[step] [#1-localizar-la-instalación-step]

    Nvh busca el registro del producto en el manifiesto. La operación utiliza las rutas guardadas al instalar, no las rutas actuales del catálogo.
  </div>

  <div className="fd-step">
    ### Validar dependencias y rutas \[step] [#2-validar-dependencias-y-rutas-step]

    Comprueba dependientes, propiedad y posibles solapamientos.
  </div>

  <div className="fd-step">
    ### Respaldar y retirar \[step] [#3-respaldar-y-retirar-step]

    Mueve las rutas instaladas a un directorio temporal para poder restaurarlas si ocurre un fallo posterior.
  </div>

  <div className="fd-step">
    ### Eliminar el registro \[step] [#4-eliminar-el-registro-step]

    Retira la entrada de `ManifiestoProyecto` y actualiza el estado del almacenamiento.
  </div>

  <div className="fd-step">
    ### Finalizar \[step] [#5-finalizar-step]

    Limpia el temporal y refresca AssetDatabase cuando la operación concluye correctamente.
  </div>
</div>

## Recuperación [#recuperación]

| Resultado                         | Comportamiento                                        |
| --------------------------------- | ----------------------------------------------------- |
| Operación correcta                | Rutas retiradas y registro eliminado.                 |
| Fallo después de retirar archivos | Nvh intenta restaurar el contenido desde el temporal. |
| Fallo también al restaurar        | Conserva el respaldo e informa de su ubicación.       |

<Callout title="No borres el temporal de recuperación" type="warn">
  Si la restauración falla, conserva la ubicación indicada por Nvh. Comprueba los archivos y el manifiesto antes de realizar una limpieza manual.
</Callout>

## Qué no elimina [#qué-no-elimina]

La desinstalación no elimina:

* La definición del catálogo.
* Los repositorios remotos.
* La copia persistente de Desarrollo.
* La fuente registrada.

## API [#api]

`OperacionesDesinstalacion.DesinstalarAsync(string paqueteID, CancellationToken)`.

## Relacionado [#relacionado]

<Cards>
  <Card title="Activar y desactivar" href="/docs/nvh/v1/guias/activar-desactivar">
    Cambiar el estado sin retirar archivos.
  </Card>

  <Card title="Almacenamiento" href="/docs/nvh/v1/fundamentos/almacenamiento">
    Ubicación de manifiestos y respaldos.
  </Card>
</Cards>
