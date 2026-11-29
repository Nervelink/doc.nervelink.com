# RMR (/docs/red/v1/comunicacion/rmr)



# RMR — Red Método Remoto [#rmr--red-método-remoto]

En Eco, el concepto que en TNet se conoce como &#x2A;*RFC (Remote Function Call)** se refactorizó y renombró como &#x2A;*RMR (Red Método Remoto)**.

```text
TNet: RFC (Remote Function Call)
Eco:  RMR (Red Método Remoto)
```

## Declarar el método [#declarar-el-método]

Un método receptor debe pertenecer a un componente de la jerarquía del `Objeto` y estar marcado con `[RMR]`. El atributo está en el namespace `Nvl`.

```csharp
using Nvl;
using Nvl.Red;

public sealed class Unidad : Componente
{
    [RMR]
    private void RecibirDaño(int cantidad)
    {
        // Validar y aplicar la acción en el contexto correspondiente.
    }
}
```

Eco prepara una caché de métodos remotos al reconstruir la lista de métodos del objeto. Si se incorporan componentes o métodos después del registro, debe solicitarse la reconstrucción según el contrato de `Objeto`.

## Enviar una llamada [#enviar-una-llamada]

La API pública de envío se denomina `Enviar`, no `Send`:

```csharp
ero.Enviar(nameof(RecibirDaño), Objetivo.Otros, 25);
```

También existen sobrecargas para identificadores de RMR, objetivos enumerados, jugadores concretos e IDs de jugador.

## Identificación [#identificación]

Una RMR puede identificarse por nombre o mediante un ID de un byte entre 1 y 255. En general, usar el nombre facilita el diagnóstico; los IDs pueden reducir el tamaño de los mensajes frecuentes.

```csharp
[RMR(123)]
private void ActualizarEstado(int estado)
{
}
```

No reutilices el mismo ID para métodos diferentes dentro del mismo objeto.

## Cuándo utilizar RMR [#cuándo-utilizar-rmr]

RMR representa una acción o evento puntual: atacar, solicitar una habilidad, confirmar una operación o reproducir un evento. Para valores que deben permanecer sincronizados utiliza `Set` / sincronización de estado.

## RMR y autoridad [#rmr-y-autoridad]

El atributo registra un método como invocable de forma remota. No comprueba por sí solo si la acción es válida para el juego. Valida propietario, canal, permisos y parámetros dentro de la lógica autoritativa.

## Relación con otras operaciones [#relación-con-otras-operaciones]

| Operación Eco | Significado         | TNet  |
| ------------- | ------------------- | ----- |
| `RCR`         | Red Creación Remota | `RCC` |
| `RMR`         | Red Método Remoto   | `RFC` |
| `RCL`         | Red Creación Local  | `LCR` |

## Referencias [#referencias]

* [Enviar una acción](/docs/red/v1/guias/enviar-accion)
* [Destinatarios](/docs/red/v1/comunicacion/destinatarios)
* [Sincronización](/docs/red/v1/comunicacion/sincronizacion)
