# Jugador (/docs/red/v1/referencia/api/jugador)



# Jugador [#jugador]

`Jugador` representa a un participante de la sesión de red. Incluye una identidad asignada por el servidor, un nombre visible, aliases y un `Nodo` de datos asociado.

Namespace: `Nvl`.

## Identidad [#identidad]

```csharp
int id = jugador.id;
string nombre = jugador.name;
```

El `id` es asignado por el servidor y es la identidad de sesión que debes utilizar al referirte a un jugador durante una partida.

## Comparación [#comparación]

Eco define la igualdad de `Jugador` en función de su identificador. Esto permite comparar referencias procedentes de distintas partes del cliente sin depender de que sean la misma instancia de C#.

```csharp
if (jugador == Eco.Jugador)
{
    // Es el jugador local.
}
```

## Datos [#datos]

`Jugador` hereda de `DataNodeContainer`, por lo que dispone de:

```csharp
jugador.Set("Perfil/Nivel", 10);
int nivel = jugador.Get<int>("Perfil/Nivel", 1);
```

Para el jugador local, utiliza la fachada de Eco:

```csharp
Eco.EstablecerDatosJugador("Perfil/Nivel", 10);
int nivelLocal = Eco.ObtenerDatosJugador<int>("Perfil/Nivel", 1);
```

La clase base `DataNodeContainer` proporciona lectura y escritura sobre el nodo local. La sincronización del jugador local se realiza mediante las APIs de Eco o `ClienteJuego.SetPlayerData`.

## Aliases [#aliases]

Los aliases permiten asociar identificadores externos al jugador, por ejemplo un Steam ID, ID de cuenta o identificador de plataforma.

```csharp
jugador.AddAlias(steamId);
bool coincide = jugador.HasAlias(steamId);
```

Estos métodos pertenecen a `Jugador`. Los aliases pueden utilizarse por el servidor en sus mecanismos de administración y bloqueo.

<Callout title="ID frente a alias" type="info">
  El `id` de `Jugador` pertenece a la sesión de Eco. Un alias identifica externamente al usuario y no debe sustituir al ID de red como referencia de gameplay durante una sesión.
</Callout>

## Eventos [#eventos]

Los cambios de jugadores pueden observarse desde Eco mediante eventos como:

```csharp
Eco.alEntrarJugador += OnPlayerJoin;
Eco.alSalirJugador += OnPlayerLeave;
Eco.alRenombrarJugador += OnPlayerRename;
```

Retira las suscripciones cuando el consumidor deje de estar activo.

## API relacionada [#api-relacionada]

* [Eco](/docs/red/v1/referencia/api/eco)
* [Canal](/docs/red/v1/referencia/api/canal)
* [Sincronizar los datos del jugador](/docs/red/v1/guias/sincronizar-jugador)
* [Jugador.cs](https://github.com/Nervelink/eco/blob/main/src/Assets/NerveLink/Red/Comun/Jugador.cs)
