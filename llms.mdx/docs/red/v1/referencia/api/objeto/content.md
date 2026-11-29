# Objeto (/docs/red/v1/referencia/api/objeto)



# Objeto [#objeto]

`Objeto` representa una entidad de red concreta. Vincula la identidad del objeto de Unity con un canal, un propietario, datos sincronizados y el despacho de llamadas remotas.

## Identidad [#identidad]

```csharp
uint id = objeto.id;
ulong uid = objeto.uid;
int canal = objeto.channelID;
```

| Miembro             | Uso                                                              |
| ------------------- | ---------------------------------------------------------------- |
| `id`                | Identificador del objeto dentro del canal.                       |
| `uid`               | Identidad combinada de canal e ID.                               |
| `channelID`         | Canal al que pertenece la entidad.                               |
| `hasBeenRegistered` | Indica que completó el registro local.                           |
| `hasBeenDestroyed`  | Indica que la destrucción está en curso o se procesó.            |
| `isMine`            | El propietario coincide con el jugador local.                    |
| `ownerID`           | ID del propietario resuelto.                                     |
| `owner`             | Referencia al jugador propietario.                               |
| `PuedeEnviar`       | El objeto puede realizar operaciones de red en el estado actual. |

## Estado y datos [#estado-y-datos]

```csharp
objeto.Set("vida", 100);
int vida = objeto.Get<int>("vida", 100);
Nodo nodo = objeto.Get("vida");
```

`Set` actualiza localmente y solicita sincronización cuando se cumple el contrato del objeto y de su propietario.

## Autoridad [#autoridad]

```csharp
if (objeto.isMine)
{
    objeto.Set("vida", nuevaVida);
}
```

Cuando el emisor no es el propietario, un cambio puede requerir una solicitud al propietario. No utilices `isMine` como sistema de seguridad completo: las reglas críticas deben validarse en el lado autoritativo.

## PuedeEnviar [#puedeenviar]

```csharp
if (objeto.PuedeEnviar)
{
    objeto.Enviar("Actualizar", Objetivo.Otros, valor);
}
```

La propiedad evita enviar cuando el objeto todavía no está registrado, está destruido, no pertenece a un canal válido o atraviesa una transición en la que el protocolo no admite todavía la operación. Cuando no hay conexión, devuelve `true`; no debe interpretarse como confirmación de entrega a un servidor remoto.

## RMR [#rmr]

Los métodos remotos se declaran en componentes asociados al objeto:

```csharp
using Nvl;
using Nvl.Red;

public sealed class Unidad : Componente
{
    [RMR]
    private void RecibirDaño(int cantidad)
    {
        // Validar y aplicar.
    }
}
```

El envío se realiza con `Objeto.Enviar`:

```csharp
objeto.Enviar(nameof(RecibirDaño), Objetivo.Otros, 25);
```

No existe un método público `Send` en `Objeto`. Consulta [RMR](/docs/red/v1/comunicacion/rmr) para los objetivos y las sobrecargas disponibles.

## Enviar al propietario [#enviar-al-propietario]

`Enviar` ofrece sobrecargas para un `Jugador` o para un ID de jugador:

```csharp
objeto.Enviar(nameof(SolicitarValidacion), objeto.ownerID, valor);
```

No existe un `Objetivo.Propietario`; el propietario es un destinatario individual.

## Destrucción [#destrucción]

```csharp
objeto.DestroySelf();
objeto.DestroySelf(2f);
```

La destrucción de red coordina la eliminación con el servidor y los demás participantes. No sustituyas esta operación por `Destroy(gameObject)` en objetos registrados.

## Transferencia de propiedad [#transferencia-de-propiedad]

La propiedad de objetos dinámicos puede actualizarse con `owner` u `ownerID`. La implementación impide transferir objetos estáticos y valida que el jugador destino pertenezca al canal del objeto.

## Transferencia entre canales [#transferencia-entre-canales]

La transferencia entre canales puede cambiar el ID local de la entidad. `onTransfer` expone el callback con el nuevo canal y el nuevo ID:

```csharp
objeto.onTransfer += (nuevoCanal, nuevoID) =>
{
    // Invalidar referencias basadas en la identidad anterior.
};
```

## Código fuente [#código-fuente]

* [Objeto.cs](https://github.com/Nervelink/eco/blob/main/src/Assets/NerveLink/Red/Cliente/Objeto.cs)
* [Componente.cs](https://github.com/Nervelink/eco/blob/main/src/Assets/NerveLink/Red/Cliente/Componente.cs)
* [Objetivo.cs](https://github.com/Nervelink/eco/blob/main/src/Assets/NerveLink/Red/Comun/Objetivo.cs)
* [FuncionCacheada.cs](https://github.com/Nervelink/eco/blob/main/src/Assets/NerveLink/Red/Comun/FuncionCacheada.cs)
