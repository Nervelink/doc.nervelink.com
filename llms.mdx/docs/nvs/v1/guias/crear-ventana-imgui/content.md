# Crear una ventana con IMGUI (/docs/nvs/v1/guias/crear-ventana-imgui)



# Crear una ventana con IMGUI [#crear-una-ventana-con-imgui]

Las utilidades de `IMGUI` de NVS amplían el sistema IMGUI de Unity. Se compilan en Editor y se encuentran principalmente en el namespace `Nvl.Interno`.

## Ejemplo básico [#ejemplo-básico]

```csharp
using UnityEditor;
using UnityEngine;
using Nvl.Interno;

public sealed class VentanaDiagnostico : EditorWindow
{
    [MenuItem("Nerve Link/Ejemplo IMGUI")]
    private static void Abrir()
    {
        GetWindow<VentanaDiagnostico>("Ejemplo IMGUI");
    }

    private void OnGUI()
    {
        Interfaz.Mensaje("Diagnóstico completado.", MessageType.Info);

        if (GUILayout.Button("Repetir diagnóstico"))
            Repaint();
    }
}
```

## Utilidades disponibles [#utilidades-disponibles]

| Tipo       | Responsabilidad                                                  |
| ---------- | ---------------------------------------------------------------- |
| `Interfaz` | Campos, mensajes, paneles, botones, barras y layouts auxiliares. |
| `Estilo`   | Estilos `GUIStyle` reutilizables para controles y paneles.       |
| `GUILista` | Dibujo y edición de arrays/listas mediante `SerializedProperty`. |
| `GUIBoton` | Botones agrupados con estados y posiciones.                      |
| `GUIIcono` | Dibujo y tintado de texturas de icono.                           |
| `Colores`  | Paletas y colores personalizados para el Editor.                 |

Por ejemplo, `GUILista.Mostrar` recibe un `SerializedProperty`. El objeto serializado debe actualizarse y aplicarse desde el inspector o ventana que lo administra; el control no sustituye ese ciclo.

## Dependencias de recursos [#dependencias-de-recursos]

<Callout title="No es un módulo autónomo" type="warn">
  Varios controles cargan texturas desde rutas fijas bajo `Assets/Pandora/Recursos/` y `Colores` utiliza un asset ubicado bajo `Assets/Pandora/Datos/`. Si esos recursos no existen en el proyecto anfitrión, parte de la interfaz puede aparecer sin iconos o colores personalizados.
</Callout>

Antes de distribuir una ventana que utilice estos controles, comprueba los assets que carga la clase concreta. No presupongas que importar sólo los archivos C# de NVS incorpora las texturas de Pandora.

## Relacionado [#relacionado]

* [Referencia de herramientas de Editor](../referencia/herramientas-editor)
* [Requisitos y dependencias](/docs/nvs/v1/requisitos)
