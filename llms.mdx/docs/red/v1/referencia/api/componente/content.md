# Componente (/docs/red/v1/referencia/api/componente)



# Componente [#componente]

`Componente` es la clase base para comportamientos de Unity que necesitan identidad de red, estado sincronizado, RMR, instanciación o destrucción.

## Herencia [#herencia]

```csharp
using Nvl.Red;

public sealed class MiUnidad : Componente
{
}
```

El componente busca un `Objeto` en su GameObject o en un padre durante `Awake()` y solicita al `ActualizadorRed` que gestione su inicialización de red.

## API principal [#api-principal]

| Miembro                    | Propósito                                        |
| -------------------------- | ------------------------------------------------ |
| `ero`                      | `Objeto` asociado, resuelto cuando es necesario. |
| `Get<T>(nombre)`           | Leer un dato.                                    |
| `Get<T>(nombre, defecto)`  | Leer con valor por defecto.                      |
| `Set(nombre, valor, sync)` | Escribir un dato y solicitar sincronización.     |
| `immediateSync`            | Sincronización inmediata por defecto de `Set`.   |
| `Instantiate(...)`         | Crear un objeto en el canal del componente.      |
| `DestroySelf()`            | Destruir la entidad de red.                      |
| `RemoveAllSavedRFCs()`     | Eliminar RMR persistentes asociadas.             |

## Obtener datos [#obtener-datos]

```csharp
int vida = Get<int>("vida", 100);
Nodo nodo = Get("vida");
```

La sobrecarga con valor por defecto evita depender de un dato previo.

## Establecer datos [#establecer-datos]

```csharp
Set("vida", 100);
Set("vida", 100, sync: false);
immediateSync = false;
```

También existe una sobrecarga textual que acepta `clave = valor`:

```csharp
Set("vida = 100");
```

Para código de gameplay tipado, prefiere la sobrecarga que recibe nombre y valor por separado.

## Instanciación [#instanciación]

La instancia se crea en el canal del `Objeto` asociado:

```csharp
Instantiate("CrearUnidad", "Units/Soldier", false, posicion);
```

También existe una variante que recibe el ID de una RCR.

## Destrucción [#destrucción]

```csharp
DestroySelf();
DestroySelf(2f);
```

La variante con retraso permite programar la destrucción respetando las reglas de propiedad configuradas por Eco.

## Inicialización diferida [#inicialización-diferida]

`Componente` no utiliza un `Start()` propio como contrato de inicialización de red. Implementa `IStartable` y registra el componente en `ActualizadorRed` desde `Awake()`. El método que debes sobrescribir para el inicio gestionado es `AlIniciar()`:

```csharp
public override void AlIniciar()
{
    base.AlIniciar();

    if (ero != null && ero.isMine)
    {
        // Inicializar el estado que pertenece al propietario.
    }
}
```

```text
Awake()
  ↓
Localizar Objeto
  ↓
ActualizadorRed.AddStart(this)
  ↓
AlIniciar()
  ↓
Objeto y métodos remotos preparados
```

No escribas `protected override void Start()` esperando sobrescribir un método de `Componente`: esa firma no existe en la clase base.

## Prefabs [#prefabs]

La configuración recomendada es colocar explícitamente `Objeto` en el prefab que representa una entidad de red. La creación automática de respaldo de `Componente` avisa si falta el objeto, pero no garantiza una entidad correctamente registrada en el servidor.

## Métodos remotos [#métodos-remotos]

Declara los métodos que deben ejecutarse remotamente con `[RMR]` (atributo del namespace `Nvl`). Eco descubre esos métodos en los componentes de la jerarquía del objeto.

## Código fuente [#código-fuente]

* [Componente.cs](https://github.com/Nervelink/eco/blob/main/src/Assets/NerveLink/Red/Cliente/Componente.cs)
* [Objeto.cs](https://github.com/Nervelink/eco/blob/main/src/Assets/NerveLink/Red/Cliente/Objeto.cs)
* [FuncionCacheada.cs](https://github.com/Nervelink/eco/blob/main/src/Assets/NerveLink/Red/Comun/FuncionCacheada.cs)
