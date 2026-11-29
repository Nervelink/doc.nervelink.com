# Desinstalar un producto (/docs/nvh/v1/guias/desinstalar-producto)



# Desinstalar un producto [#desinstalar-un-producto]

La desinstalación retira las rutas guardadas en `InstalacionPaquete.rutasInstaladas` y elimina la instalación del manifiesto.

## Validaciones [#validaciones]

Nvh comprueba que el producto exista una sola vez, que no tenga dependientes y que sus rutas sean válidas, no estén duplicadas, no se solapen y no pertenezcan a otra instalación.

## Proceso [#proceso]

1. Localiza la instalación en el manifiesto.
2. Valida dependencias y propiedad de rutas.
3. Retira las rutas a un directorio temporal.
4. Elimina la entrada del manifiesto.
5. Limpia el temporal y refresca AssetDatabase.

Si falla una fase posterior a la retirada, Nvh intenta restaurar los archivos. Si la restauración falla, conserva el respaldo e informa de su ubicación.

La desinstalación no elimina la definición del catálogo ni los repositorios remotos o de Desarrollo.

## API [#api]

`OperacionesDesinstalacion.DesinstalarAsync(string paqueteID, CancellationToken)`.
