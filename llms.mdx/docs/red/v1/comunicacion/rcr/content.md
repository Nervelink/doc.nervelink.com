# RCR (/docs/red/v1/comunicacion/rcr)



# RCR — Red Creación Remota [#rcr--red-creación-remota]

En Eco, el concepto histórico `RCC` (*Remote Creation Call*) de TNet se denomina **RCR — Red Creación Remota**.

```text
TNet                       Eco
────────────────────────────────────
RCC  Remote Creation Call  →  RCR  Red Creación Remota
```

RCR se utiliza para crear objetos que deben registrarse y existir en los participantes de un canal. Una RCR se asocia a un método marcado con `[RCR]`, que recibe el prefab y los parámetros necesarios para crear la instancia.

## Requisito: método RCR [#requisito-método-rcr]

El método de creación debe devolver un `GameObject`. El primer argumento es el prefab que Eco resuelve a partir de la ruta indicada; los argumentos siguientes son los datos que hayas enviado desde el componente.

```csharp
using UnityEngine;
using Nvl;
using Nvl.Red;

public sealed class GeneradorUnidades : Componente
{
    public void Crear(Vector3 posicion, Color color)
    {
        Instantiate("CrearUnidad", "Unidades/Guerrero", true, posicion, color);
    }

    [RCR]
    private static GameObject CrearUnidad(GameObject prefab, Vector3 posicion, Color color)
    {
        GameObject unidad = UnityEngine.Object.Instantiate(prefab, posicion, Quaternion.identity);
        Renderer renderer = unidad.GetComponentInChildren<Renderer>();
        if (renderer != null) renderer.material.color = color;
        return unidad;
    }
}
```

El método `Crear` llama a la sobrecarga pública `Componente.Instantiate(string funcName, string path, bool persistent, params object[] objs)`. El componente necesita un `Objeto` asociado para aportar el canal de destino.

## Sobrecarga por ID [#sobrecarga-por-id]

También puedes registrar una RCR con ID y utilizar la sobrecarga correspondiente:

```csharp
Instantiate(idRCR, "Unidades/Guerrero", true, posicion);
```

El ID debe coincidir con el atributo `[RCR(id)]` del método registrado. No reutilices el mismo ID para diferentes métodos dentro del contexto de un objeto.

## Qué hace Eco [#qué-hace-eco]

```text
Componente.Instantiate(...)
        ↓
Eco.Instanciar (helper interno)
        ↓
Resolver canal, prefab y RCR
        ↓
Enviar solicitud o ejecutar localmente
        ↓
Crear el GameObject
        ↓
Asignar identidad y registrar Objeto
        ↓
Distribuir la entidad a los participantes
```

El método interno `Eco.Instanciar` coordina el protocolo. No es la API pública recomendada para gameplay: utiliza las sobrecargas de `Componente.Instantiate`, que obtienen el canal del `Objeto` asociado.

## Prefabs [#prefabs]

El prefab debe estar disponible en `Resources` o en el array `Eco.I.objetos` configurado antes de solicitar la creación. La ruta pasada al componente es relativa al recurso que Eco debe localizar.

## Persistencia [#persistencia]

El argumento `persistent` determina si la creación se conserva en el estado del canal para futuros participantes. Persistencia no significa sincronización continua: define si la instancia puede reconstruirse más tarde.

## Relación con otros mecanismos [#relación-con-otros-mecanismos]

| Mecanismo    | Función                                                                                            |
| ------------ | -------------------------------------------------------------------------------------------------- |
| RCR          | Crear un objeto de red.                                                                            |
| RMR          | Ejecutar un método remoto en un objeto existente.                                                  |
| `Objeto.Set` | Sincronizar datos de un objeto.                                                                    |
| RCL          | Término de la nomenclatura de Eco para el concepto de creación local; no es una API independiente. |

## Errores habituales [#errores-habituales]

* Omitir el atributo `[RCR]` en el método de creación.
* No devolver el `GameObject` creado.
* No incluir el parámetro `GameObject prefab` al inicio de la firma.
* Usar una ruta que no existe en `Resources` ni en `Eco.I.objetos`.
* Invocar el helper interno de Eco en lugar del wrapper `Componente.Instantiate`.
* Crear objetos de gameplay mediante `UnityEngine.Object.Instantiate` sin pasar por el registro de Eco.

## Referencias [#referencias]

* [Instanciar y destruir objetos](/docs/red/v1/guias/instanciar-destruir)
* [Objetos](/docs/red/v1/modelo/objetos)
* [Componente](/docs/red/v1/referencia/api/componente)
* [Eco.cs — implementación interna](https://github.com/Nervelink/eco/blob/main/src/Assets/NerveLink/Red/Sistemas/Eco.cs)
