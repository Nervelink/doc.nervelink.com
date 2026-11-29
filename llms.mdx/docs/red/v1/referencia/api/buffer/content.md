# Buffer (/docs/red/v1/referencia/api/buffer)



# Buffer [#buffer]

`Buffer` es un contenedor binario que combina un `MemoryStream`, un `BinaryWriter` y un `BinaryReader`. Eco lo utiliza para construir y leer mensajes de red.

Namespace: `Nvl.Red`.

<Callout title="No se instancia con new" type="info">
  El constructor de `Buffer` es privado. Para obtener una instancia utiliza `Buffer.Create()`. No intentes crearla mediante `new Buffer()`.
</Callout>

## Ciclo de escritura y lectura [#ciclo-de-escritura-y-lectura]

```csharp
using System.IO;
using Nvl.Red;

Buffer buffer = Buffer.Create();

BinaryWriter writer = buffer.BeginWriting();
writer.Write(42);
writer.Write("Arena");
buffer.EndWriting();

BinaryReader reader = buffer.BeginReading();
int id = reader.ReadInt32();
string nombre = reader.ReadString();

buffer.Recycle();
```

El escritor y el lector son los de .NET. Las extensiones de serialización de Eco añaden soporte para tipos de Unity y estructuras propias.

## Propiedades principales [#propiedades-principales]

| Miembro     | Significado                                           |
| ----------- | ----------------------------------------------------- |
| `isWriting` | Indica si el buffer está en modo escritura.           |
| `writer`    | `BinaryWriter`, sólo mientras está en modo escritura. |
| `size`      | Tamaño útil según la posición y el modo actual.       |
| `position`  | Posición del stream.                                  |
| `stream`    | `MemoryStream` subyacente.                            |
| `buffer`    | Array de bytes del stream.                            |

## Métodos de ciclo de vida [#métodos-de-ciclo-de-vida]

| Método                              | Función                                                              |
| ----------------------------------- | -------------------------------------------------------------------- |
| `Buffer.Create()`                   | Obtiene una instancia.                                               |
| `BeginWriting(bool append = false)` | Inicia o reinicia la escritura.                                      |
| `EndWriting()`                      | Finaliza la escritura y devuelve el tamaño.                          |
| `BeginReading()`                    | Cambia a modo lectura.                                               |
| `BeginReading(int startOffset)`     | Inicia lectura desde una posición.                                   |
| `Clear()`                           | Limpia el contenido y devuelve el buffer a modo escritura.           |
| `Recycle()`                         | Devuelve la instancia al mecanismo de reciclado, si está habilitado. |

## Escritura de paquetes [#escritura-de-paquetes]

`BeginPacket` y `EndPacket` reservan y actualizan la cabecera de tamaño del paquete:

```csharp
Buffer buffer = Buffer.Create();
BinaryWriter writer = buffer.BeginPacket((byte)Paquete.RequestPing);

// Escribir el contenido en el orden establecido por el protocolo.
writer.Write(identificador);

buffer.EndPacket();
```

Este patrón es de infraestructura. En gameplay no construyas manualmente paquetes cuando una API de Eco ya realiza la operación.

## Serialización de tipos de Unity [#serialización-de-tipos-de-unity]

Las extensiones de `Serializacion` amplían `BinaryWriter` y `BinaryReader`:

```csharp
writer.Write(posicion);
Vector3 posicionLeida = reader.ReadVector3();
```

Para estructuras adicionales consulta [Serialización](/docs/red/v1/referencia/api/serializacion). El tipo y orden deben coincidir entre escritor y lector.

## Reciclado y propiedad [#reciclado-y-propiedad]

El código utiliza `Buffer.Create()` y `Recycle()` como puntos de vida útil. El reciclado automático está condicionado por el símbolo `RECYCLE_BUFFERS`, que aparece deshabilitado por defecto en el archivo actual.

No reutilices ni recicles un buffer mientras otro consumidor todavía dependa de sus bytes, writer o reader.

## Buffer frente a otros tipos [#buffer-frente-a-otros-tipos]

| Tipo            | Responsabilidad                                   |
| --------------- | ------------------------------------------------- |
| `Paquete`       | Identifica el mensaje del protocolo.              |
| `Buffer`        | Almacena bytes y posiciones de lectura/escritura. |
| `Nodo`          | Representa datos jerárquicos.                     |
| `Serializacion` | Convierte valores entre tipos y representaciones. |
| `Datagrama`     | Unidad asociada al transporte UDP.                |

## Código fuente [#código-fuente]

* [Buffer.cs](https://github.com/Nervelink/eco/blob/main/src/Assets/NerveLink/Red/Comun/Buffer.cs)
* [Serializacion.cs](https://github.com/Nervelink/eco/blob/main/src/Assets/NerveLink/Red/Comun/Serializacion.cs)
