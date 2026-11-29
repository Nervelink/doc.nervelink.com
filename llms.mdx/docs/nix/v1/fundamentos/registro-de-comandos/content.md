# Registro de comandos (/docs/nix/v1/fundamentos/registro-de-comandos)



# Registro de comandos [#registro-de-comandos]

Los comandos se registran mediante métodos C# decorados con \[Nix]. RegistroComando.Escanear() inspecciona los ensamblados cargados al construir Terminal.

## Métodos compatibles [#métodos-compatibles]

* Métodos estáticos públicos y privados.
* Métodos de instancia en tipos concretos derivados de MonoBehaviour.

Se omiten ensamblados dinámicos y ensamblados que referencian nunit.framework. Al recorrer un ensamblado con tipos parcialmente cargados, el registro utiliza los tipos disponibles de ReflectionTypeLoadException.

## Nombre y sobrecargas [#nombre-y-sobrecargas]

El nombre indicado en \[Nix("nombre")] es el que escribe el usuario. Si se omite, se utiliza el nombre del método. Varias firmas pueden compartir el mismo nombre para ofrecer sobrecargas.

```csharp
[Nix("teleport")]
private static void Teleport(Vector3 posicion) { }

[Nix("teleport")]
private static void Teleport(string nombreDestino) { }
```

El analizador compara los argumentos con cada firma registrada y devuelve una coincidencia completa cuando la encuentra. Si no hay coincidencia completa, conserva la firma con mayor número de tokens completos/parciales para poder mostrar feedback de error.

## Métodos estáticos y de instancia [#métodos-estáticos-y-de-instancia]

<Tabs items="['Estático', 'Instancia']">
  <Tab value="Estático">
    El método se invoca una vez, con destino null en la reflexión.
  </Tab>

  <Tab value="Instancia">
    El método debe pertenecer a un MonoBehaviour concreto. Sin [NixObjetivo], se ejecuta en todas las instancias encontradas de ese tipo.
  </Tab>
</Tabs>

## Atributos asociados [#atributos-asociados]

| Atributo          | Uso                                                        |
| ----------------- | ---------------------------------------------------------- |
| \[Nix]            | Registra método, nombre visible y activación inicial.      |
| \[NixDescripcion] | Proporciona descripción para ayuda y presentación.         |
| \[NixEtiqueta]    | Agrupa nombres de comandos mediante etiquetas.             |
| \[NixObjetivo]    | Exige seleccionar un objetivo para un método de instancia. |

## Registro manual [#registro-manual]

RegistrarTipo(Type) permite escanear explícitamente los métodos de un tipo. El registro inicial no se repite automáticamente cada vez que aparece un nuevo componente o ensamblado en escena.

## Caché de instancias [#caché-de-instancias]

El registro cachea las instancias de cada tipo mediante Object.FindObjectsByType. InvalidarInstanciaCache(Type) elimina una entrada de caché. El ejecutor vuelve a consultar el tipo si detecta referencias nulas en la lista cacheada.

## Activación y etiquetas [#activación-y-etiquetas]

El estado de activación se aplica por nombre de comando. Las sobrecargas que comparten nombre comparten estado. ActivarEtiqueta y DesactivarEtiqueta actúan sobre los nombres asociados a esa etiqueta.

<Callout title="No es un sistema de permisos" type="warn">
  Desactivar u ocultar un comando no protege su método frente a otras vías de invocación. Los comandos sensibles deben validar permisos en su propia lógica.
</Callout>
