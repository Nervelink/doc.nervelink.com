# Usar Vesta (/docs/nvs/v1/guias/usar-vesta)



<div className="fd-steps">
  <div className="fd-step">
    ## Implementa ICache \[step] [#1-implementa-icache-step]

    Implementa los callbacks en los componentes cuyo estado deba reiniciarse al entrar o salir del pool:

    ```csharp
    using UnityEngine;
    using Nvl;

    public sealed class ReinicioPool : MonoBehaviour, ICache
    {
        public void AlObtenerDeCache()
        {
            // Preparar el estado de la instancia.
        }

        public void AlLiberarACache()
        {
            // Detener procesos y liberar referencias.
        }
    }
    ```
  </div>

  <div className="fd-step">
    ## Obtener una instancia \[step] [#2-obtener-una-instancia-step]

    ```csharp
    GameObject instancia = Vesta.I.Obtener(prefab);
    ```

    Vesta crea la pool si todavía no existe para ese prefab. La instancia se activa después de ejecutar los callbacks `AlObtenerDeCache`.
  </div>

  <div className="fd-step">
    ## Devolver la instancia \[step] [#3-devolver-la-instancia-step]

    ```csharp
    Vesta.I.Liberar(instancia);
    ```

    Vesta valida que la instancia pertenezca a una pool y que no se haya liberado anteriormente. Después ejecuta el callback de liberación, restaura la transformación local guardada y desactiva el objeto.
  </div>

  <div className="fd-step">
    ## Precalentar \[step] [#4-precalentar-step]

    ```csharp
    Vesta.I.Precalentar(prefab, 10);
    ```

    La operación obtiene y devuelve la cantidad indicada para preparar la pool.
  </div>

  <div className="fd-step">
    ## Comprobar el estado \[step] [#5-comprobar-el-estado-step]

    Usa `ObtenerCantidadActivas(prefab)`, `ObtenerCantidadCaches()` y `Pertenece(instancia)` para consultar el estado.

    <Callout title="Devuelve antes de limpiar" type="warn">
      No limpies una pool mientras mantenga instancias prestadas. Vesta no debe tratarse como un recolector global de objetos activos.
    </Callout>
  </div>
</div>
