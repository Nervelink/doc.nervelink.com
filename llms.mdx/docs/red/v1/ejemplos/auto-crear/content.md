# AutoCrear (/docs/red/v1/ejemplos/auto-crear)



# AutoCrear [#autocrear]

`AutoCrear` es un `MonoBehaviour` de conveniencia incluido en Eco. Espera a que el cliente esté dentro del canal indicado y crea después un prefab de red en la posición y rotación de su GameObject.

No es una API general para todos los proyectos: es un componente concreto que puedes añadir al objeto que debe disparar la creación.

## Configuración [#configuración]

| Campo         | Función                                                                                                 |
| ------------- | ------------------------------------------------------------------------------------------------------- |
| `idCanal`     | Canal de destino. El valor 0 usa el último canal registrado y no se recomienda en proyectos multicanal. |
| `prefab`      | Ruta del prefab que Eco debe resolver.                                                                  |
| `persistente` | Indica si el objeto debe conservarse cuando quien lo creó abandona la sesión.                           |

El prefab debe estar disponible en `Resources` o en `Eco.I.objetos`.

## Ciclo de vida real [#ciclo-de-vida-real]

```text
Start()
  ↓
Resolver idCanal si vale 0
  ↓
Esperar mientras exista unión pendiente
  ↓
Comprobar que el cliente esté en el canal
  ↓
Eco.Instanciar (helper interno)
  ↓
Destroy(gameObject)
```

El componente incluido invoca el helper interno `Eco.Instanciar` desde el mismo ensamblado. Para código de gameplay propio, utiliza el wrapper público `Componente.Instantiate`, que obtiene automáticamente el canal desde su `Objeto` asociado.

## Crear una RCR personalizada [#crear-una-rcr-personalizada]

El método de creación incluido es:

```csharp
using UnityEngine;
using Nvl;
using Nvl.Interno;

[RCR]
private static GameObject CrearEnPosicion(
    GameObject prefab,
    Vector3 posicion,
    Quaternion rotacion)
{
    return prefab.Instantiate(posicion, rotacion);
}
```

El prefab se recibe como primer parámetro. La extensión `Instantiate` pertenece a las utilidades de Unity integradas en Eco y crea la instancia local que Eco registra en cada participante.

## Uso en gameplay propio [#uso-en-gameplay-propio]

Si estás implementando un generador, crea un componente derivado de `Componente` y llama a su método `Instantiate`:

```csharp
public sealed class Generador : Componente
{
    public void Crear(Vector3 posicion)
    {
        Instantiate("CrearUnidad", "Unidades/Guerrero", false, posicion);
    }

    [RCR]
    private static GameObject CrearUnidad(GameObject prefab, Vector3 posicion)
    {
        return prefab.Instantiate(posicion, Quaternion.identity);
    }
}
```

## Limitación multicanal [#limitación-multicanal]

No uses el valor predeterminado `idCanal = 0` cuando el jugador pueda estar en varios canales. Establece un ID de canal explícito para evitar que la creación se dirija al último canal utilizado.

## Código fuente [#código-fuente]

* [AutoCrear.cs](https://github.com/Nervelink/eco/blob/main/src/Assets/NerveLink/Red/Cliente/AutoCrear.cs)
* [Componente.cs](https://github.com/Nervelink/eco/blob/main/src/Assets/NerveLink/Red/Cliente/Componente.cs)
* [RCR](/docs/red/v1/comunicacion/rcr)
