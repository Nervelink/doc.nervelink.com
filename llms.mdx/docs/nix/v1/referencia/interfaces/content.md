# Interfaces (/docs/nix/v1/referencia/interfaces)



# Interfaces [#interfaces]

## ITokenAnalisis [#itokenanalisis]

Contrato de los analizadores que reconocen y convierten tokens tipados. Declara el tipo y determina el estado del texto antes de producir el valor C#.

## ISugerencia [#isugerencia]

Contrato de los proveedores que ofrecen candidatos para una entrada. Se registra mediante SugeridorPara.

## IEtiquetaAyuda [#ietiquetaayuda]

Permite que un analizador proporcione una etiqueta/formato legible para la ayuda de argumentos.

## IAnalizadorRecursivo [#ianalizadorrecursivo]

Permite que un analizador exponga tokens internos cuando el valor contiene subelementos, como estructuras o listas.

<Callout title="Consulta el contrato actual" type="info">
  Esta página resume la responsabilidad de cada interfaz. Antes de implementar una clase, consulta su firma exacta en el código de Nix y las implementaciones existentes.
</Callout>
