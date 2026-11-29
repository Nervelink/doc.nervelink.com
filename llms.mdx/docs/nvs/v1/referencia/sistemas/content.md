# Sistemas (/docs/nvs/v1/referencia/sistemas)



## ISistema [#isistema]

Namespace: `Nvl`.

```csharp
public interface ISistema
{
    void Iniciar();
    void Apagar();
}
```

## SistemaAttribute [#sistemaattribute]

Namespace: `Nvl`.

```csharp
[Sistema(string nombre, int prioridad = 0, Type dependeDe = null)]
```

Propiedades:

* `Nombre`: nombre del GameObject que crea Cardinal.
* `Prioridad`: orden preferente; valor menor significa antes.
* `DependeDe`: tipo de sistema que debe haberse iniciado antes.

## Cardinal [#cardinal]

Namespace: `Nvl`. Componente singleton persistente.

| Miembro                                | Descripción                                |
| -------------------------------------- | ------------------------------------------ |
| `I`                                    | Instancia activa.                          |
| `Inicializado`                         | Indica si el arranque terminó sin errores. |
| `ErroresInicio`                        | Número de errores registrados al iniciar.  |
| `TiempoInicio`                         | Duración total del arranque en segundos.   |
| `ObtenerSistema<T>()`                  | Obtiene el sistema registrado por tipo.    |
| `ActivarCanal()` / `DesactivarCanal()` | Controlan el canal de Cardinal.            |

`ISistemaProveedor` pertenece al namespace `Nvl.Nucleo`, pero no forma parte del escaneo descrito arriba.
