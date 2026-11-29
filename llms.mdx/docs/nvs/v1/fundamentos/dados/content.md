# Datos y tiradas (/docs/nvs/v1/fundamentos/dados)



## FormulaDados [#formuladados]

`FormulaDados` representa una cantidad de dados, sus caras y un bonus fijo. El parser admite expresiones como:

| Expresión | Interpretación                               |
| --------- | -------------------------------------------- |
| `d20`     | Un dado de veinte caras.                     |
| `2d6+1`   | Dos dados de seis caras y bonus uno.         |
| `3d8-2`   | Tres dados de ocho caras y penalización dos. |
| `+3`      | Sólo bonus, sin dados.                       |

`Procesar` devuelve `false` si la expresión no es válida; no lanza excepciones para los casos de formato inválido contemplados por el parser.

## Dados [#dados]

`Dados` ofrece fórmulas predefinidas (D4, D6, D8, D10, D12, D20 y D100), tiradas por fórmula, cantidad/lados o texto, ventaja y desventaja. También admite recoger resultados en una lista reutilizable o en un buffer `Span<int>`.

`EstablecerSemilla` reemplaza el generador aleatorio por uno con semilla fija, útil para pruebas y simulaciones deterministas.

## DadosDnD [#dadosdnd]

La capa avanzada permite combinar reglas mediante flags:

* Dados explosivos.
* Reintento de resultados mínimos.
* Descartar los resultados más bajos.
* Detección de crítico/fallo natural.

La configuración controla el encadenamiento de explosiones, su límite, el reintento único o repetido, el umbral mínimo, el descarte y la restricción de críticos a D20.

<Callout title="Asignaciones" type="warn">
  La sobrecarga avanzada crea una nueva `List<int>` para los resultados. No la describas como una ruta sin GC. Para rutas de alta frecuencia, evalúa las sobrecargas de `Dados.Tirar` que aceptan buffers reutilizables.
</Callout>
