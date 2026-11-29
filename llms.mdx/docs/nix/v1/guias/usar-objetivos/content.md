# Usar objetivos (/docs/nix/v1/guias/usar-objetivos)



# Usar objetivos [#usar-objetivos]

Los comandos de instancia se ejecutan sobre componentes MonoBehaviour encontrados en la escena.

## Declarar el método [#declarar-el-método]

```csharp
using Nvl;
using UnityEngine;

public sealed class ControlEnemigo : MonoBehaviour
{
    [Nix("curar")]
    [NixObjetivo]
    private void Curar(int cantidad)
    {
        // Curar este enemigo
    }
}
```

## Seleccionar un objetivo [#seleccionar-un-objetivo]

Especifica primero el objetivo y después los argumentos del método:

```text
curar @EnemigoOrco 25
curar @todos 10
```

La comparación se realiza por nombre del GameObject. Si varios objetos comparten el mismo nombre, todos los coincidentes pueden recibir la invocación.

## Sin NixObjetivo [#sin-nixobjetivo]

Si omites \[NixObjetivo], el ejecutor invoca el método en todas las instancias encontradas del tipo. No asumas que se elige una instancia automáticamente.

## Límites [#límites]

* El selector utiliza el nombre del GameObject, no un ID ni una ruta jerárquica.
* @todos significa todas las instancias del tipo registrado para ese comando.
* Un tipo abstracto no se registra como tipo de instancia.
* El registro mantiene una caché de instancias y puede invalidarse con InvalidarInstanciaCache(Type).
