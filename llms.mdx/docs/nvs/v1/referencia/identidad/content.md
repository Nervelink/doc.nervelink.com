# IDGlobal (/docs/nvs/v1/referencia/identidad)



Namespace: `Nvl`. Tipo abstracto: `IDGlobal : MonoBehaviour`.

| Miembro              | Tipo     | Descripción                                                     |
| -------------------- | -------- | --------------------------------------------------------------- |
| `ID`                 | `int`    | Campo lógico privado `_id`, sin asignación en el estado actual. |
| `UUID`               | `Guid`   | Identidad persistente en memoria.                               |
| `UUIDString`         | `string` | GUID serializado en formato N.                                  |
| `TieneUUID`          | `bool`   | Indica si existe cadena UUID.                                   |
| `UUIDValido`         | `bool`   | Valida el formato Guid.                                         |
| `CerrandoAplicacion` | `bool`   | Estado de cierre.                                               |

Métodos:

* `Guid ObtenerUUID()`
* `string ObtenerID()`
* `static Guid CrearUUID()`
* `void RegenerarUUID()`

El UUID se inicializa en `Awake` y se valida también en `OnValidate`. En Editor, `GlobalObjectId` ayuda a detectar copias duplicadas.

No utilices `ID` como identificador asignable hasta que la implementación incorpore una asignación explícita.
