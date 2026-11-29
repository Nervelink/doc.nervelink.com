# Rutas y persistencia (/docs/nvh/v1/referencia/rutas-y-persistencia)



# Rutas y persistencia [#rutas-y-persistencia]

`RutasNervhub` centraliza las ubicaciones. La raíz compartida se calcula subiendo dos niveles desde `Application.dataPath` y combinando con `nervelink/Nervelink`.

## Árbol de directorios [#árbol-de-directorios]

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

## Propiedades centralizadas [#propiedades-centralizadas]

| Propiedad             | Ubicación relativa                        |
| --------------------- | ----------------------------------------- |
| `Raiz`                | `Nvh/`                                    |
| `Repositorios`        | `Nvh/Repositorios/`                       |
| `Cache`               | `Nvh/Repositorios/Cache/`                 |
| `Desarrollo`          | `Nvh/Repositorios/Desarrollo/`            |
| `ManifiestoProyecto`  | `Nvh/ManifiestoProyecto.json`             |
| `ManifiestoFuentes`   | `Nvh/Repositorios/ManifiestoFuentes.json` |
| `RepositoriosPandora` | `Pandora/Repositorios/`                   |

## Formatos [#formatos]

<Cards>
  <Card title="ScriptableObject">
    El catálogo es un asset de Unity dentro de `Assets`.
  </Card>

  <Card title="JSON">
    Los manifiestos se serializan mediante `JsonUtility`.
  </Card>

  <Card title="Directorio Git">
    Caché y Desarrollo contienen copias locales de repositorios.
  </Card>
</Cards>

## Reglas de conservación [#reglas-de-conservación]

| Ubicación  | Regla                                                                 |
| ---------- | --------------------------------------------------------------------- |
| Caché      | Puede recrearse descargando de nuevo la fuente.                       |
| Desarrollo | No borrar ni reiniciar automáticamente; puede contener trabajo local. |
| Temporal   | Revisar su contenido y el resultado de la operación antes de limpiar. |
| Pandora    | Mantener independiente del almacén de Nvh.                            |

<Callout title="Usa RutasNervhub" type="info">
  No dupliques estas ubicaciones en constantes independientes. Utiliza las rutas centralizadas para que el almacenamiento mantenga una única definición.
</Callout>

## Nota de capitalización [#nota-de-capitalización]

La ruta del catálogo presenta una discrepancia entre `Assets/NerveLink/Nvh/Datos` en el árbol versionado y `Assets/Nervelink/Nvh/Datos` en `RutasNervhub.RUTA_CATALOGO`. Consulta [Requisitos y limitaciones](/docs/nvh/v1/requisitos) antes de validar el comportamiento en un sistema de archivos sensible a mayúsculas.
