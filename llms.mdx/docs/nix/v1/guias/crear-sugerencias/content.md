# Crear sugerencias (/docs/nix/v1/guias/crear-sugerencias)



# Crear sugerencias [#crear-sugerencias]

Las sugerencias ayudan a descubrir valores posibles mientras se escribe. No sustituyen la validación del analizador.

## Sugerencias literales [#sugerencias-literales]

Usa \[Sugerencia] en el parámetro para proporcionar valores candidatos:

```csharp
[Nix("modo")]
private static void Modo(
    [Sugerencia("facil", "normal", "dificil")] string valor)
{
}
```

## Proveedor contextual [#proveedor-contextual]

Implementa ISugerencia y asocia el proveedor a un tipo de token mediante \[SugeridorPara].

```csharp
using System;
using System.Collections.Generic;
using Nvl;

[SugeridorPara(typeof(string))]
public sealed class SugerenciasMapa : ISugerencia
{
    private static readonly string[] Mapas = { "Bosque", "Desierto", "Ruinas" };

    public IReadOnlyList<string> ObtenerSugerencias(string parcial, Type tipoEsperado = null)
    {
        return Array.FindAll(Mapas, mapa =>
            mapa.StartsWith(parcial, StringComparison.OrdinalIgnoreCase));
    }
}
```

## Registro [#registro]

RegistroSugerencia descubre clases concretas que implementan ISugerencia y tienen \[SugeridorPara]. Las implementaciones genéricas necesitan un constructor sin parámetros; los tipos internos especiales pueden crearse mediante sus constructores específicos.

## Separación de responsabilidades [#separación-de-responsabilidades]

* ITokenAnalisis reconoce y convierte valores.
* ISugerencia propone candidatos.
* \[Sugerencia] declara valores o un proveedor para un parámetro.
* \[SugeridorPara] asocia el proveedor a un tipo.

Un candidato sugerido aún debe ser aceptado por el analizador del parámetro.
