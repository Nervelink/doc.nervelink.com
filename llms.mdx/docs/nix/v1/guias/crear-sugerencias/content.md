# Crear sugerencias (/docs/nix/v1/guias/crear-sugerencias)



# Crear sugerencias [#crear-sugerencias]

Las sugerencias ayudan a descubrir valores posibles mientras se escribe. No sustituyen la validación del analizador.

## Sugerencias literales [#sugerencias-literales]

Usa `[Sugerencia]` en el parámetro para proporcionar valores candidatos. El atributo pertenece al espacio de nombres `Nvl`.

```csharp
using Nvl;

public static class ComandosModo
{
    [Nix("modo")]
    private static void Modo(
        [Sugerencia("facil", "normal", "dificil")] string valor)
    {
    }
}
```

## Proveedor contextual [#proveedor-contextual]

Implementa `ISugerencia` y asocia la clase con un tipo de token mediante `[SugeridorPara]`.

```csharp
using System;
using System.Collections.Generic;
using Nvl;
using Nvl.Nix;

[SugeridorPara(typeof(string))]
public sealed class SugerenciasMapa : ISugerencia
{
    private static readonly string[] Mapas =
        { "Bosque", "Desierto", "Ruinas" };

    public IReadOnlyList<string> ObtenerSugerencias(
        string parcial,
        Type tipoEsperado = null)
    {
        return Array.FindAll(Mapas, mapa =>
            mapa.StartsWith(parcial, StringComparison.OrdinalIgnoreCase));
    }
}
```

En este ejemplo, `SugeridorPara` se importa desde `Nvl` e `ISugerencia` desde `Nvl.Nix`.

## Registro [#registro]

`RegistroSugerencia` descubre clases concretas que implementan `ISugerencia` y tienen `[SugeridorPara]`. Para instanciar una implementación normal, exige un constructor público sin parámetros. Algunos proveedores internos, como los de nombres de comando y objetivos, se crean mediante constructores específicos.

El registro mantiene un proveedor por tipo de token. Evita declarar varias clases para el mismo `TipoToken`: al registrarlas, una asignación posterior reemplaza la anterior.

## Separación de responsabilidades [#separación-de-responsabilidades]

* `ITokenAnalisis` reconoce y convierte valores.
* `ISugerencia` propone candidatos.
* `[Sugerencia]` declara valores o un proveedor para un parámetro.
* `[SugeridorPara]` asocia un proveedor con un tipo de token.

Un candidato sugerido aún debe ser aceptado por el analizador del parámetro.
