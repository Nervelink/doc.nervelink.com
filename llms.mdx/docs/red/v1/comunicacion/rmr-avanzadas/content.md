# RMR avanzadas (/docs/red/v1/comunicacion/rmr-avanzadas)



# RMR avanzadas [#rmr-avanzadas]

Las &#x2A;*RMR (Red Método Remoto)** son el mecanismo de Eco para ejecutar métodos registrados en componentes asociados a un `Objeto`. Una RMR representa una acción o notificación; no debe sustituir a la sincronización de estado.

## Declarar el receptor [#declarar-el-receptor]

El método receptor debe estar marcado con `[RMR]`, atributo del namespace `Nvl`:

```csharp
using Nvl;
using Nvl.Red;

public sealed class Unidad : Componente
{
    [RMR]
    private void RecibirDaño(int cantidad)
    {
        // Validar autoridad y aplicar la acción.
    }
}
```

Los métodos remotos pueden ser privados. Eco registra los métodos marcados de los componentes en la jerarquía del objeto.

## Enviar una llamada [#enviar-una-llamada]

```csharp
ero.Enviar(nameof(RecibirDaño), Objetivo.Otros, 25);
```

La API pública se llama `Enviar`, no `Send`. Puedes seleccionar un objetivo enumerado o un jugador concreto. Consulta [Destinatarios](/docs/red/v1/comunicacion/destinatarios) para ver las sobrecargas.

## Persistencia de destinatarios [#persistencia-de-destinatarios]

La enumeración `Objetivo` incluye variantes persistentes:

| Valor              | Comportamiento                                                                            |
| ------------------ | ----------------------------------------------------------------------------------------- |
| `TodosPersistente` | Envía a los jugadores actuales y conserva el mensaje para participantes futuros.          |
| `OtrosPersistente` | Envía a los demás jugadores actuales y conserva el mensaje para participantes futuros.    |
| `SoloPersistente`  | Conserva el mensaje en servidor sin enviarlo inmediatamente a los participantes actuales. |

Ejemplo:

```csharp
ero.Enviar(nameof(EstablecerEstadoInicial), Objetivo.SoloPersistente, estado);
```

La persistencia debe utilizarse cuando el mensaje forma parte del estado que se debe reconstruir, no para almacenar cualquier evento visual o efímero.

## ID de RMR [#id-de-rmr]

Un método puede identificarse por nombre o mediante un ID de byte:

```csharp
[RMR(123)]
private void ActualizarEstado(int estado)
{
}
```

No reutilices el mismo ID para métodos diferentes dentro del mismo objeto. Para la mayoría de los comandos de gameplay, el nombre facilita el diagnóstico y reduce errores de mantenimiento.

## Destinatario propietario [#destinatario-propietario]

No existe un miembro `Objetivo.Propietario`. Para enviar a un jugador concreto utiliza la sobrecarga con `Jugador` o `playerID`. Para el propietario actual:

```csharp
ero.Enviar(nameof(SolicitarValidacion), ero.ownerID, valor);
```

El método receptor debe seguir marcado con `[RMR]`. Si el emisor ya es el propietario, ejecuta la lógica localmente cuando corresponda.

## Autoridad y confirmación [#autoridad-y-confirmación]

Una RMR que llega correctamente sigue siendo una solicitud con parámetros no confiables. El receptor debe validar propietario, canal y reglas de juego antes de modificar estado crítico.

No confundas el envío con la confirmación de que la lógica remota terminó. Cuando una acción requiera respuesta, diseña un mensaje de resultado explícito o sincroniza el estado autoritativo.

## Términos heredados de TNet [#términos-heredados-de-tnet]

Eco nació como fork de TNet 3 y conserva comentarios y mecanismos heredados. Nombres como `WaitForBounceBack` o `NoneSaved` no son contratos públicos que deban utilizarse directamente en Eco. No asumas que una receta de TNet puede trasladarse cambiando únicamente `RFC` por `RMR`.

## RMR frente a sincronización [#rmr-frente-a-sincronización]

| Necesidad                                   | Mecanismo                                   |
| ------------------------------------------- | ------------------------------------------- |
| Ejecutar una acción puntual                 | RMR                                         |
| Notificar un evento                         | RMR                                         |
| Mantener una propiedad sincronizada         | `Set` / sincronización                      |
| Conservar estado para participantes futuros | objetivos persistentes / estado persistente |
| Enviar a un jugador concreto                | RMR con destino `Jugador` o `playerID`      |

## Referencias [#referencias]

* [RMR](/docs/red/v1/comunicacion/rmr)
* [Destinatarios](/docs/red/v1/comunicacion/destinatarios)
* [Sincronización](/docs/red/v1/comunicacion/sincronizacion)
* [Eco NetCode](https://github.com/Nervelink/eco)
