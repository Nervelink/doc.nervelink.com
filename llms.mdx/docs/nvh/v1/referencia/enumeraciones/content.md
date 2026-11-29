# Enumeraciones (/docs/nvh/v1/referencia/enumeraciones)



# Enumeraciones [#enumeraciones]

Las enumeraciones describen la clasificación, el método de distribución, el estado de instalación, el tipo de repositorio y la fase de una versión.

## Valores [#valores]

### CategoriaPaquete [#categoriapaquete]

| Valor          | Número | Uso                    |
| -------------- | -----: | ---------------------- |
| `Base`         |      0 | Producto de base.      |
| `Modulo`       |      1 | Módulo.                |
| `Integracion`  |      2 | Integración.           |
| `Experimental` |      3 | Producto experimental. |

### MetodoInstalacion [#metodoinstalacion]

| Valor            | Número | Uso                               |
| ---------------- | -----: | --------------------------------- |
| `Ninguno`        |      0 | Sin método asignado.              |
| `RepositorioGit` |      1 | Obtener contenido mediante Git.   |
| `UnityPackage`   |      2 | Importar un archivo UnityPackage. |

### EstadoInstalacion [#estadoinstalacion]

| Valor         | Número | Significado                                  |
| ------------- | -----: | -------------------------------------------- |
| `Activo`      |      0 | Instalación habilitada administrativamente.  |
| `Desactivado` |      1 | Instalación desactivada administrativamente. |

<Callout title="El estado no deshabilita código" type="warn">
  `EstadoInstalacion` no habilita ni deshabilita físicamente ensamblados, archivos o símbolos de compilación. Sólo representa el estado administrativo utilizado por las validaciones.
</Callout>

### TipoRepositorio [#tiporepositorio]

| Valor        | Número | Uso                                           |
| ------------ | -----: | --------------------------------------------- |
| `Cache`      |      0 | Copia temporal.                               |
| `Desarrollo` |      1 | Copia persistente para trabajo y publicación. |

### FaseVersion [#faseversion]

| Valor       | Número | Representación |
| ----------- | -----: | -------------- |
| `Alfa`      |      0 | `-α.n`         |
| `Beta`      |      1 | `-β.n`         |
| `Candidata` |      2 | `-ω.n`         |
| `Estable`   |      3 | Sin sufijo.    |

## Precaución al cambiar valores [#precaución-al-cambiar-valores]

<Callout title="Los valores numéricos forman parte de los datos serializados" type="warn">
  No reordenes ni reutilices valores de una enumeración sin planificar una migración. Cambiar los índices puede alterar cómo se interpretan los datos que ya están guardados.
</Callout>

## Relacionado [#relacionado]

* [Versiones y dependencias](../fundamentos/versionado-y-dependencias).
* [Modelos](./modelos).
