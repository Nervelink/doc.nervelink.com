# Crear un analizador (/docs/nix/v1/guias/crear-analizador)



# Crear un analizador [#crear-un-analizador]

Implementa `ITokenAnalisis` para que Nix pueda reconocer y convertir un tipo de argumento propio. El valor de `Tipo` debe identificar el tipo que recibirá el método de comando.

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

Este analizador convierte enteros comprendidos entre 0 y 100 en un tipo propio. El constructor recibe el rango, por lo que no tiene un constructor público sin parámetros.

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
    private readonly int _minimo;
    private readonly int _maximo;

    public ConvertirDatoRango(int minimo, int maximo)
    {
        _minimo = minimo;
        _maximo = maximo;
    }

    public Type Tipo => typeof(DatoRango);

    public EstadoToken AnalizarEstadoToken(
        string original,
        Type tipoEsperado = null)
    {
        if (string.IsNullOrEmpty(original)) return EstadoToken.Parcial;
        if (!int.TryParse(original, out int valor)) return EstadoToken.Fallido;

        return valor >= _minimo && valor <= _maximo
            ? EstadoToken.Completo
            : EstadoToken.Fallido;
    }

    public object ConvertirValor(
        string original,
        Type tipoEsperado = null)
    {
        if (!int.TryParse(original, out int valor) ||
            valor < _minimo || valor > _maximo)
        {
            throw new FormatException($"Valor de rango inválido: {original}");
        }

        return new DatoRango(valor);
    }
}
```

## Registrar una fábrica [#registrar-una-fábrica]

`RegistroAnalisis` es estático y registra fábricas por tipo de analizador, no por el tipo de dato que convierte. El registro es necesario en el ejemplo anterior porque `ConvertirDatoRango` necesita argumentos en su constructor.

```csharp
using Nvl.Nix;

// Ejecuta este registro antes de construir las instancias de Terminal.
RegistroAnalisis.Registrar<ConvertirDatoRango>(
    () => new ConvertirDatoRango(0, 100));
```

Al construir `Terminal`, `RegistroAnalisis.CrearAnalizadores()` busca las implementaciones concretas de `ITokenAnalisis` en los ensamblados cargados. Si una implementación tiene un constructor público sin parámetros, puede crearla automáticamente y no necesita una fábrica explícita. Registra una fábrica cuando necesite dependencias o configuración.

La lista de analizadores se crea al construir cada `Terminal`. Registrar una fábrica después no modifica los analizadores de terminales que ya existen.

## Estados y pruebas [#estados-y-pruebas]

Prueba al menos un valor completo dentro del rango, un texto parcial, un valor fuera del rango, una entrada no numérica y la conversión final. Comprueba también el uso del analizador desde un método de comando.
