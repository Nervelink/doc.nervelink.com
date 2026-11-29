# Análisis y tokenización (/docs/nix/v1/fundamentos/analisis-y-tokenizacion)



# Análisis y tokenización [#análisis-y-tokenización]

AnalisisComando interpreta el nombre y compara los argumentos con las firmas registradas. Tokenizador delega cada valor a un analizador compatible con el tipo esperado.

## Estados de análisis [#estados-de-análisis]

Los analizadores reconocen valores completos, prefijos parciales o entradas inválidas. Estos estados permiten mostrar feedback mientras el usuario escribe y diferenciar un comando desconocido de argumentos incorrectos.

## Tipos con analizadores [#tipos-con-analizadores]

La implementación incluye analizadores para booleanos, caracteres, cadenas, números, enumeraciones, Color, Quaternion, Rect, vectores y listas, además de tipos internos de Nix. No significa que cualquier tipo .NET o Unity se convierta automáticamente.

## Formatos [#formatos]

* Vectores: tuplas como (x, y, z) o (x, y), según el tipo esperado.
* Color: nombres conocidos, hexadecimal #RRGGBB / #RRGGBBAA o tuplas RGB/RGBA.
* Listas: \[1, 2, 3], con tipo de elemento inferido desde la firma.
* Cadenas con espacios: entre comillas, por ejemplo "Hola mundo".

## Extender el parser [#extender-el-parser]

Implementa ITokenAnalisis para declarar el tipo, analizar el estado y convertir el valor. Registra una fábrica en RegistroAnalisis cuando el tipo no pueda construirse mediante el mecanismo predeterminado.

Las sugerencias se implementan aparte mediante ISugerencia y SugeridorPara. Un proveedor de sugerencias no sustituye la validación del analizador.

<Callout title="Discrepancias conocidas" type="warn">
  ConvertirBool acepta si/no, mientras algunos tests esperan true/false. El conversor de comandos delimitados implementa \< como apertura y > como cierre, mientras un test espera el orden inverso. Estos casos deben reconciliarse antes de presentarlos como sintaxis estable.
</Callout>
