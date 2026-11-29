# Referencia de Lineas (/docs/nvs/v1/referencia/lineas)



# Referencia de Lineas [#referencia-de-lineas]

Namespace principal: `Drawing`.

## Entrada de dibujo [#entrada-de-dibujo]

| Miembro               | Descripción                                           |
| --------------------- | ----------------------------------------------------- |
| `Draw.editor`         | Builder para dibujo en Editor con Gizmos habilitados. |
| `Draw.ingame`         | Builder para dibujo en Editor y runtime.              |
| `Draw.xy` / `Draw.xz` | Adaptadores para dibujo 2D en los planos XY y XZ.     |

Ambas propiedades principales proporcionan un `CommandBuilder`.

## Primitivas disponibles [#primitivas-disponibles]

| Grupo              | Métodos representativos                                                |
| ------------------ | ---------------------------------------------------------------------- |
| Segmentos          | `Line`, `Ray`, `Polyline`                                              |
| Curvas y contornos | `Arc`, `Circle`, `CircleXY`, `CircleXZ`, `SphereOutline`               |
| Formas             | `WireSphere`, `WireCapsule`, `WireCylinder`, `SolidCircle`, `SolidArc` |
| Texto              | `Label2D`, `Label3D`                                                   |

Las sobrecargas aceptan tipos de Unity y, en varios casos, tipos de Unity Mathematics o Collections.

## Ámbitos del builder [#ámbitos-del-builder]

| Método                       | Función                                                        |
| ---------------------------- | -------------------------------------------------------------- |
| `WithColor(Color)`           | Aplica un color a los comandos del ámbito.                     |
| `WithDuration(float)`        | Define la duración de los comandos emitidos dentro del ámbito. |
| `WithLineWidth(float, bool)` | Ajusta la anchura de las líneas.                               |
| `WithMatrix(Matrix4x4)`      | Aplica una matriz al ámbito.                                   |
| `InLocalSpace(Transform)`    | Usa el espacio local de un transform.                          |
| `InScreenSpace(Camera)`      | Define el contexto de coordenadas de pantalla.                 |

Los ámbitos devuelven estructuras `IDisposable`. Utiliza `using` para garantizar el cierre del estado.

## Configuración [#configuración]

`DrawingSettings` gestiona el asset `ALINE` y una configuración serializable de opacidad y resolución de curvas. `GetSettingsAsset()` carga o crea el asset desde el Editor y utiliza `Resources.Load` en runtime.

## Render pipelines [#render-pipelines]

* `AlineURPRenderPassFeature` sólo está disponible cuando se define `MODULE_RENDER_PIPELINES_UNIVERSAL`.
* `AlineHDRPCustomPass` sólo está disponible cuando se define `MODULE_RENDER_PIPELINES_HIGH_DEFINITION`.

Consulta [Dibujo con Lineas](/docs/nvs/v1/fundamentos/lineas) para los requisitos de configuración. No presupongas que tener instalado URP/HDRP añade automáticamente el adaptador al renderer o a un Custom Pass Volume.

## Rendimiento y Jobs [#rendimiento-y-jobs]

El builder está diseñado para encolar varios comandos y procesarlos para renderizado. Su código utiliza Burst, Jobs, Collections y Mathematics. Algunas APIs marcadas con `BurstDiscard` no pueden ejecutarse dentro de un trabajo Burst; consulta el contrato del método concreto antes de llamar desde Jobs.
