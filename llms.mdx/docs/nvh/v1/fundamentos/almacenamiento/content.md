# Almacenamiento (/docs/nvh/v1/fundamentos/almacenamiento)



# Almacenamiento [#almacenamiento]

Nvh utiliza un asset de Unity y un directorio compartido fuera de `Assets`. Las ubicaciones se centralizan en `RutasNervhub`.

## Catálogo [#catálogo]

El catálogo se almacena como ScriptableObject en:

```text
Assets/NerveLink/Nvh/Datos/CatalogoPaquetes.asset
```

## Almacenamiento compartido [#almacenamiento-compartido]

La raíz compartida se calcula subiendo dos niveles desde `Application.dataPath` y combinando el resultado con `nervelink/Nervelink`.

```text
Nervelink/
├── Nvh/
│   ├── ManifiestoProyecto.json
│   ├── Temporal/
│   └── Repositorios/
│       ├── ManifiestoFuentes.json
│       ├── Cache/
│       └── Desarrollo/
└── Pandora/
    └── Repositorios/
```

| Ubicación                 | Uso                                                 |
| ------------------------- | --------------------------------------------------- |
| `ManifiestoProyecto.json` | Instalaciones del proyecto.                         |
| `ManifiestoFuentes.json`  | Fuentes de distribución.                            |
| `Cache/`                  | Copias temporales recreables.                       |
| `Desarrollo/`             | Copias persistentes para trabajo y publicación.     |
| `Temporal/`               | Preparación, reemplazos y respaldos de operaciones. |
| `Pandora/Repositorios/`   | Almacén independiente de Pandora.                   |

## Diferencia entre caché y desarrollo [#diferencia-entre-caché-y-desarrollo]

La caché puede eliminarse y descargarse de nuevo. Desarrollo conserva trabajo local y no debe borrarse como solución automática a un conflicto.

## Nota de capitalización [#nota-de-capitalización]

En el árbol Git, el asset aparece bajo `Assets/NerveLink/Nvh/Datos`, mientras que la constante `RutasNervhub.RUTA_CATALOGO` utiliza `Assets/Nervelink/Nvh/Datos`. Windows normalmente no distingue ambas escrituras, pero un sistema de archivos sensible a mayúsculas sí. Esta diferencia debe corregirse en el código antes de considerar validada esa compatibilidad.
