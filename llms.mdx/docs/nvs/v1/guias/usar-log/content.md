# Usar Log (/docs/nvs/v1/guias/usar-log)



<div className="fd-steps">
  <div className="fd-step">
    ## Crear un canal \[step] [#1-crear-un-canal-step]

    ```csharp
    private static readonly CanalLog _canal = new("Inventario");
    ```
  </div>

  <div className="fd-step">
    ## Emitir mensajes \[step] [#2-emitir-mensajes-step]

    ```csharp
    Log.Info(_canal, "Inventario inicializado");
    Log.Advertencia(_canal, "No hay espacio disponible");
    Log.Error(_canal, "No se pudo cargar el inventario");
    ```

    También existen sobrecargas sin canal explícito, que utilizan el canal `General`.
  </div>

  <div className="fd-step">
    ## Filtrar por severidad \[step] [#3-filtrar-por-severidad-step]

    ```csharp
    Log.NivelMinimo = TipoLog.Info;
    ```

    Los mensajes por debajo del nivel mínimo se suprimen. Los errores se emiten siempre, incluso si el canal está desactivado.
  </div>

  <div className="fd-step">
    ## Desactivar un canal \[step] [#4-desactivar-un-canal-step]

    ```csharp
    _canal.Activo = false;
    ```

    Esto suprime los niveles normales del canal, pero no los errores.
  </div>
</div>

## Sesiones [#sesiones]

`SesionLog` captura mensajes de Unity y mantiene archivos de sesión e historial maestro. Consulta sus propiedades `RutaActual`, `RutaCarpeta` y `RutaMaestro` para conocer las ubicaciones reales en el entorno de ejecución.
