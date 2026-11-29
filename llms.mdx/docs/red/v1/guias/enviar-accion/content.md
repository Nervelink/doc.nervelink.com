# Enviar una acción (/docs/red/v1/guias/enviar-accion)



# Enviar una acción [#enviar-una-acción]

Una llamada remota utiliza un método marcado con `[RMR]` dentro de la jerarquía del `Objeto`. El emisor llama a `Objeto.Enviar` y selecciona un objetivo o un jugador concreto.

<div className="fd-steps">
  <div className="fd-step">
    ## Declarar el receptor remoto [#1-declarar-el-receptor-remoto]

    ```csharp
    using Nvl;
    using Nvl.Red;
    using UnityEngine;

    public sealed class Unidad : Componente
    {
        public void SolicitarAtaque(int daño)
        {
            if (ero == null || !Eco.EstaConectado || !ero.PuedeEnviar) return;

            ero.Enviar(nameof(Atacar), Objetivo.Otros, daño);
        }

        [RMR]
        private void Atacar(int daño)
        {
            Debug.Log($"Se recibió la orden de ataque con daño {daño}.");
        }
    }
    ```

    El método receptor puede ser privado. Eco lo registra porque está marcado con `[RMR]`.
  </div>

  <div className="fd-step">
    ## Elegir quién recibe la llamada [#2-elegir-quién-recibe-la-llamada]

    La enumeración `Objetivo` ofrece estos valores:

    | Objetivo           | Comportamiento                                                              |
    | ------------------ | --------------------------------------------------------------------------- |
    | `Todos`            | Jugadores actuales del canal, incluido el emisor.                           |
    | `TodosPersistente` | Jugadores actuales y conservación para futuros participantes.               |
    | `Otros`            | Jugadores actuales, excepto el emisor.                                      |
    | `OtrosPersistente` | Otros jugadores y conservación para futuros participantes.                  |
    | `Host`             | Anfitrión del canal; está obsoleto para la mayoría de los casos modernos.   |
    | `Difusion`         | Difusión con filtro anti-spam interno.                                      |
    | `Admin`            | Administradores del servidor.                                               |
    | `SoloPersistente`  | Guarda el mensaje sin enviarlo inmediatamente a los participantes actuales. |

    Ejemplo:

    ```csharp
    ero.Enviar(nameof(ActualizarAnimacion), Objetivo.Otros, estado);
    ```
  </div>

  <div className="fd-step">
    ## Enviar al propietario del objeto [#3-enviar-al-propietario-del-objeto]

    No existe un valor `Objetivo.Propietario`. Para dirigir una RMR al propietario actual, utiliza el identificador de jugador que expone `ero.ownerID`:

    ```csharp
    ero.Enviar(nameof(SolicitarValidacion), ero.ownerID, daño);
    ```

    La sobrecarga `Enviar(string rfcName, int playerID, params object[] objs)` envía la llamada al jugador indicado. El método receptor sigue necesitando `[RMR]`.

    Si el propietario es el propio jugador local, ejecuta la lógica localmente en lugar de enviarte una solicitud remota a ti mismo.
  </div>

  <div className="fd-step">
    ## Autoridad [#4-autoridad]

    Una RMR transporta una solicitud o acción; no hace confiables sus parámetros. Si el método debe ejecutarse sólo en el propietario, compruébalo dentro del receptor:

    ```csharp
    [RMR]
    private void SolicitarValidacion(int daño)
    {
        if (ero == null || !ero.isMine) return;

        // Validar reglas de juego antes de cambiar el estado.
    }
    ```

    Para un juego con servidor autoritativo, la validación real de reglas críticas debe realizarse en el lado servidor. `isMine` describe la propiedad del objeto en el cliente actual; no es una frontera de seguridad por sí sola.
  </div>

  <div className="fd-step">
    ## Acción frente a estado [#5-acción-frente-a-estado]

    | Necesidad                              | Mecanismo                                         |
    | -------------------------------------- | ------------------------------------------------- |
    | Ejecutar un ataque, sonido o habilidad | RMR                                               |
    | Mantener la vida actual                | `Set` / sincronización                            |
    | Entregar estado a jugadores futuros    | Estado persistente                                |
    | Enviar a un único participante         | Sobrecarga de `Enviar` con `Jugador` o `playerID` |

    No conviertas una secuencia de cambios de estado en muchas llamadas remotas si el modelo de sincronización de datos resuelve el problema.
  </div>

  <div className="fd-step">
    ## Múltiples canales [#6-múltiples-canales]

    La llamada se emite en el contexto del `Objeto`, que tiene un `channelID`. La conexión puede participar en varios canales; no infieras un canal único para todos los objetos ni uses un canal global como sustituto del contexto de cada entidad.
  </div>
</div>

## Referencias [#referencias]

* [RMR](/docs/red/v1/comunicacion/rmr)
* [Destinatarios](/docs/red/v1/comunicacion/destinatarios)
* [Sincronización](/docs/red/v1/comunicacion/sincronizacion)
* [Objeto](/docs/red/v1/referencia/api/objeto)
