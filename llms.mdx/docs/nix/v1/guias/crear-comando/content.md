# Crear un comando (/docs/nix/v1/guias/crear-comando)



# Crear un comando [#crear-un-comando]

Un comando es un método C# que el registro descubre mediante el atributo Nix.

## Método estático [#método-estático]

```csharp
[Nix("saludar")]
[NixDescripcion("Muestra un saludo.")]
private static void Saludar(string nombre)
{
    Log.Info(Nix.canalNix, "Hola, " + nombre);
}
```

Escribe saludar "Ada" en la terminal. El parser obtiene el tipo del argumento desde la firma.

## Método de instancia [#método-de-instancia]

Los métodos de instancia deben pertenecer a un MonoBehaviour concreto. Sin NixObjetivo, el ejecutor llama al método en todas las instancias encontradas de ese tipo.

## Nombre y sobrecargas [#nombre-y-sobrecargas]

Puedes declarar varias firmas con el mismo nombre para ofrecer sobrecargas. El parser evalúa los argumentos frente a cada firma y selecciona una coincidencia válida.

Usa NixDescripcion para describir el comando y NixEtiqueta para agrupar nombres en la interfaz.

<Callout title="Registro inicial" type="info">
  El registro escanea los ensamblados cargados al construir Terminal. Si incorporas comandos después, utiliza el mecanismo de registro explícito disponible y no presupongas que el escaneo se repite automáticamente.
</Callout>
