# ClienteJuego (/docs/red/v1/referencia/api/cliente-juego)



# ClienteJuego [#clientejuego]

`ClienteJuego` es la implementación interna de la sesión cliente. El gameplay habitual debe utilizar la fachada `Eco`; accede directamente a `Eco.Cliente` cuando necesites instrumentación, transporte o integración avanzada.

Namespace: `Nvl.Red`.

## Estado de sesión [#estado-de-sesión]

| Miembro                      | Tipo      | Significado                                  |
| ---------------------------- | --------- | -------------------------------------------- |
| `isConnected`                | `bool`    | Conexión activa, incluida la conexión local. |
| `isTryingToConnect`          | `bool`    | Intento de conexión en curso.                |
| `isJoiningChannel`           | `bool`    | Existe al menos una unión pendiente.         |
| `isInChannel`                | `bool`    | El cliente está en uno o más canales.        |
| `IsInChannel(int channelID)` | `bool`    | Comprueba un canal concreto.                 |
| `IsJoiningChannel(int id)`   | `bool`    | Comprueba una unión pendiente concreta.      |
| `playerID`                   | `int`     | ID del jugador local.                        |
| `playerName`                 | `string`  | Nombre del jugador local.                    |
| `jugador`                    | `Jugador` | Contenedor del jugador local.                |
| `playerData`                 | `Nodo`    | Nodo de datos del jugador local.             |

Conectado y dentro de un canal son estados diferentes. La conexión también puede estar activa en modo local, sin sockets.

## Canales [#canales]

| API                                                                                               | Función                                                                         |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `channels`                                                                                        | Lista de canales a los que pertenece el cliente. No la modifiques directamente. |
| `GetChannel(int channelID, bool createIfMissing = false)`                                         | Obtiene una representación local de un canal.                                   |
| `GetHost(int channelID)`                                                                          | Obtiene el anfitrión de un canal.                                               |
| `GetPlayer(int id, bool createIfMissing = false)`                                                 | Obtiene un jugador por ID.                                                      |
| `GetPlayer(string name)`                                                                          | Obtiene un jugador por nombre.                                                  |
| `JoinChannel(int channelID, string levelName, bool persistent, int playerLimit, string password)` | Solicita la entrada a un canal.                                                 |
| `LeaveChannel(int channelID)`                                                                     | Abandona un canal.                                                              |
| `LeaveAllChannels()`                                                                              | Abandona todos los canales.                                                     |
| `GetChannelList(AlObtenerCanales callback)`                                                       | Solicita un listado asíncrono de canales.                                       |

Para operaciones habituales de gameplay utiliza las sobrecargas estáticas de `Eco.UnirseACanal`, `Eco.SalirDeCanal` y `Eco.ObtenerCanal`.

## Datos del jugador [#datos-del-jugador]

```csharp
using Nvl;
using Nvl.Red;

ClienteJuego cliente = Eco.Cliente;
if (cliente == null || !cliente.isConnected) return;

cliente.SetPlayerData("Perfil/Nivel", 12);
int nivel = Eco.ObtenerDatosJugador<int>("Perfil/Nivel", 1);

cliente.SyncPlayerData();
```

* `SetPlayerData(string path, object val)` cambia una ruta y la envía al servidor cuando existe conexión.
* `SyncPlayerData()` envía el árbol completo de datos del jugador.
* `playerData` expone el nodo local; no es una consulta remota.

Para el gameplay normal, prefiere `Eco.EstablecerDatosJugador` y `Eco.ObtenerDatosJugador<T>`. El primero ya llama a `SetPlayerData` cuando existe conexión; `SyncPlayerData()` es la operación de bajo nivel para enviar el árbol completo después de modificaciones locales directas.

## Transporte y métricas [#transporte-y-métricas]

| Miembro                             | Significado                                       |
| ----------------------------------- | ------------------------------------------------- |
| `tcpEndPoint`                       | Endpoint TCP, si existe conexión TCP.             |
| `listeningPort`                     | Puerto UDP local asociado a `StartUDP`.           |
| `canUseUDP`                         | Indica si el cliente puede utilizar UDP.          |
| `ping`                              | Latencia observada.                               |
| `serverTime`                        | Tiempo del servidor en milisegundos.              |
| `serverUptime`                      | Tiempo de actividad del servidor en milisegundos. |
| `sentPackets` / `sentBytes`         | Métricas de envío del último segundo.             |
| `receivedPackets` / `receivedBytes` | Métricas de recepción del último segundo.         |

Métodos disponibles:

```csharp
cliente.StartUDP(puertoUdp);
cliente.StopUDP();
cliente.Connect(endpointExterno, endpointInterno);
cliente.Disconnect();
```

El método de bajo nivel `Connect` recibe un `IPEndPoint`, no una cadena. Para conectar usando una IP o dirección textual, utiliza `Eco.Conectar`.

## Archivos del servidor [#archivos-del-servidor]

| API                                                   | Función                              |
| ----------------------------------------------------- | ------------------------------------ |
| `GetFiles(string path, OnGetFiles callback)`          | Solicita un listado de archivos.     |
| `LoadFile(string filename, AlCargarArchivo callback)` | Descarga el contenido de un archivo. |
| `SaveFile(string filename, byte[] data)`              | Guarda bytes en el servidor.         |
| `DeleteFile(string filename)`                         | Solicita eliminar un archivo.        |

Las operaciones dependen de la configuración y permisos del servidor. No equivalen a sincronización de estado de gameplay.

## Paquetes y callbacks [#paquetes-y-callbacks]

`ProcessPackets()` procesa paquetes entrantes. `SendPacket` y `BroadcastPacket` son APIs de nivel bajo; evita utilizarlas para acciones de gameplay si una operación de Eco ya resuelve el caso.

El cliente también dispone de `SendCallback(Action)`, utilizado por la fachada `Eco.EnviarConRetorno` para confirmar el retorno de los paquetes enviados anteriormente.

## Código fuente [#código-fuente]

* [ClienteJuego.cs](https://github.com/Nervelink/eco/blob/main/src/Assets/NerveLink/Red/Cliente/ClienteJuego.cs)
* [Eco.cs](https://github.com/Nervelink/eco/blob/main/src/Assets/NerveLink/Red/Sistemas/Eco.cs)
