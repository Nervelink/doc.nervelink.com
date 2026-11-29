# Arquitectura y módulos (/docs/nvs/v1/fundamentos/arquitectura)



## Ubicación del código [#ubicación-del-código]

El código propio se encuentra bajo `src/Assets/NerveLink/Nvs/`. El repositorio también contiene proyecto, recursos, iconos, escenas y herramientas. No confundas el árbol del repositorio con el contenido de una distribución concreta.

## Mapa de módulos [#mapa-de-módulos]

| Carpeta                       | Responsabilidad                                                                                |
| ----------------------------- | ---------------------------------------------------------------------------------------------- |
| `Sistemas`                    | Cardinal, contratos, atributo de registro e identidad global.                                  |
| `Vesta`                       | Pooling de GameObjects.                                                                        |
| `Log`                         | Logs por canal, severidad y sesión.                                                            |
| `Dados`                       | Fórmulas de dados y reglas avanzadas.                                                          |
| `Produccion`                  | Perfiles, validación, builds, versionado e integración Steam.                                  |
| `IMGUI`                       | Controles y utilidades editoriales; sólo Editor. Namespace `Nvl.Interno`.                      |
| `Iconos`                      | Catálogo de iconos y temas visuales; namespace `Pandora.Motor`.                                |
| `Lineas`                      | API `Drawing.Draw` / `CommandBuilder` y adaptadores URP/HDRP.                                  |
| `Primitivas`                  | Creación de objetos desde el Editor.                                                           |
| `MiniScripts`                 | Componentes auxiliares.                                                                        |
| `Editor/ConfiguradorProyecto` | Prototipo de ventana de comprobación de requisitos; entrada de menú deshabilitada actualmente. |

## Runtime y Editor [#runtime-y-editor]

Algunos módulos se compilan sólo en Editor o contienen referencias a `UnityEditor`. Revisa `#if UNITY_EDITOR` y el uso de recursos antes de incorporar una clase a un juego compilado.

<Callout title="Dependencias de Pandora" type="warn">
  Varias clases de `IMGUI`, `Iconos` y otras utilidades usan rutas como `Assets/Pandora/Recursos/...` o tipos del namespace `Pandora.Motor`. No son módulos autocontenidos sólo por estar ubicados bajo NVS.
</Callout>

## Límites de las herramientas editoriales [#límites-de-las-herramientas-editoriales]

Las carpetas editoriales no comparten necesariamente el mismo contrato ni el mismo namespace:

| Área                 | Namespace          | Condición                                                                                             |
| -------------------- | ------------------ | ----------------------------------------------------------------------------------------------------- |
| Controles IMGUI      | `Nvl.Interno`      | `UNITY_EDITOR`; algunos controles cargan recursos de Pandora.                                         |
| Catálogo de iconos   | `Pandora.Motor`    | Texturas generadas por código, pero parte de la interfaz depende de assets externos de Pandora.       |
| Primitivas           | `Nvl`              | `UNITY_EDITOR`; requiere mallas y un asset de ajustes. Hay discrepancias de ruta de carga pendientes. |
| ConfiguradorProyecto | `NerveLink.Editor` | Prototipo incompleto; no tratar como validador estable.                                               |

Consulta [Herramientas de Editor e Iconos](/docs/nvs/v1/referencia/herramientas-editor) para sus contratos y limitaciones.

Para el sistema de dibujo, consulta [Dibujo con Lineas](./lineas). No se inicializa mediante Cardinal.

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
