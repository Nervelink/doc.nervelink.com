# Objetivo (/docs/red/v1/referencia/api/objetivo)



# Objetivo [#objetivo]

`Objetivo` determina quién recibe una RMR y si la operación se conserva en el servidor para participantes futuros.

Namespace: `Nvl.Red`.

```csharp
ero.Enviar(nameof(Abrir), Objetivo.Todos);
ero.Enviar(nameof(Actualizar), Objetivo.OtrosPersistente);
```

El método receptor debe estar marcado con `[RMR]`.

## Modos disponibles [#modos-disponibles]

| Objetivo           | Receptor                                             | Persistencia | Uso                                                                          |
| ------------------ | ---------------------------------------------------- | ------------ | ---------------------------------------------------------------------------- |
| `Todos`            | Todos los jugadores actuales, incluido el emisor.    | No           | Evento inmediato.                                                            |
| `TodosPersistente` | Todos los actuales.                                  | Sí           | Estado que debe reconstruirse.                                               |
| `Otros`            | Todos excepto el emisor.                             | No           | El emisor ya aplicó el efecto.                                               |
| `OtrosPersistente` | Todos excepto el emisor.                             | Sí           | Estado para participantes actuales y futuros.                                |
| `Host`             | Anfitrión del canal.                                 | No           | Valor heredado; marcado como obsoleto para la mayoría de los casos modernos. |
| `Difusion`         | Destinatarios de difusión.                           | No           | Difusión con filtro anti-spam interno.                                       |
| `Admin`            | Administradores.                                     | No           | Mensajes de administración.                                                  |
| `SoloPersistente`  | No se envía inmediatamente a participantes actuales. | Sí           | Registrar estado para futuras entradas.                                      |

<Callout title="Objetivo no decide autoridad" type="warn">
  El destinatario determina quién recibe el mensaje. La autoridad sobre un `Objeto` es una cuestión diferente y debe resolverse mediante ownership y validaciones del receptor.
</Callout>

## Persistencia [#persistencia]

Los objetivos persistentes no significan simplemente «enviar varias veces». El servidor conserva la operación para que los jugadores que entren posteriormente puedan reconstruir el estado correspondiente.

Ejemplos de aplicación:

* registrar una puerta que ya fue abierta;
* conservar un objeto creado para la sesión;
* reflejar una configuración de canal;
* conservar una acción que forma parte de la reconstrucción del canal.

## Ejemplos [#ejemplos]

Enviar a todos los participantes:

```csharp
ero.Enviar(nameof(Activar), Objetivo.TodosPersistente);
```

Si el emisor ya ejecutó la acción localmente y no necesita recibir su propia RMR:

```csharp
ero.Enviar(nameof(Activar), Objetivo.OtrosPersistente);
```

Conservar la operación sin enviarla ahora:

```csharp
ero.Enviar(nameof(EstablecerEstadoInicial), Objetivo.SoloPersistente, estado);
```

## Objetivo y jugador concreto [#objetivo-y-jugador-concreto]

`Objetivo` representa conjuntos o destinos especiales de difusión. Para enviar a un único jugador, utiliza una sobrecarga de `Objeto.Enviar` que reciba `Jugador` o `playerID`. Para el propietario actual, utiliza `ero.ownerID`; no existe `Objetivo.Propietario`.

## Código fuente [#código-fuente]

* [Objetivo.cs](https://github.com/Nervelink/eco/blob/main/src/Assets/NerveLink/Red/Comun/Objetivo.cs)
* [Objeto.cs](https://github.com/Nervelink/eco/blob/main/src/Assets/NerveLink/Red/Cliente/Objeto.cs)
* [RMR](/docs/red/v1/comunicacion/rmr)
* [Destinatarios](/docs/red/v1/comunicacion/destinatarios)
