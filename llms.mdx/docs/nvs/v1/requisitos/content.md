# Requisitos y dependencias (/docs/nvs/v1/requisitos)



## Versión de Unity [#versión-de-unity]

El proyecto incluido declara **Unity 7.0.0 Alpha 20** en `src/ProjectSettings/ProjectVersion.txt`:

```text
m_EditorVersion: 7000.0.0a20
```

El README del repositorio muestra una insignia `Unity 7.0+`, pero la versión verificable del proyecto es la anterior. No interpretes la insignia como una matriz de compatibilidad probada.

<Callout title="Versión Alpha" type="warn">
  El proyecto referencia una versión Alpha de Unity. Antes de integrar NVS en otro proyecto, comprueba la disponibilidad de esa versión y valida el SDK en la versión concreta que utilizarás.
</Callout>

## Paquetes declarados [#paquetes-declarados]

El archivo `src/Packages/manifest.json` contiene, entre otros, estos paquetes:

| Paquete                   | Versión declarada |
| ------------------------- | ----------------: |
| Universal Render Pipeline |            17.7.0 |
| Unity UI (uGUI)           |             7.0.0 |
| Project Auditor           |             3.2.0 |
| Project Auditor Rules     |             3.2.0 |
| Rider Editor              |             3.1.0 |

El mismo manifiesto declara módulos integrados de Unity en versión `1.0.0`. La lista completa y vigente está en el [manifest del proyecto](https://github.com/Nervelink/nvs/blob/master/src/Packages/manifest.json).

## Dependencias de código y recursos [#dependencias-de-código-y-recursos]

No todos los módulos son independientes:

* `Vesta` utiliza `UnityEngine.Pool.ObjectPool<GameObject>`.
* `Lineas` utiliza Unity Burst, Collections, Mathematics y Jobs; contiene adaptadores específicos para URP y HDRP. Comprueba las dependencias resueltas del proyecto, porque no todas aparecen como dependencias directas en el manifiesto.
* `IMGUI` está limitado a Editor y utiliza el namespace `Nvl.Interno`. `Interfaz` carga iconos desde `Assets/Plugins/Nervelink/Pandora/Datos/Motor/Interfaz/`; `Estilo` y `Icono` utilizan recursos bajo `Assets/Pandora/Recursos/`; y `Colores` carga `Assets/Pandora/Datos/Motor/Resources/Colores/Colores.asset`.
* El catálogo de `Iconos` utiliza el namespace `Pandora.Motor`; los controles IMGUI y el catálogo de iconos no son la misma API.
* `Primitivas` está limitado a Editor y carga mallas y ajustes mediante `AssetDatabase`.
* `Produccion` utiliza APIs de Editor, BuildPipeline y, para publicar, SteamCMD.

La presencia de una carpeta o script no garantiza que sus recursos externos estén incluidos en un paquete concreto. Consulta [Herramientas de Editor e Iconos](/docs/nvs/v1/referencia/herramientas-editor) antes de utilizar esos módulos en un proyecto limpio.

## Herramientas con limitaciones conocidas [#herramientas-con-limitaciones-conocidas]

<Callout title="Primitivas" type="warn">
  La implementación actual de `PrimitivasUtils` construye la ruta de `AssetDatabase.LoadAssetAtPath` sin el prefijo `Assets/`, aunque los recursos están dentro de `Assets/NerveLink/Nvs/Primitivas/Objetos/`. La carga de mallas y ajustes puede fallar hasta corregir esa ruta.
</Callout>

<Callout title="ConfiguradorProyecto" type="warn">
  La ventana no dispone actualmente de una entrada `MenuItem` activa y algunas comprobaciones son supuestos, no lecturas del ajuste real. No utilices su resumen como certificación de compatibilidad ni apliques todas las correcciones sin revisar cada una.
</Callout>

## Plataformas [#plataformas]

La enumeración actual `ConfiguracionBuild.PlataformaBuild` sólo contiene `Windows64`. No se debe inferir soporte de compilación para otras plataformas a partir de las capacidades generales de Unity.

La publicación en Steam requiere configurar AppID, DepotID, rama, ruta de SteamCMD y credenciales locales.

## Compatibilidad [#compatibilidad]

La sección de seguridad heredada de README/SECURITY no constituye una matriz actual de compatibilidad de Unity. Comprueba siempre la versión del Editor, los paquetes y las dependencias externas del proyecto consumidor.
