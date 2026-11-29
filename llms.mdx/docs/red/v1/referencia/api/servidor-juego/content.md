# ServidorJuego (/docs/red/v1/referencia/api/servidor-juego)



# ServidorJuego [#servidorjuego]

`ServidorJuego` concentra la lógica de una instancia de servidor de partidas: jugadores, canales, conexiones, objetos, paquetes y persistencia.

Namespace: `Nvl.Red`.

## Estado y ciclo de vida [#estado-y-ciclo-de-vida]

| Miembro           | Tipo             | Significado                                            |
| ----------------- | ---------------- | ------------------------------------------------------ |
| `isActive`        | `bool`           | El servidor está activo.                               |
| `isListening`     | `bool`           | Está escuchando conexiones TCP.                        |
| `isMultiThreaded` | `const bool`     | Informa de la compilación con o sin `SINGLE_THREADED`. |
| `tcpPort`         | `int`            | Puerto TCP de escucha.                                 |
| `udpPort`         | `int`            | Puerto UDP de escucha.                                 |
| `playerCount`     | `int`            | Número de jugadores conectados.                        |
| `players`         | `Lista<Entidad>` | Entidades conectadas al servidor.                      |
| `saveFile`        | `string`         | Nombre del archivo de guardado del servidor.           |

```csharp
ServidorJuego servidor = Servidor.game;
if (servidor != null && servidor.isActive)
{
    Debug.Log($"Jugadores: {servidor.playerCount}");
}
```

No existe una propiedad pública `isRunning` en la implementación actual; utiliza `isActive`.

## Métodos de ciclo de vida [#métodos-de-ciclo-de-vida]

| Método                                    | Función                                                           |
| ----------------------------------------- | ----------------------------------------------------------------- |
| `Start(int tcpPort = 0, int udpPort = 0)` | Inicializa el runtime del servidor y los transportes solicitados. |
| `Stop()`                                  | Detiene el servidor.                                              |
| `Listen(int port)`                        | Cambia el puerto de escucha TCP.                                  |
| `Update()`                                | Procesa el servidor cuando está compilado sin hilo dedicado.      |
| `Sleep(bool val)`                         | Pone en reposo o despierta los canales del servidor.              |
| `Load(string fileName)`                   | Restaura el estado desde un archivo.                              |
| `Save(bool stopping = false)`             | Guarda el estado del servidor.                                    |

La capa Unity que administra la instancia es `Servidor`; el servidor local y el servidor que escucha sockets comparten la misma clase de lógica.

## Delegados y eventos [#delegados-y-eventos]

```csharp
servidor.onPlayerConnect += AlConectarJugador;
servidor.onPlayerDisconnect += AlDesconectarJugador;
servidor.onShutdown += AlApagarServidor;
```

Los delegates declarados incluyen:

* `OnPlayerAction(Jugador jugador)`
* `OnShutdown()`
* `OnCustomPacket(Entidad player, Buffer buffer, BinaryReader reader, byte request, bool reliable)`

`onCustomPacket` se ejecuta desde el procesamiento de paquetes del servidor. Valida jugador, canal y datos antes de modificar el estado de una partida.

## Personalizar almacenamiento [#personalizar-almacenamiento]

`ServidorJuego.readFunc` y `ServidorJuego.writeFunc` son delegates estáticos que permiten sustituir la lectura/escritura del estado del mundo por una implementación propia, por ejemplo una integración con almacenamiento remoto.

No confundas este almacenamiento de servidor con el guardado de partida específico del juego.

## Multihilo [#multihilo]

`isMultiThreaded` refleja la compilación con la directiva `SINGLE_THREADED`. En el modo multihilo el servidor utiliza un hilo de procesamiento; con `SINGLE_THREADED`, el método `Update()` procesa el servidor desde el ciclo Unity.

<Callout title="Unity y servidor" type="warn">
  No asumas que un callback del servidor puede manipular objetos de Unity desde cualquier hilo. Traslada las operaciones que utilicen Unity API al hilo principal.
</Callout>

## Servidor local [#servidor-local]

En Unity, `Servidor` encapsula una instancia `ServidorJuego` y permite iniciar un servidor dummy sin sockets:

```csharp
Servidor.Start();
ClienteJuego cliente = Eco.Cliente;
cliente.Connect(Servidor.game);
```

En gameplay habitual utiliza `Eco.Conectar()` después de que el servidor local esté iniciado.

## Fuente [#fuente]

* [ServidorJuego.cs](https://github.com/Nervelink/eco/blob/main/src/Assets/NerveLink/Red/Servidor/ServidorJuego.cs)
* [Servidor.cs](https://github.com/Nervelink/eco/blob/main/src/Assets/NerveLink/Red/Servidor/Servidor.cs)
* [Servidor local](https://doc.nerve-link.com/docs/red/v1/guias/servidor-local)
