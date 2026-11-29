# Inyección y objetivos (/docs/nix/v1/fundamentos/inyeccion-y-objetivos)



# Inyección y objetivos [#inyección-y-objetivos]

Nix puede resolver algunos parámetros fuera de la línea de comandos. También permite dirigir métodos de instancia a componentes de escena.

## Parámetros inyectados [#parámetros-inyectados]

Marca el parámetro con \[Injectar]. El usuario no escribe ese argumento: el ejecutor solicita el valor a Terminal.Inyector.

```csharp
[Nix("estado")]
private static void Estado([Injectar] Terminal terminal)
{
    terminal.Log("Terminal disponible");
}
```

El constructor de Terminal registra automáticamente una fábrica para la propia instancia de Terminal. Otros tipos requieren una fábrica explícita.

Inyector utiliza un diccionario indexado por el tipo exacto. No resuelve automáticamente cualquier clase derivada o interfaz compatible.

```csharp
terminal.Inyector.Registrar(() => servicioInventario);
```

## Objetivos de escena [#objetivos-de-escena]

Los métodos de instancia deben pertenecer a componentes MonoBehaviour concretos.

* Sin \[NixObjetivo], el método se ejecuta en todas las instancias encontradas del tipo.
* Con \[NixObjetivo], se analiza un parámetro de tipo Objetivo antes de los argumentos normales.
* @todos selecciona todas las instancias del tipo.
* @NombreGameObject compara el nombre del GameObject y ejecuta el método en las instancias coincidentes.
* Si hay nombres duplicados, pueden seleccionarse varias instancias.

```csharp
public sealed class ControlEnemigo : MonoBehaviour
{
    [Nix("curar")]
    [NixObjetivo]
    private void Curar(int cantidad) { }
}
```

Entrada:

```text
curar @EnemigoOrco 25
curar @todos 10
```

## Caché de instancias [#caché-de-instancias]

El registro mantiene una caché de instancias por tipo. Si el conjunto de componentes cambia durante la ejecución, revisa InvalidarInstanciaCache(Type) y el momento en que se consulta la lista.
