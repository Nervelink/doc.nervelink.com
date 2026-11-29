# Enumeraciones (/docs/nvh/v1/referencia/enumeraciones)



# Enumeraciones [#enumeraciones]

## CategoriaPaquete [#categoriapaquete]

| Valor          | Número |
| -------------- | -----: |
| `Base`         |      0 |
| `Modulo`       |      1 |
| `Integracion`  |      2 |
| `Experimental` |      3 |

## MetodoInstalacion [#metodoinstalacion]

| Valor            | Número |
| ---------------- | -----: |
| `Ninguno`        |      0 |
| `RepositorioGit` |      1 |
| `UnityPackage`   |      2 |

## EstadoInstalacion [#estadoinstalacion]

| Valor         | Número |
| ------------- | -----: |
| `Activo`      |      0 |
| `Desactivado` |      1 |

El estado no habilita ni deshabilita físicamente ensamblados o archivos.

## TipoRepositorio [#tiporepositorio]

| Valor        | Número |
| ------------ | -----: |
| `Cache`      |      0 |
| `Desarrollo` |      1 |

## FaseVersion [#faseversion]

| Valor       | Número | Representación |
| ----------- | -----: | -------------- |
| `Alfa`      |      0 | `-α.n`         |
| `Beta`      |      1 | `-β.n`         |
| `Candidata` |      2 | `-ω.n`         |
| `Estable`   |      3 | Sin sufijo     |

Los valores numéricos forman parte de los datos serializados. No los reordenes ni reutilices sin planificar una migración.
