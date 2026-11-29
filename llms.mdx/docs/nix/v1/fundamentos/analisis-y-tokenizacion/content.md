# Análisis y tokenización (/docs/nix/v1/fundamentos/analisis-y-tokenizacion)



# Análisis y tokenización [#análisis-y-tokenización]

AnalisisComando interpreta el nombre y compara los argumentos con las firmas registradas. Tokenizador delega cada valor a un analizador compatible con el tipo esperado.

## Estados de análisis [#estados-de-análisis]

Los analizadores reconocen valores completos, prefijos parciales o entradas inválidas. Estos estados permiten mostrar feedback mientras el usuario escribe y diferenciar un comando desconocido de argumentos incorrectos.

| Estado   | Significado                                              |
| -------- | -------------------------------------------------------- |
| Completo | El texto representa un valor válido del tipo esperado.   |
| Parcial  | El texto puede completarse hasta formar un valor válido. |
| Fallido  | El texto no puede convertirse en el valor esperado.      |

## Tipos con analizadores [#tipos-con-analizadores]

La implementación incluye analizadores para booleanos, caracteres, cadenas, números, enumeraciones, Color, Quaternion, Rect, vectores y listas, además de tipos internos de Nix.

## Formatos [#formatos]

<Tabs items="['Vectores', 'Color', 'Listas', 'Texto y booleanos']">
  <Tab value="Vectores">
    Los vectores utilizan tuplas cuyos componentes se interpretan según el tipo esperado: (10, 4, 2) o (0.25, 0.5).
  </Tab>

  <Tab value="Color">
    Admite nombres de color, hexadecimal y tuplas de canales: rojo, #FF8800, (1, 0.5, 0, 1).
  </Tab>

  <Tab value="Listas">
    Las listas usan corchetes. El tipo de cada elemento deriva del tipo esperado por el parámetro: [1, 2, 3].
  </Tab>

  <Tab value="Texto y booleanos">
    Las cadenas con espacios se escriben entre comillas. El conversor booleano actual reconoce si y no.
  </Tab>
</Tabs>

No supongas que todos los tipos .NET o Unity son analizables. Comprueba el analizador concreto y el tipo esperado.

## Extender el parser [#extender-el-parser]

Implementa ITokenAnalisis para declarar el tipo, analizar el estado del texto y convertirlo al valor final. Registra una fábrica en RegistroAnalisis cuando el analizador necesite una construcción específica.

Las sugerencias se implementan aparte mediante ISugerencia y \[SugeridorPara]. Un proveedor de sugerencias no sustituye la validación del analizador.

## Discrepancias conocidas [#discrepancias-conocidas]

<Accordions>
  <Accordion title="Booleanos: implementación frente a tests">
    ConvertirBool implementa si/no y sus prefijos parciales. Algunos tests esperan true/false. No documentes estos últimos como soportados hasta que código y tests estén reconciliados.
  </Accordion>

  <Accordion title="Comandos delimitados: apertura y cierre">
    ConvertirComandoDelimitado implementa <comando>: apertura con < y cierre con >. BoundCommandParserTests.cs espera el orden opuesto. La etiqueta de ayuda también indica <comando arg>.
  </Accordion>
</Accordions>
