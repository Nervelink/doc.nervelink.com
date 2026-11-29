# Destinatarios (/docs/red/v1/comunicacion/destinatarios)



# Destinatarios [#destinatarios]

Una llamada remota se envía dentro del contexto de un `Objeto` y su canal. Eco permite seleccionar el conjunto de participantes mediante `Objetivo` o dirigir el envío a un jugador concreto.

## Objetivos disponibles [#objetivos-disponibles]

La enumeración `Nvl.Red.Objetivo` declara estos valores:

| Objetivo           | Comportamiento                                                                                            |
| ------------------ | --------------------------------------------------------------------------------------------------------- |
| `Todos`            | Todos los jugadores actuales del canal, incluido el emisor.                                               |
| `TodosPersistente` | Todos los jugadores actuales y persistencia para los futuros.                                             |
| `Otros`            | Todos los jugadores actuales excepto el emisor.                                                           |
| `OtrosPersistente` | Los demás jugadores actuales y persistencia para futuros participantes.                                   |
| `Host`             | Anfitrión del canal. El propio código lo marca como obsoleto en la mayoría de los casos modernos.         |
| `Difusion`         | Difusión con filtro anti-spam interno.                                                                    |
| `Admin`            | Administradores del servidor.                                                                             |
| `SoloPersistente`  | No envía inmediatamente a participantes actuales; conserva el mensaje en servidor para futuros jugadores. |

## Ejemplos [#ejemplos]

Enviar a los demás participantes:

```csharp
ero.Enviar(nameof(ActualizarAnimacion), Objetivo.Otros, estado);
```

Enviar a todos, incluido el emisor:

```csharp
ero.Enviar(nameof(ReproducirEfecto), Objetivo.Todos, posicion);
```

Conservar estado para participantes futuros sin enviarlo ahora:

```csharp
ero.Enviar(nameof(EstablecerEstadoInicial), Objetivo.SoloPersistente, estado);
```

El método receptor tiene que estar marcado con `[RMR]`.

## Enviar a un jugador específico [#enviar-a-un-jugador-específico]

`Objeto.Enviar` dispone de sobrecargas para `Jugador` y `int playerID`:

```csharp
ero.Enviar(nameof(SolicitarValidacion), jugador, cantidad);
ero.Enviar(nameof(SolicitarValidacion), idJugador, cantidad);
```

Para enviar al propietario del objeto, utiliza `ero.ownerID`:

```csharp
ero.Enviar(nameof(SolicitarValidacion), ero.ownerID, cantidad);
```

No existe un elemento `Objetivo.Propietario`. El propietario es un jugador concreto, mientras que `Objetivo` representa conjuntos o destinos especiales de difusión.

## Propiedad no equivale a visibilidad [#propiedad-no-equivale-a-visibilidad]

El propietario de un objeto puede ser un participante concreto, pero el objeto puede ser visible para todos los integrantes del canal. Decide por separado quién puede ejecutar una acción y quién debe recibir la notificación de su resultado.

## Persistencia y destinatarios [#persistencia-y-destinatarios]

La persistencia define si el servidor conserva el mensaje para jugadores que se incorporen más tarde. No significa simplemente que el mensaje sea importante o que necesite entrega fiable.

## Regla de diseño [#regla-de-diseño]

| Necesidad                                | Selección                               |
| ---------------------------------------- | --------------------------------------- |
| Efecto para todos                        | `Todos`                                 |
| Acción para otros clientes               | `Otros`                                 |
| Actualización para futuros participantes | `TodosPersistente` / `OtrosPersistente` |
| Guardar sin difundir ahora               | `SoloPersistente`                       |
| Solicitud dirigida al propietario        | `ero.ownerID` como jugador destino      |
| Administración                           | `Admin`                                 |

Consulta también [Sincronización](/docs/red/v1/comunicacion/sincronizacion): una RMR y una actualización de estado resuelven problemas diferentes.
