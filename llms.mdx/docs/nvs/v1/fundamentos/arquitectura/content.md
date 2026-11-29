# Arquitectura y módulos (/docs/nvs/v1/fundamentos/arquitectura)



## Ubicación del código [#ubicación-del-código]

El código propio se encuentra bajo `src/Assets/NerveLink/Nvs/`. El repositorio también contiene proyecto, recursos, iconos, escenas y herramientas. No confundas el árbol del repositorio con el contenido de una distribución concreta.

## Mapa de módulos [#mapa-de-módulos]

| Carpeta                       | Responsabilidad                                                          |
| ----------------------------- | ------------------------------------------------------------------------ |
| `Sistemas`                    | Cardinal, contratos, atributo de registro e identidad global.            |
| `Vesta`                       | Pooling de GameObjects.                                                  |
| `Log`                         | Logs por canal, severidad y sesión.                                      |
| `Dados`                       | Fórmulas de dados y reglas avanzadas.                                    |
| `Produccion`                  | Perfiles, validación, builds, versionado e integración Steam.            |
| `IMGUI`                       | Controles y utilidades editoriales.                                      |
| `Iconos`                      | Catálogo de iconos y temas visuales.                                     |
| `Lineas`                      | API de dibujo y adaptadores para pipelines gráficos.                     |
| `Primitivas`                  | Creación de objetos desde el Editor.                                     |
| `MiniScripts`                 | Componentes auxiliares.                                                  |
| `Editor/ConfiguradorProyecto` | Herramientas de Editor para revisar y comprobar requisitos del proyecto. |
| `Editor`                      | Configurador de proyecto y requisitos.                                   |

## Runtime y Editor [#runtime-y-editor]

Algunos módulos se compilan sólo en Editor o contienen referencias a `UnityEditor`. Revisa `#if UNITY_EDITOR` y el uso de recursos antes de incorporar una clase a un juego compilado.

<Callout title="Dependencias de Pandora" type="warn">
  Varias clases de `IMGUI`, `Iconos` y otras utilidades usan rutas como `Assets/Pandora/Recursos/...` o tipos del namespace `Pandora.Motor`. No son módulos autocontenidos sólo por estar ubicados bajo NVS.
</Callout>

## Relación de los módulos [#relación-de-los-módulos]

```text
Proyecto Unity
└── NERvSDK (Nvl)
    ├── Sistemas ── Cardinal / ISistema / IDGlobal
    ├── Vesta ───── UnityEngine.Pool
    ├── Log ─────── Unity Console / archivos de sesión
    ├── Dados ───── fórmulas y reglas de tirada
    ├── Produccion ─ Unity BuildPipeline / SteamCMD opcional
    └── Editor ──── IMGUI / Iconos / herramientas
```

El diagrama es orientativo: no implica que todos los módulos se inicialicen mediante Cardinal ni que sus dependencias sean transitivas.
