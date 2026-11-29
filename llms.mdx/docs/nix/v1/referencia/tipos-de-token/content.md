# Tipos de token (/docs/nix/v1/referencia/tipos-de-token)



# Tipos de token [#tipos-de-token]

| Familia       | Tipos                                                                   |
| ------------- | ----------------------------------------------------------------------- |
| Primitivos    | bool, char, string                                                      |
| Numéricos     | int, long, float, double                                                |
| Enumeraciones | enum, según el tipo esperado                                            |
| Unity         | Color, Quaternion, Rect                                                 |
| Vectores      | Vector2, Vector3, Vector2Int, Vector3Int                                |
| Colecciones   | `List<T>` y listas anidadas cuando el tipo de elemento tiene analizador |
| Internos      | NombreComando, Objetivo, ComandoDelimitado                              |

## Formatos frecuentes [#formatos-frecuentes]

* Tuplas para vectores, color y otras estructuras compatibles.
* Hexadecimal para colores.
* Corchetes para listas.
* Comillas para cadenas con espacios.

No presupongas que cualquier clase o struct es compatible. Hay diferencias conocidas entre implementación y tests para booleanos y comandos delimitados; consulta Análisis y tokenización antes de depender de esos formatos.
