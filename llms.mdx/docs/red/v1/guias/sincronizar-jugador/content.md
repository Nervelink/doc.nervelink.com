# Sincronizar los datos del jugador (/docs/red/v1/guias/sincronizar-jugador)



# Sincronizar los datos del jugador [#sincronizar-los-datos-del-jugador]

Eco separa los datos del jugador de los datos de un `Objeto`. Esto permite almacenar información asociada al participante de la sesión sin convertirla en estado de una entidad del mundo.

<Callout title="Jugador ≠ Objeto" type="info">
  Utiliza `ClienteJuego.playerData` para los datos del jugador local y `Objeto` para entidades de red del mundo. Ambos usan `Nodo`, pero tienen ciclos de vida distintos.
</Callout>

## Obtener el cliente [#obtener-el-cliente]

La fachada expone el cliente interno mediante `Eco.Cliente`. Para la mayoría de operaciones habituales, utiliza primero los métodos estáticos de Eco; el acceso directo a `ClienteJuego` es útil para personalización avanzada.

```csharp
using Nvl;
using Nvl.Red;

ClienteJuego cliente = Eco.Cliente;
if (cliente == null || !cliente.isConnected) return;
```

## Asignar un dato [#asignar-un-dato]

Utiliza `SetPlayerData` para modificar una ruta y solicitar su sincronización:

```csharp
cliente.SetPlayerData("Perfil/Nivel", 12);
cliente.SetPlayerData("Perfil/Clase", "Caballero");
```

El método actualiza el `Nodo` local y envía el cambio al servidor cuando existe conexión.

## Leer el árbol de datos [#leer-el-árbol-de-datos]

`playerData` expone el `Nodo` asociado al jugador local:

```csharp
Nodo datos = cliente.playerData;
```

Para consultar rutas concretas, utiliza las operaciones de lectura de `Nodo` disponibles en la versión integrada. No sustituyas `SetPlayerData` por una escritura local si esperas que el servidor reciba el cambio.

## Sincronizar el árbol completo [#sincronizar-el-árbol-completo]

Si modificas manualmente el `Nodo` de `playerData`, llama a `SyncPlayerData()` para enviar el árbol completo:

```csharp
cliente.SyncPlayerData();
```

No es necesario llamar a `SyncPlayerData` después de cada `SetPlayerData`: ese método ya envía la ruta y el valor que se han modificado.

## Diferencia con el estado del mundo [#diferencia-con-el-estado-del-mundo]

| API                                       | Alcance                                          |
| ----------------------------------------- | ------------------------------------------------ |
| `ClienteJuego.playerData`                 | Datos del participante local.                    |
| `ClienteJuego.SetPlayerData(path, value)` | Cambia y envía una ruta del jugador.             |
| `ClienteJuego.SyncPlayerData()`           | Envía el árbol completo del jugador.             |
| `Objeto.Set(path, value)`                 | Cambia y sincroniza datos de una entidad de red. |

Los datos del jugador no sustituyen la persistencia de canales, objetos ni el sistema de guardado de partida del juego.

## Referencia de código [#referencia-de-código]

* [ClienteJuego.cs — playerData y SetPlayerData](https://github.com/Nervelink/eco/blob/main/src/Assets/NerveLink/Red/Cliente/ClienteJuego.cs)
* [Jugador y datos del participante](https://github.com/Nervelink/eco/tree/main/src/Assets/NerveLink/Red/Comun)
