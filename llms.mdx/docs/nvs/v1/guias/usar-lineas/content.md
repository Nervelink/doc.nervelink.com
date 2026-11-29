# Usar Lineas (/docs/nvs/v1/guias/usar-lineas)



# Usar Lineas [#usar-lineas]

Elige el builder según dónde necesites representar el dibujo. Para runtime y builds, utiliza `Draw.ingame`; para depuración en la vista del Editor, utiliza `Draw.editor`.

## Dibujar durante la ejecución [#dibujar-durante-la-ejecución]

```csharp
using Drawing;
using UnityEngine;

public sealed class DibujarDireccion : MonoBehaviour
{
    private void Update()
    {
        Vector3 inicio = transform.position;
        Vector3 final = inicio + transform.forward * 2f;

        using (Draw.ingame.WithDuration(0.1f))
            Draw.ingame.Line(inicio, final, Color.cyan);
    }
}
```

El ámbito de duración limita cuánto tiempo permanece el trazo. Si el dibujo debe mostrarse de forma continua, vuelve a emitirlo desde el ciclo de actualización que corresponda.

## Dibujar en el Editor [#dibujar-en-el-editor]

```csharp
#if UNITY_EDITOR
using Drawing;
using UnityEngine;

public sealed class DepuracionDireccion : MonoBehaviour
{
    private void OnDrawGizmos()
    {
        Draw.editor.Line(transform.position, transform.position + transform.forward * 2f, Color.green);
    }
}
#endif
```

`Draw.editor` dibuja en el Editor cuando Gizmos está habilitado. No lo utilices como sustituto del contexto de runtime.

## Dar formato al dibujo [#dar-formato-al-dibujo]

El builder admite ámbitos para modificar propiedades del conjunto de comandos:

```csharp
using (Draw.ingame.WithColor(Color.yellow))
using (Draw.ingame.WithLineWidth(2f))
using (Draw.ingame.WithDuration(0.2f))
{
    Draw.ingame.Line(inicio, final);
}
```

Los ámbitos restauran el estado al salir del bloque. Mantén cada ámbito acotado y no dejes una modificación de estado abierta entre llamadas independientes.

## Render pipeline [#render-pipeline]

En proyectos con URP o HDRP, verifica la integración del pipeline además de compilar el código. Consulta [Dibujo con Lineas](/docs/nvs/v1/fundamentos/lineas) para localizar las features y los custom passes disponibles.

## Relacionado [#relacionado]

* [Arquitectura y módulos](/docs/nvs/v1/fundamentos/arquitectura)
* [Referencia de Lineas](/docs/nvs/v1/referencia/lineas)
