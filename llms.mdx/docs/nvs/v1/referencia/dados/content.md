# Dados (/docs/nvs/v1/referencia/dados)



## FormulaDados [#formuladados]

Estructura serializable con campos públicos `cantidad`, `lados` y `bonus`.

```csharp
FormulaDados(int cantidad, int lados, int bonus = 0)
static bool Procesar(string expresion, out FormulaDados formula)
```

## Dados [#dados]

| API                                           | Función                                                          |
| --------------------------------------------- | ---------------------------------------------------------------- |
| `EstablecerSemilla(int semilla)`              | Sustituye el generador por uno con semilla fija.                 |
| `Tirar(in FormulaDados formula)`              | Resuelve una fórmula.                                            |
| `Tirar(int cantidad, int lados)`              | Tirada por cantidad y caras.                                     |
| `Tirar(int cantidad, int lados, int bonus)`   | Tirada con bonus.                                                |
| `Tirar(string expresion)`                     | Analiza y resuelve texto; devuelve 0 si no procesa la expresión. |
| `TirarConVentaja(in FormulaDados formula)`    | Devuelve la mayor de dos tiradas.                                |
| `TirarConDesventaja(in FormulaDados formula)` | Devuelve la menor de dos tiradas.                                |

Hay sobrecargas que almacenan resultados en `List<int>`, `Span<int>` o `int[]`.

## DadosDnD [#dadosdnd]

`DadosDnD.Reglas` es un enum `[Flags]` con `Explosivo`, `ReintentoMinimo`, `DescartarMenor` y `CriticoNatural`.

`DadosDnD.Config.PorDefecto` habilita explosiones encadenadas, limita explosiones totales a 64, usa reintento único con mínimo 1, no descarta dados y limita críticos naturales a D20.

`DadosDnD.Tirar(in FormulaDados, Reglas, Config config = default)` devuelve `DadosDnD.Resultado`.
