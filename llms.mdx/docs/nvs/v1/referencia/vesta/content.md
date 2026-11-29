# Vesta e ICache (/docs/nvs/v1/referencia/vesta)



Namespace: `Nvl`.

## Vesta [#vesta]

| Miembro                  | Firma                                           | Función                             |
| ------------------------ | ----------------------------------------------- | ----------------------------------- |
| `I`                      | `static Vesta`                                  | Instancia del sistema.              |
| `ModoDev`                | `static bool`                                   | Activa logs de desarrollo del pool. |
| `Obtener`                | `GameObject Obtener(GameObject go)`             | Obtiene una instancia.              |
| `Liberar`                | `void Liberar(GameObject go)`                   | Devuelve una instancia.             |
| `Precalentar`            | `void Precalentar(GameObject go, int cantidad)` | Prepara instancias inactivas.       |
| `Limpiar`                | `void Limpiar(GameObject go)`                   | Limpia el pool de un prefab.        |
| `LimpiarTodo`            | `void LimpiarTodo()`                            | Limpia todos los pools.             |
| `ObtenerCantidadActivas` | `int ObtenerCantidadActivas(GameObject go)`     | Cuenta instancias prestadas.        |
| `ObtenerCantidadCaches`  | `int ObtenerCantidadCaches()`                   | Cuenta pools creados.               |
| `Pertenece`              | `bool Pertenece(GameObject go)`                 | Comprueba pertenencia.              |

El atributo de registro es `[Sistema("Vesta", 775)]`.

## ICache [#icache]

```csharp
public interface ICache
{
    void AlObtenerDeCache();
    void AlLiberarACache();
}
```

Los callbacks se buscan en componentes del mismo GameObject. No se documenta como callback automático de los hijos.
