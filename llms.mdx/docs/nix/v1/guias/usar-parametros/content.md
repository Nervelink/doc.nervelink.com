# Usar parámetros (/docs/nix/v1/guias/usar-parametros)



# Usar parámetros [#usar-parámetros]

Nix interpreta los argumentos según los tipos de la firma del método. El comando no necesita analizar manualmente sus propios parámetros.

## Ejemplo completo [#ejemplo-completo]

Este ejemplo reúne argumentos de Unity, una lista tipada y un parámetro inyectado. Los espacios de nombres importados corresponden a los tipos que utiliza cada parte: los atributos están en `Nvl`, el motor en `Nvl.Nix` y `Vector3` en `UnityEngine`.

```csharp title="ComandosParametros.cs"
using System.Collections.Generic;
using System.Linq;
using Nvl;
using Nvl.Nix;
using UnityEngine;

public static class ComandosParametros
{
    [Nix("ajustar")]
    private static void Ajustar(int cantidad, Vector3 posicion, string etiqueta)
    {
        Debug.Log($"{etiqueta}: {cantidad} en {posicion}");
    }

    [Nix("sumar")]
    private static void Sumar(List<int> valores)
    {
        int total = valores.Sum();
        Debug.Log($"Suma: {total}");
    }

    [Nix("estado")]
    private static void Estado([Injectar] Terminal terminal, string sistema)
    {
        terminal.Log($"Consultando {sistema}");
    }
}
```

Entradas de ejemplo:

```text
ajustar 5 (10, 4, 2) "Punto de control"
sumar [2, 4, 6, 8]
estado mundo
```

## Argumentos tipados [#argumentos-tipados]

El tipo de cada argumento se obtiene de la firma del método. Los analizadores incluidos reconocen los tipos compatibles, como números, cadenas, enumeraciones, vectores y colores. Las cadenas con espacios deben escribirse entre comillas.

## Listas [#listas]

El analizador de listas acepta valores entre corchetes. El tipo de elemento se obtiene del parámetro, por lo que `List<int>` valida y convierte cada elemento como un entero. También admite listas anidadas cuando el tipo de elemento tiene un analizador compatible.

## Booleanos [#booleanos]

El conversor actual reconoce `si` y `no`, incluyendo sus prefijos parciales. Algunos tests del repositorio todavía esperan `true` y `false`; esos valores no están implementados por el conversor actual.

## Sobrecargas [#sobrecargas]

Puedes registrar varias firmas bajo un mismo nombre. Nix analiza los argumentos frente a las firmas disponibles y selecciona una coincidencia completa. Evita firmas que acepten indistintamente la misma entrada.

## Parámetros inyectados [#parámetros-inyectados]

Un parámetro marcado con `[Injectar]` no aparece en el texto del comando. Nix lo resuelve desde una fábrica registrada en `Terminal.Inyector`.

La instancia de `Terminal` se registra automáticamente. Para cualquier otro tipo, registra una fábrica antes de invocar el comando. La resolución utiliza el tipo exacto; no busca automáticamente una implementación compatible o una clase derivada.

<Callout title="La inyección no crea servicios por convención" type="warn">
  Si no existe una fábrica para el tipo del parámetro, el inyector no puede resolverlo. Registra explícitamente el tipo que declara el método y comprueba que la fábrica devuelve una instancia válida.
</Callout>
