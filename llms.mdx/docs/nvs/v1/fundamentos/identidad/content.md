# Identidad global (/docs/nvs/v1/fundamentos/identidad)



`IDGlobal` es un `MonoBehaviour` abstracto que proporciona identidad persistente a los componentes que heredan de él.

## ID frente a UUID [#id-frente-a-uuid]

| Miembro      | Significado                                       |
| ------------ | ------------------------------------------------- |
| `ID`         | Devuelve el campo entero privado `_id`.           |
| `UUID`       | Devuelve el GUID persistente en memoria.          |
| `UUIDString` | Devuelve la representación serializada del GUID.  |
| `TieneUUID`  | Indica si existe una cadena UUID.                 |
| `UUIDValido` | Comprueba si la cadena puede convertirse en Guid. |

El UUID se guarda como texto en formato `N` (32 caracteres hexadecimales sin separadores). Si falta o no es válido, se genera uno nuevo.

<Callout title="Limitación actual de ID" type="warn">
  El campo `_id` no tiene asignación en la implementación actual de `IDGlobal.cs`. Por tanto, `ID` devuelve el valor por defecto (0) salvo que el código cambie; no lo trates como identificador lógico configurable.
</Callout>

## Duplicación en el Editor [#duplicación-en-el-editor]

En Editor, `GlobalObjectId` se utiliza para detectar si un componente heredó el UUID de otro objeto al duplicarse. Si cambia la identidad de Editor registrada, se genera un UUID nuevo y se marca el componente como modificado.

## API [#api]

```csharp
public Guid ObtenerUUID();
public string ObtenerID();
public static Guid CrearUUID();
public void RegenerarUUID();
```

Regenerar un UUID rompe deliberadamente cualquier referencia externa que dependa del anterior. Hazlo sólo desde un flujo de reparación o una acción consciente.
