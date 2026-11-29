# Dibujo con Lineas (/docs/nvs/v1/fundamentos/lineas)



# Dibujo con Lineas [#dibujo-con-lineas]

El módulo `Lineas` proporciona una API de dibujo mediante comandos. Su código está bajo `src/Assets/NerveLink/Nvs/Lineas/` y utiliza el namespace `Drawing`, no `Nvl`.

La implementación incluye geometría, líneas, formas sólidas, texto 2D/3D y un gestor que prepara y envía los comandos al renderizado.

## Dos contextos de dibujo [#dos-contextos-de-dibujo]

| API           | Uso                                           | Disponibilidad                                                     |
| ------------- | --------------------------------------------- | ------------------------------------------------------------------ |
| `Draw.editor` | Dibujo para herramientas y vistas del Editor. | Sólo cuando los Gizmos están habilitados.                          |
| `Draw.ingame` | Dibujo para la vista de juego y builds.       | Editor y ejecución independiente, incluso con Gizmos desactivados. |

No confundas las llamadas estáticas de conveniencia de `Draw` con `Draw.ingame`: las primeras se redirigen al contexto del Editor y las implementaciones de build pueden no hacer nada. Para dibujar durante la ejecución, utiliza `Draw.ingame`.

## CommandBuilder [#commandbuilder]

Ambas propiedades exponen un `CommandBuilder`. El builder permite encolar comandos y ofrece métodos para:

* Líneas, rayos y polilíneas.
* Círculos, arcos, esferas, cápsulas y cilindros.
* Formas sólidas.
* Etiquetas 2D y texto 3D.
* Matrices, color, anchura y duración mediante ámbitos.

Los ámbitos devueltos por `WithColor`, `WithDuration`, `WithLineWidth` y `WithMatrix` implementan `IDisposable`. Utilízalos con `using` para restaurar el estado del builder incluso cuando se produzca una excepción.

## Ejemplo mínimo [#ejemplo-mínimo]

```csharp
using Drawing;
using UnityEngine;

public sealed class IndicadorLinea : MonoBehaviour
{
    private void Update()
    {
        using (Draw.ingame.WithDuration(0.1f))
            Draw.ingame.Line(transform.position, transform.position + transform.forward * 2f, Color.cyan);
    }
}
```

El ejemplo emite un segmento temporal alrededor de cada actualización. Para geometría de depuración de Editor, utiliza `Draw.editor` desde el contexto apropiado y recuerda que depende de la visibilidad de Gizmos.

## Configuración y recursos [#configuración-y-recursos]

`DrawingSettings.GetSettingsAsset()` gestiona el asset `ALINE`:

* En Editor crea o carga `Assets/Settings/Resources/ALINE.asset`.
* En runtime carga el recurso `ALINE` mediante `Resources.Load`.
* El asset controla opacidad delante/detrás de geometría y resolución de curvas.

La carpeta `Lineas/Resources` contiene shaders, materiales, fuentes y recursos usados por el renderizador. No elimines esos recursos como si fueran ejemplos opcionales.

## Integración con render pipelines [#integración-con-render-pipelines]

El repositorio incluye adaptadores condicionales:

| Pipeline | Integración                                                                     |
| -------- | ------------------------------------------------------------------------------- |
| URP      | `AlineURPRenderPassFeature`, compilado con `MODULE_RENDER_PIPELINES_UNIVERSAL`. |
| HDRP     | `AlineHDRPCustomPass`, compilado con `MODULE_RENDER_PIPELINES_HIGH_DEFINITION`. |

En URP, la feature debe estar incluida en el Renderer Data activo. En HDRP, el Custom Pass debe estar incorporado en la configuración correspondiente. La mera presencia del script no activa la integración en el proyecto anfitrión.

## Dependencias técnicas [#dependencias-técnicas]

El código utiliza APIs de Unity Burst, Collections, Mathematics y Jobs, además del renderizado de Unity. Comprueba las versiones efectivamente resueltas en el proyecto anfitrión; no asumas que todos esos paquetes aparecen como dependencias directas en `Packages/manifest.json`.

## Límites [#límites]

* `Draw.editor` no sustituye a `Draw.ingame` en una build.
* Los adaptadores URP/HDRP requieren la configuración correspondiente.
* No atribuyas a Cardinal el ciclo de vida de `DrawingManager`: es un módulo con su propio gestor.
* Las llamadas de dibujo deben realizarse en el contexto de ejecución previsto por el builder. Para trabajos Burst o Jobs, consulta los contratos específicos del builder antes de utilizar métodos que interactúan con Unity API.
