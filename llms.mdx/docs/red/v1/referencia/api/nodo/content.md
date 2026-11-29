# Nodo (/docs/red/v1/referencia/api/nodo)



# Nodo [#nodo]

`Nodo` es la estructura jerárquica de datos que Eco utiliza para representar información estructurada sin depender de una clase concreta de gameplay. Cada nodo tiene un nombre, un valor opcional y una colección de nodos hijos.

Namespace: `Nvl.Red`.

```text
Nodo
├── Nombre
├── Valor
└── Hijos
    ├── Perfil
    │   ├── Nivel
    │   └── Clase
    └── Estado
        └── Vida
```

## Crear un nodo [#crear-un-nodo]

```csharp
using Nvl.Red;

var datos = new Nodo("Perfil");
datos.SetChild("Nivel", 25);
datos.SetChild("Clase", "Caballero");
```

Un nodo también puede guardar un valor directamente:

```csharp
var nivel = new Nodo("Nivel", 25);
int valor = nivel.Get<int>();
```

## Rutas jerárquicas [#rutas-jerárquicas]

```csharp
datos.SetHierarchy("Perfil/Nivel", 25);
datos.SetHierarchy("Perfil/Clase", "Caballero");

int nivelActual = datos.GetHierarchy<int>("Perfil/Nivel", 1);
```

La ruta permite navegar por niveles de nodos sin buscar manualmente cada hijo.

## Añadir y actualizar hijos [#añadir-y-actualizar-hijos]

| Método                                                              | Función                                  |
| ------------------------------------------------------------------- | ---------------------------------------- |
| `AddChild(string name, object value)`                               | Añade un hijo.                           |
| `AddMissingChild(string name, object value = null)`                 | Añade sólo si todavía no existe.         |
| `SetChild(string name, object value)`                               | Añade o actualiza el hijo.               |
| `UpdateChild(string name, object value, bool addIfMissing = false)` | Actualiza y opcionalmente crea si falta. |
| `ReplaceChild(Nodo child)`                                          | Reemplaza el hijo con el mismo nombre.   |
| `FindChild(string name, string path = null)`                        | Busca un hijo.                           |
| `GetHierarchy(string path)`                                         | Obtiene el nodo de una ruta.             |
| `RemoveHierarchy(string path)`                                      | Elimina una ruta.                        |

## Caché de búsquedas [#caché-de-búsquedas]

Las búsquedas de hijos pueden utilizar una caché interna cuando el nodo contiene muchos hijos. Si modificas directamente la colección `children`, invalida esa caché:

```csharp
datos.MarkChildrenAsChanged();
```

Normalmente no necesitas hacerlo si utilizas `AddChild`, `SetChild` o los métodos de alto nivel, porque éstos actualizan la caché.

## Serialización [#serialización]

`Nodo` puede serializarse como texto, binario o comprimido:

```csharp
byte[] datosBinarios = datos.ToArray(Nodo.SaveType.Binary);
Nodo restaurado = Nodo.Read(datosBinarios);
```

También puede escribirse o leerse desde rutas de archivo mediante los métodos `Write` y `Read`.

## Serialización de clases propias [#serialización-de-clases-propias]

`IDataNodeSerializable` permite controlar cómo se representa una clase:

```csharp
using Nvl.Red;

public class DatosUnidad : IDataNodeSerializable
{
    public int nivel;
    public string clase;

    public void Serialize(Nodo node)
    {
        node.SetChild("Nivel", nivel);
        node.SetChild("Clase", clase);
    }

    public void Deserialize(Nodo node)
    {
        nivel = node.GetHierarchy<int>("Nivel", 1);
        clase = node.GetHierarchy<string>("Clase", "Desconocida");
    }
}
```

## Cuándo utilizarlo [#cuándo-utilizarlo]

`Nodo` es apropiado para datos persistentes, configuración de canales, datos de jugadores, estado de objetos y estructuras complejas que deban serializarse.

## Código fuente [#código-fuente]

* [Nodo.cs](https://github.com/Nervelink/eco/blob/main/src/Assets/NerveLink/Red/Comun/Nodo.cs)
* [Serialización](/docs/red/v1/referencia/api/serializacion)
