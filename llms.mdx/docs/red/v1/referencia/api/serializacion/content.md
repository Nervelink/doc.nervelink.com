# Serialización (/docs/red/v1/referencia/api/serializacion)



# Serialización [#serialización]

`Serializacion` contiene los conversores y extensiones que permiten representar tipos de C# en datos que Eco puede enviar o guardar.

Namespace: `Nvl.Red`.

Hay dos caminos principales:

```text
                Serialización
                 /         \
                /           \
           Binaria          Nodo
              │                │
        RFC / Paquetes    Persistencia / datos
```

## Serialización binaria [#serialización-binaria]

`IBinarySerializable` permite controlar cómo una clase se escribe en un `BinaryWriter` y se reconstruye desde un `BinaryReader`.

```csharp
using System.IO;
using UnityEngine;
using Nvl.Red;

public class EstadoUnidad : IBinarySerializable
{
    public int vida;
    public Vector3 posicion;

    public void Serialize(BinaryWriter writer)
    {
        writer.Write(vida);
        writer.Write(posicion);
    }

    public void Deserialize(BinaryReader reader)
    {
        vida = reader.ReadInt32();
        posicion = reader.ReadVector3();
    }
}
```

Eco proporciona extensiones de `BinaryWriter` y `BinaryReader` para tipos de Unity. Por ejemplo, el escritor dispone de `Write(Vector3)` y el lector de `ReadVector3()`.

## Serialización con Nodo [#serialización-con-nodo]

`IDataNodeSerializable` está orientado a representaciones jerárquicas:

```csharp
using Nvl.Red;

public class DatosUnidad : IDataNodeSerializable
{
    public int vida;

    public void Serialize(Nodo node)
    {
        node.SetChild("Vida", vida);
    }

    public void Deserialize(Nodo node)
    {
        vida = node.GetHierarchy<int>("Vida", 0);
    }
}
```

Se utiliza cuando los datos deben ser inspeccionables, versionables o persistirse en una estructura jerárquica.

## Conversión de tipos [#conversión-de-tipos]

`Serializacion` ofrece varias operaciones:

| API                                                  | Función                                              |
| ---------------------------------------------------- | ---------------------------------------------------- |
| `Convert<T>(object value)`                           | Convierte al tipo solicitado.                        |
| `Convert<T>(object value, T defaultValue)`           | Convierte y utiliza un valor predeterminado.         |
| `ConvertObject(object value, Type desiredType, ...)` | Conversión basada en un tipo en tiempo de ejecución. |
| `Cast<T>(object value)`                              | Conversión mediante el mecanismo de CastValue.       |
| `CastValue(object value, Type desiredType)`          | Conversión a un tipo indicado.                       |

Ejemplo:

```csharp
int vida = Serializacion.Convert(valor, 100);
```

Estas operaciones también se utilizan internamente por `Nodo.Get<T>()`, `Nodo.GetHierarchy<T>()` y el mecanismo de conversión de parámetros.

## Tipos y nombres [#tipos-y-nombres]

`TypeToName` y `NameToType` traducen tipos a una representación textual y viceversa:

```csharp
string nombre = Serializacion.TypeToName(typeof(Vector3));
Type tipo = Serializacion.NameToType(nombre);
```

También existen métodos de lectura y escritura para bytes, nodos, matrices, colores, vectores, quaternions y otros tipos conocidos.

## Compatibilidad de versiones [#compatibilidad-de-versiones]

Cuando un dato persistente pueda sobrevivir a actualizaciones del juego, evita depender de detalles frágiles de tipos internos. Prefiere estructuras de `Nodo` con rutas estables y valores versionables.

<Callout title="Datos persistentes" type="info">
  La serialización forma parte del contrato de los datos. Cambiar un nombre, tipo o estructura puede hacer incompatibles partidas o mensajes existentes.
</Callout>

## Cuándo crear un serializer propio [#cuándo-crear-un-serializer-propio]

Implementa serialización propia cuando el objeto se transmite con mucha frecuencia, contiene datos que pueden compactarse, necesita controlar compatibilidad entre versiones o requiere evitar reflexión en una ruta crítica.

## Referencias [#referencias]

* [Nodo](/docs/red/v1/referencia/api/nodo)
* [Buffer](/docs/red/v1/referencia/api/buffer)
* [Serializacion.cs](https://github.com/Nervelink/eco/blob/main/src/Assets/NerveLink/Red/Comun/Serializacion.cs)
