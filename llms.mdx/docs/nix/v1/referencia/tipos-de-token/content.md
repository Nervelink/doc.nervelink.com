# Tipos de token (/docs/nix/v1/referencia/tipos-de-token)



# Tipos de token [#tipos-de-token]

La implementación incluye analizadores para las siguientes familias:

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

<Tabs items="['Vectores', 'Colores', 'Colecciones', 'Cadenas']">
  <Tab value="Vectores">
     (2, 3) y (2, 3, 4) 
  </Tab>

  <Tab value="Colores">
     azul, #3366CC, #3366CCFF o (0.2, 0.4, 0.8, 1) 
  </Tab>

  <Tab value="Colecciones">
     \[1, 2, 3] 
  </Tab>

  <Tab value="Cadenas">
     "Nombre con espacios" 
  </Tab>
</Tabs>

## Límites conocidos [#límites-conocidos]

No presupongas que cualquier clase o struct es compatible. El parser debe tener un analizador registrado para el tipo esperado.

Hay diferencias conocidas entre implementación y tests para los booleanos y comandos delimitados. Consulta [Análisis y tokenización](/docs/nix/v1/fundamentos/analisis-y-tokenizacion) antes de depender de esos formatos.
