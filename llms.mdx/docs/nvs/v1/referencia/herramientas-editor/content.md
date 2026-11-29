# Herramientas de Editor e Iconos (/docs/nvs/v1/referencia/herramientas-editor)



# Herramientas de Editor e Iconos [#herramientas-de-editor-e-iconos]

Esta referencia agrupa herramientas editoriales ubicadas bajo NVS. No todas son APIs independientes ni están listas para utilizarse sin recursos adicionales.

## IMGUI [#imgui]

Las utilidades se compilan bajo `UNITY_EDITOR` y utilizan el namespace `Nvl.Interno`.

| Tipo       | API principal                                                                       | Uso                                            |
| ---------- | ----------------------------------------------------------------------------------- | ---------------------------------------------- |
| `Interfaz` | `Mensaje`, `Palanca`, `Entero`, `PanelColapsable`, `CampoBusqueda`, `BarraProgreso` | Controles y presentación de información.       |
| `Estilo`   | Propiedades `GUIStyle` y `LimpiarCache()`                                           | Apariencia y estilos reutilizables.            |
| `GUILista` | `Mostrar(SerializedProperty, ...)`                                                  | Edición y reordenación de listas serializadas. |
| `GUIBoton` | `DibujarBoton(...)`, `EstiloBtn(...)`                                               | Botones con estados y agrupación visual.       |
| `GUIIcono` | `Dibujar(...)`, `CambiarColorIcono(...)`                                            | Dibujo y tintado de iconos.                    |
| `Colores`  | `Colores.I`, colores configurables                                                  | Paleta de colores de las herramientas.         |

Los recursos gráficos no están todos dentro de `Nvs/IMGUI`. Hay tres grupos diferentes:

| Recurso                                | Ruta utilizada                                               |
| -------------------------------------- | ------------------------------------------------------------ |
| Iconos de mensajes de `Interfaz`       | `Assets/Plugins/Nervelink/Pandora/Datos/Motor/Interfaz/`     |
| Estilos e iconos de `Estilo` / `Icono` | `Assets/Pandora/Recursos/`                                   |
| Paleta serializada de `Colores`        | `Assets/Pandora/Datos/Motor/Resources/Colores/Colores.asset` |

La ausencia de cualquiera de estos recursos limita la presentación visual o impide cargar el asset correspondiente. La ruta debe conservarse exactamente, incluida su capitalización.

## Catálogo de Iconos [#catálogo-de-iconos]

El submódulo `Iconos` utiliza el namespace `Pandora.Motor`, aunque sus fuentes estén en `Assets/NerveLink/Nvs/Iconos/`.

| Tipo        | Contrato                                                                             |
| ----------- | ------------------------------------------------------------------------------------ |
| `IIcono`    | Expone la propiedad `Texture2D Textura`.                                             |
| `TIcono`    | Clase base para iconos de 64 × 64 en RGBA32, con tinte, superposición y caché débil. |
| `TemaColor` | Paleta de colores adaptada al tema claro/oscuro del Editor.                          |

Ejemplo:

```csharp
using Pandora.Motor;
using UnityEngine;

IIcono icono = new IconoInfo(TemaColor.Tipo.Azul);
Texture2D textura = icono.Textura;
```

Los iconos concretos, como `IconoInfo` o `IconoTerminal`, derivan de `TIcono`. La textura se crea bajo demanda y se conserva en caché mediante `WeakReference<Texture2D>`. `TIcono.LimpiarCache()` destruye las texturas que todavía estén vivas y vacía la caché; no la llames mientras otros controles sigan utilizando esas texturas.

`TemaColor` selecciona la paleta según `EditorGUIUtility.isProSkin` en Editor. Fuera del Editor utiliza los valores de tema claro.

## Primitivas de Editor [#primitivas-de-editor]

`Primitivas` sólo se compila en Editor. Declara entradas en `GameObject → 3D Object` para crear Cono, Cubo, Icoesfera, Cilindro y Anillo. El asset `PrimitivasDatos` permite configurar tipo de colisionador, material, Rigidbody y gravedad.

Los recursos incluidos están en:

```text
Assets/NerveLink/Nvs/Primitivas/Objetos/
├── Cono.fbx
├── CuboSuavizado.fbx
├── IcoesferaSuavizada.fbx
├── CilindroSuavizado.fbx
├── Anillo.fbx
└── Primitivas.asset
```

<Callout title="Discrepancias conocidas en la implementación" type="warn">
  `PrimitivasUtils.RUTA` utiliza actualmente `NerveLink/Nvs/Primitivas/Objetos/` sin el prefijo `Assets/`, aunque los assets están almacenados bajo `Assets/NerveLink/...`. `AssetDatabase.LoadAssetAtPath` necesita la ruta de proyecto válida; por ello, la carga de mallas y ajustes puede fallar. Además, `AgregarColisionadorCapsula` devuelve actualmente un `SphereCollider`, no un `CapsuleCollider`. No des por validado el menú de primitivas hasta corregir y probar estas discrepancias.
</Callout>

## ConfiguradorProyecto [#configuradorproyecto]

`NerveLink.Editor.ConfiguradorProyecto` contiene una ventana que reúne comprobaciones de build, plataforma, Steam, rendimiento y gráficos mediante `IRequisitoProyecto`.

No debe considerarse una herramienta estable en el estado actual:

* El atributo `MenuItem` de su método de apertura está comentado; el método es privado y está marcado como obsoleto.
* La etiqueta de versión mostrada está fijada a `6.4`, mientras el proyecto de referencia declara Unity 7.0.0 Alpha 20.
* Algunas comprobaciones son supuestos y no verificaciones reales: arquitectura se marca como correcta por defecto, la compresión de texturas muestra DXT/BC sin consultar el ajuste y GPU Instancing sólo comprueba que exista un Render Pipeline.

No utilices sus resultados como certificación de un proyecto ni ejecutes correcciones masivas sin revisar cada cambio de Player Settings. Su código necesita una revisión antes de exponerse como herramienta de usuario.

## Código fuente [#código-fuente]

* [IMGUI](https://github.com/Nervelink/nvs/tree/master/src/Assets/NerveLink/Nvs/IMGUI)
* [Iconos](https://github.com/Nervelink/nvs/tree/master/src/Assets/NerveLink/Nvs/Iconos)
* [Primitivas](https://github.com/Nervelink/nvs/tree/master/src/Assets/NerveLink/Nvs/Primitivas)
* [ConfiguradorProyecto](https://github.com/Nervelink/nvs/tree/master/src/Assets/NerveLink/Nvs/Editor/ConfiguradorProyecto)
