# Registro de comandos (/docs/nix/v1/fundamentos/registro-de-comandos)



# Registro de comandos [#registro-de-comandos]

Los comandos se registran mediante métodos C# decorados con Nix. El registro inspecciona los ensamblados cargados al construir Terminal.

## Métodos compatibles [#métodos-compatibles]

* Métodos estáticos públicos y privados.
* Métodos de instancia en tipos concretos derivados de MonoBehaviour.

Los métodos de instancia no pertenecientes a MonoBehaviour no se registran como comandos de instancia. El escaneo omite ensamblados dinámicos y ensamblados que referencian nunit.framework.

## Nombre y sobrecargas [#nombre-y-sobrecargas]

El nombre indicado en Nix("nombre") es el que escribe el usuario. Si se omite, se utiliza el nombre del método. Varias firmas pueden compartir el mismo nombre para ofrecer sobrecargas.

RegistrarTipo(Type) permite registrar explícitamente un tipo. El escaneo inicial sucede al construir Terminal; no presupongas que tipos incorporados posteriormente se descubren automáticamente.

## Atributos [#atributos]

| Atributo       | Responsabilidad                                               |
| -------------- | ------------------------------------------------------------- |
| Nix            | Registra el método y permite definir nombre y estado inicial. |
| NixDescripcion | Añade una descripción para ayuda y presentación.              |
| NixEtiqueta    | Asocia etiquetas al nombre del comando.                       |
| NixObjetivo    | Requiere selección de objetivo para métodos de instancia.     |

El estado de activación se aplica por nombre de comando. Las sobrecargas que comparten nombre comparten también su estado. Las etiquetas operan sobre nombres completos, no sobre métodos individuales.

<Callout title="No es autorización" type="warn">
  Desactivar u ocultar un comando no protege el método frente a otras vías de invocación. Los comandos sensibles deben validar permisos en su propia lógica.
</Callout>
