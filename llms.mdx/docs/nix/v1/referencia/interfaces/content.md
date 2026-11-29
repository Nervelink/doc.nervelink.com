# Interfaces (/docs/nix/v1/referencia/interfaces)



# Interfaces [#interfaces]

## ITokenAnalisis [#itokenanalisis]

Contrato de los analizadores que reconocen y convierten tokens tipados.

```csharp
public interface ITokenAnalisis
{
    Type Tipo { get; }
    EstadoToken AnalizarEstadoToken(string original, Type tipoEsperado = null);
    object ConvertirValor(string original, Type tipoEsperado = null);
}
```

* Tipo identifica el tipo de dato que procesa el analizador.
* AnalizarEstadoToken determina si la entrada está completa, parcial o es inválida.
* ConvertirValor produce el valor final del tipo esperado.

## ISugerencia [#isugerencia]

```csharp
public interface ISugerencia
{
    IReadOnlyList<string> ObtenerSugerencias(
        string parcial,
        Type tipoEsperado = null);
}
```

Ofrece candidatos según el texto parcial y el tipo esperado. La sugerencia no reemplaza la conversión ni la validación del analizador.

## IEtiquetaAyuda [#ietiquetaayuda]

Permite que un analizador proporcione una etiqueta/formato legible para mostrar la sintaxis esperada de un argumento.

## IAnalizadorRecursivo [#ianalizadorrecursivo]

Permite que un analizador exponga sub-tokens cuando el valor contiene subelementos, como comandos delimitados u otras estructuras compuestas.

<Callout title="Consulta el contrato actual" type="info">
  Esta página resume las responsabilidades. Antes de implementar una clase, consulta su firma exacta en el código de Nix y las implementaciones existentes.
</Callout>
