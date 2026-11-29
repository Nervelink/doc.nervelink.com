# Atributos (/docs/nix/v1/referencia/atributos)



# Atributos [#atributos]

## Métodos [#métodos]

<TypeTable
  type="{
  Nix: {
    description: 'Registra el método como comando de la terminal.',
    type: '[Nix(string nombre = null, bool activo = true)]',
    default: 'Nombre del método; activo = true',
  },
  NixDescripcion: {
    description: 'Añade la descripción mostrada en la ayuda contextual.',
    type: '[NixDescripcion(string descripcion)]',
  },
  NixEtiqueta: {
    description: 'Asocia una o varias etiquetas al nombre del comando.',
    type: '[NixEtiqueta(params string[] etiquetas)]',
  },
  NixObjetivo: {
    description: 'Exige que el comando de instancia reciba un objetivo antes de los argumentos del método.',
    type: '[NixObjetivo]',
  },
}"
/>

## Parámetros [#parámetros]

<TypeTable
  type="{
  Injectar: {
    description: 'Resuelve el parámetro desde una fábrica registrada en Terminal.Inyector.',
    type: '[Injectar]',
  },
  Sugerencia: {
    description: 'Añade sugerencias literales o crea un proveedor a partir de un tipo ISugerencia.',
    type: '[Sugerencia(params string[] valores)] o [Sugerencia(Type tipo)]',
  },
}"
/>

## Proveedores [#proveedores]

<TypeTable
  type="{
  SugeridorPara: {
    description: 'Asocia una clase ISugerencia con un tipo de token. El atributo permite múltiples asociaciones.',
    type: '[SugeridorPara(Type tipoToken)]',
  },
}"
/>

## Activación inicial [#activación-inicial]

\[Nix("comando", activo: false)] registra el nombre como desactivado inicialmente. El estado se aplica por nombre, de modo que las sobrecargas comparten la activación.

<Callout title="La activación no es autorización" type="warn">
  Ocultar o desactivar un comando no protege el método frente a otras vías de invocación. Las operaciones sensibles deben validar permisos en su propia lógica.
</Callout>
