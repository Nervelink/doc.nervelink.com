# Atributos (/docs/nix/v1/referencia/atributos)



# Atributos [#atributos]

| Atributo       | Aplicación          | Función                                                     |
| -------------- | ------------------- | ----------------------------------------------------------- |
| Nix            | Método              | Registra el método; admite nombre y estado inicial.         |
| NixDescripcion | Método              | Define descripción para ayuda y presentación.               |
| NixEtiqueta    | Método              | Asocia etiquetas al nombre de comando.                      |
| NixObjetivo    | Método de instancia | Exige seleccionar objetivos antes de argumentos normales.   |
| Injectar       | Parámetro           | Resuelve el argumento desde Terminal.Inyector.              |
| Sugerencia     | Parámetro           | Añade candidatos literales o un proveedor.                  |
| SugeridorPara  | Clase               | Registra un proveedor de sugerencias para un tipo de token. |

El estado de activación se aplica por nombre de comando. Las sobrecargas comparten el estado. Las etiquetas agrupan nombres completos, no métodos individuales.

<Callout title="No es autorización" type="warn">
  Desactivar u ocultar un comando no protege el método frente a otras vías de invocación. Los comandos sensibles deben validar permisos en su propia lógica.
</Callout>
