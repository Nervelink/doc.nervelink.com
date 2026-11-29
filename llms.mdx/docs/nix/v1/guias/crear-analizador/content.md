# Crear un analizador (/docs/nix/v1/guias/crear-analizador)



# Crear un analizador [#crear-un-analizador]

Implementa ITokenAnalisis para que Nix pueda reconocer y convertir un tipo de argumento propio.

## Contrato [#contrato]

```csharp
public interface ITokenAnalisis
{
    Type Tipo { get; }
    EstadoToken AnalizarEstadoToken(string original, Type tipoEsperado = null);
    object ConvertirValor(string original, Type tipoEsperado = null);
}
```

## Implementación de ejemplo [#implementación-de-ejemplo]

El siguiente ejemplo muestra la forma del contrato. Adapta la validación y la conversión a la estructura real de tu tipo.

```csharp
using System;
using Nvl.Nix;

public readonly struct DatoRango
{
    public readonly int Valor;
    public DatoRango(int valor) => Valor = valor;
}

public sealed class ConvertirDatoRango : ITokenAnalisis
{
    public Type Tipo => typeof(DatoRango);

    public EstadoToken AnalizarEstadoToken(string original, Type tipoEsperado = null)
    {
        if (int.TryParse(original, out _)) return EstadoToken.Completo;
        if (original.Length == 0) return EstadoToken.Parcial;
        return EstadoToken.Fallido;
    }

    public object ConvertirValor(string original, Type tipoEsperado = null)
    {
        if (!int.TryParse(original, out int valor))
            throw new FormatException($"Valor de rango inválido: {original}");
        return new DatoRango(valor);
    }
}
```

## Registrar una fábrica [#registrar-una-fábrica]

RegistroAnalisis registra fábricas por tipo de analizador, no por el tipo de dato que convierte:

```csharp
RegistroAnalisis.Registrar<ConvertirDatoRango>(() => new ConvertirDatoRango());
```

El constructor de Terminal crea los analizadores mediante RegistroAnalisis.CrearAnalizadores(). Registra la fábrica antes de construir las terminales que deban utilizarla.

## Estados y pruebas [#estados-y-pruebas]

Prueba al menos un valor completo, un prefijo parcial, una entrada inválida, la conversión final y la interacción con el tipo esperado. No dupliques analizadores existentes.
