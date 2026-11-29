# Log y SesionLog (/docs/nvs/v1/referencia/log)



## Tipos [#tipos]

* `CanalLog(string nombre, bool activo = true)`: canal activable.
* `TipoLog`: Cardinal, Ordinal, Info, Ok, Advertencia, Error y Debug.
* `Log.NivelMinimo`: severidad mínima global.

## Métodos de Log [#métodos-de-log]

La clase estática expone métodos con canal explícito y sobrecargas que usan el canal General:

```csharp
Log.Debug(canal, mensaje, contexto);
Log.Info(canal, mensaje, contexto);
Log.Ok(canal, mensaje, contexto);
Log.Advertencia(canal, mensaje, contexto);
Log.Error(canal, mensaje, contexto);
```

También dispone de `Asercion`, `AsercionNulo`, `Separador`, `Cronometro` y `PausarEditor`. Consulta la firma exacta en `Log.cs`.

Los métodos `Cardinal` y `Ordinal` se condicionan a Editor y Development Build. No asumas que todos los métodos tienen el mismo atributo `Conditional`.

## SesionLog [#sesionlog]

| Miembro                                         | Descripción                           |
| ----------------------------------------------- | ------------------------------------- |
| `EstaActivo`                                    | Indica si la sesión está escribiendo. |
| `RutaActual`                                    | Archivo de la sesión actual.          |
| `RutaCarpeta`                                   | Carpeta efectiva de registros.        |
| `RutaMaestro`                                   | Historial acumulativo.                |
| `CerrarSesion(string motivo = "Cierre manual")` | Finaliza y cierra los escritores.     |
| `ObtenerBuffer()`                               | Devuelve el buffer en memoria.        |

La carpeta efectiva se calcula en `RutaCarpeta`; no se debe inferir a partir del comentario XML de la clase.
