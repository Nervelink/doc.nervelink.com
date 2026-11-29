# Crear un comando (/docs/nix/v1/guias/crear-comando)



# Crear un comando [#crear-un-comando]

Un comando es un método C# que el registro descubre mediante el atributo `[Nix]`. Los atributos de Nix se encuentran en el espacio de nombres `Nvl`.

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

Escribe `saludar "Ada Lovelace"`. El parser obtiene el tipo del argumento desde la firma del método. La cadena entre comillas se interpreta como un único argumento.

## Método de instancia [#método-de-instancia]

Los métodos de instancia deben pertenecer a un `MonoBehaviour` concreto.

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

Sin `[NixObjetivo]`, el método se ejecuta en todas las instancias encontradas de ese tipo. Con el atributo, el comando exige un objetivo como primer argumento, antes de los parámetros del método. Por ejemplo: `curar @EnemigoOrco 25`.

El objetivo se consume durante la ejecución y **no forma parte de la firma del método**. En el ejemplo, el método recibe únicamente `cantidad`; no añadas un parámetro `Objetivo` a `Curar`.

## Nombre y sobrecargas [#nombre-y-sobrecargas]

Puedes declarar varias firmas con el mismo nombre para ofrecer sobrecargas. El parser evalúa la entrada frente a las firmas disponibles y selecciona una coincidencia completa.

## Descripción y etiquetas [#descripción-y-etiquetas]

Usa `[NixDescripcion]` para describir el comando y `[NixEtiqueta]` para agrupar nombres mediante etiquetas.

```csharp
using Nvl;

[Nix("recargar")]
[NixDescripcion("Recarga el contenido del sistema.")]
[NixEtiqueta("sistema", "desarrollo")]
private static void Recargar()
{
}
```

## Registro inicial y registro manual [#registro-inicial-y-registro-manual]

El constructor de `Terminal` escanea los ensamblados que ya están cargados. Si incorporas comandos después de ese escaneo, utiliza `Terminal.Registro.RegistrarTipo(typeof(TipoConComandos))` para registrar explícitamente el tipo.

<Callout title="NixObjetivo en métodos estáticos" type="warn">
  `[NixObjetivo]` solo tiene efecto en métodos de instancia. Si se aplica a un método estático, el registro emite una advertencia e ignora el atributo.
</Callout>
