# Crear un comando (/docs/nix/v1/guias/crear-comando)



# Crear un comando [#crear-un-comando]

Un comando es un método C# que el registro descubre mediante el atributo \[Nix].

## Método estático [#método-estático]

```csharp title="ComandosGenerales.cs"
using Nvl;
using UnityEngine;

public static class ComandosGenerales
{
    [Nix("saludar")]
    [NixDescripcion("Muestra un saludo.")]
    private static void Saludar(string nombre)
    {
        Debug.Log($"Hola, {nombre}");
    }
}
```

Escribe saludar "Ada Lovelace". El parser obtiene el tipo del argumento desde la firma del método.

## Método de instancia [#método-de-instancia]

Los métodos de instancia deben pertenecer a un MonoBehaviour concreto.

```csharp title="ControlEnemigo.cs"
using Nvl;
using UnityEngine;

public sealed class ControlEnemigo : MonoBehaviour
{
    [Nix("curar")]
    [NixDescripcion("Restaura vida a este enemigo.")]
    [NixObjetivo]
    private void Curar(int cantidad)
    {
        // Aplicar la curación
    }
}
```

Sin \[NixObjetivo], el método se ejecuta en todas las instancias encontradas del tipo. Con el atributo, se debe proporcionar primero un objetivo.

## Nombre y sobrecargas [#nombre-y-sobrecargas]

Puedes declarar varias firmas con el mismo nombre para ofrecer sobrecargas. El parser evalúa la entrada frente a las firmas disponibles y selecciona una coincidencia completa.

## Descripción y etiquetas [#descripción-y-etiquetas]

Usa \[NixDescripcion] para describir el comando y \[NixEtiqueta] para agrupar nombres en la interfaz.

```csharp
[Nix("recargar")]
[NixDescripcion("Recarga el contenido del sistema.")]
[NixEtiqueta("sistema", "desarrollo")]
private static void Recargar() { }
```

<Callout title="Registro inicial" type="info">
  El registro escanea los ensamblados cargados al construir Terminal. Si incorporas comandos después, utiliza RegistrarTipo(Type) para registrar explícitamente un tipo; no presupongas que el escaneo se repite automáticamente.
</Callout>
