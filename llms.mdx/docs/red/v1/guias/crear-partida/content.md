# Crear una partida (/docs/red/v1/guias/crear-partida)



# Crear una partida [#crear-una-partida]

Una partida en Eco combina una conexión con el servidor, un canal y el estado de juego asociado a ese canal.

```text
Conexión
   ↓
Canal
   ↓
Nivel / escena
   ↓
Objetos de red
   ↓
Estado sincronizado
```

<div className="fd-steps">
  <div className="fd-step">
    ## Conectar el cliente [#1-conectar-el-cliente]

    La fachada pública resuelve la dirección y el puerto y prepara los datos del jugador:

    ```csharp
    Eco.Conectar("127.0.0.1", 5127);
    ```

    El resultado es asíncrono. Escucha `Eco.alConectar` para saber si el intento terminó correctamente.
  </div>

  <div className="fd-step">
    ## Crear o seleccionar el canal [#2-crear-o-seleccionar-el-canal]

    Cuando la conexión se haya establecido, el cliente solicita la unión al canal:

    ```csharp
    Eco.UnirseACanal(
        idCanal: 10,
        nombreNivel: "Arena",
        persistente: false,
        salirDeActual: false
    );
    ```

    `salirDeActual: false` permite mantener la pertenencia a los canales anteriores. En la sobrecarga que recibe un nombre de nivel, el valor predeterminado de `salirDeActual` es `true`; especifícalo expresamente cuando el juego sea multicanal.
  </div>

  <div className="fd-step">
    ## Esperar la unión [#3-esperar-la-unión]

    La unión se completa de forma asíncrona. Puedes pasar un callback al método:

    ```csharp
    private void AlUnirse(int idCanal, bool exito, string error)
    {
        if (!exito)
        {
            Debug.LogError($"No se pudo entrar al canal: {error}");
            return;
        }

        Debug.Log($"Canal {idCanal} preparado: {Eco.EstaEnCanal(idCanal)}");
    }
    ```

    La firma del callback es `RedEventos.AlUnirseACanal`. También puedes suscribirte al evento estático `Eco.alUnirseACanal`.
  </div>

  <div className="fd-step">
    ## Crear el estado de la partida [#4-crear-el-estado-de-la-partida]

    Una vez dentro del canal, crea los objetos dinámicos desde un componente que tenga un `Objeto` asociado. La API pública es `Componente.Instantiate`; su canal de destino se obtiene del objeto del componente.

    ```csharp
    using Nvl;
    using Nvl.Red;
    using UnityEngine;

    public sealed class GeneradorPartida : Componente
    {
        public void CrearGuerrero(Vector3 posicion)
        {
            Instantiate("CrearGuerrero", "Unidades/Guerrero", false, posicion);
        }

        [RCR]
        private static GameObject CrearGuerrero(GameObject prefab, Vector3 posicion)
        {
            return UnityEngine.Object.Instantiate(prefab, posicion, Quaternion.identity);
        }
    }
    ```

    El método marcado con `[RCR]` devuelve el objeto que Eco debe registrar. Consulta [RCR](/docs/red/v1/comunicacion/rcr) para la firma, los IDs y la persistencia.
  </div>

  <div className="fd-step">
    ## Sincronizar el estado inicial [#5-sincronizar-el-estado-inicial]

    Modela como datos los valores que los participantes necesitan consultar durante la partida:

    ```csharp
    objeto.Set("fase", "Preparacion");
    objeto.Set("tiempo", 30);
    ```

    Si el estado debe estar disponible para jugadores que entren más tarde, elige la modalidad persistente apropiada.
  </div>

  <div className="fd-step">
    ## Enviar acciones de juego [#6-enviar-acciones-de-juego]

    Distingue las acciones de los datos:

    ```text
    Estado → Set / sincronización
    Acción → RMR
    ```

    Cambiar la vida actual de una unidad representa un cambio de estado; solicitar que ejecute una habilidad representa una acción.
  </div>

  <div className="fd-step">
    ## Finalizar la partida [#7-finalizar-la-partida]

    Salir de un canal conserva la conexión y la pertenencia a otros canales. Desconectar finaliza la sesión completa.

    ```csharp
    Eco.SalirDeCanal(10); // Abandonar sólo el canal 10.
    Eco.Desconectar();    // Finalizar la conexión.
    ```
  </div>
</div>

## Errores habituales [#errores-habituales]

* Crear objetos antes de que la unión al canal haya terminado.
* Confundir una conexión establecida con una partida lista.
* No fijar explícitamente `salirDeActual` cuando se trabaja con varios canales.
* Utilizar RMR para representar todo el estado.
* Permitir que múltiples clientes modifiquen datos críticos sin una autoridad clara.

## Referencias [#referencias]

* [Primer cliente](/docs/red/v1/guias/primer-cliente)
* [Canales](/docs/red/v1/modelo/canales)
* [Objetos](/docs/red/v1/modelo/objetos)
* [Sincronización](/docs/red/v1/comunicacion/sincronizacion)
