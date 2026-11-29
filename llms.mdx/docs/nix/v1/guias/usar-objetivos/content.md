# Usar objetivos (/docs/nix/v1/guias/usar-objetivos)



# Usar objetivos [#usar-objetivos]

Los comandos de instancia se ejecutan sobre componentes MonoBehaviour encontrados en la escena.

## Declarar el método [#declarar-el-método]

```csharp
public class ControlEnemigo : MonoBehaviour
{
    [Nix("curar")]
    [NixObjetivo]
    private void Curar(int cantidad)
    {
        // Curar este enemigo
    }
}
```

## Seleccionar objetivo [#seleccionar-objetivo]

Especifica primero el objetivo y después los argumentos del método:

```text
curar @EnemigoOrco 25
curar @todos 10
```

La comparación se realiza por nombre de GameObject. Si varios objetos comparten el mismo nombre, todos los coincidentes pueden recibir la invocación.

Sin NixObjetivo, el ejecutor invoca el método en todas las instancias encontradas del tipo.
