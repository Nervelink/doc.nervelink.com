# RMR (/docs/red/v1/ejemplos/rfc)



# RMR — Red Método Remoto [#rmr--red-método-remoto]

Esta página conserva su ruta histórica `rfc` por compatibilidad con enlaces existentes. La API de Eco utiliza el término **RMR**, no RFC.

## Declarar el receptor [#declarar-el-receptor]

Un método remoto pertenece a un componente asociado a un `Objeto` y se marca con `[RMR]`:

```csharp
using UnityEngine;
using Nvl;
using Nvl.Red;

public sealed class Puerta : Componente
{
    [SerializeField] private Animator animator;

    public void SolicitarApertura()
    {
        if (ero == null || !Eco.EstaConectado || !ero.PuedeEnviar) return;
        ero.Enviar(nameof(Abrir), Objetivo.Otros);
    }

    [RMR]
    private void Abrir()
    {
        animator.SetBool("Abierta", true);
    }
}
```

El método receptor puede ser privado. Eco lo registra porque está marcado con el atributo RMR.

## Enviar parámetros [#enviar-parámetros]

```csharp
ero.Enviar(nameof(RecibirDaño), Objetivo.Otros, 25);
```

El método receptor debe declarar los mismos parámetros y tipos en el mismo orden:

```csharp
[RMR]
private void RecibirDaño(int cantidad)
{
    // Validar la operación antes de alterar el estado.
}
```

## Elegir destinatarios [#elegir-destinatarios]

```csharp
// Todos los jugadores, incluido el emisor.
ero.Enviar(nameof(MostrarEfecto), Objetivo.Todos);

// Todos excepto el emisor.
ero.Enviar(nameof(MostrarEfecto), Objetivo.Otros);

// Otros participantes y jugadores futuros.
ero.Enviar(nameof(EstadoActualizado), Objetivo.OtrosPersistente);
```

Para enviar a un jugador concreto, utiliza la sobrecarga con `Jugador` o `playerID`. Para enviar al propietario actual, utiliza `ero.ownerID`; no existe `Objetivo.Propietario`.

## RMR frente a estado [#rmr-frente-a-estado]

Una RMR representa una acción o evento:

```text
Atacar
Abrir
Mostrar efecto
Solicitar habilidad
```

El estado actual debe representarse como datos sincronizados:

```text
vida = 75
puertaAbierta = true
munición = 12
```

<Callout title="Diseña alrededor del resultado" type="info">
  Pregunta qué necesita conocer un jugador que entre cinco segundos después. Si necesita el resultado actual, utiliza estado persistente. Si sólo necesita saber qué acción acaba de ocurrir, normalmente utiliza una RMR.
</Callout>

## Autoridad [#autoridad]

El atributo RMR registra un método invocable a distancia; no valida por sí mismo la acción. Comprueba propietario, canal y reglas de juego dentro del flujo autoritativo.

## Fuentes [#fuentes]

* [RMR](/docs/red/v1/comunicacion/rmr)
* [Destinatarios](/docs/red/v1/comunicacion/destinatarios)
* [RMR.cs / atributos](https://github.com/Nervelink/eco/tree/main/src/Assets/NerveLink/Red)
