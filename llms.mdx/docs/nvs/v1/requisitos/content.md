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
* `Lineas` incluye integración específica para URP y HDRP.
* `IMGUI` e `Iconos` contienen referencias a recursos y espacios de nombres de Pandora.
* `Produccion` utiliza APIs de Editor, BuildPipeline y, para publicar, SteamCMD.
* Algunas herramientas de Editor se apoyan en assets que deben existir en el proyecto anfitrión.

La presencia de una carpeta o script no garantiza que sus recursos externos estén incluidos en un paquete concreto.

## Plataformas [#plataformas]

La enumeración actual `ConfiguracionBuild.PlataformaBuild` sólo contiene `Windows64`. No se debe inferir soporte de compilación para otras plataformas a partir de las capacidades generales de Unity.

La publicación en Steam requiere configurar AppID, DepotID, rama, ruta de SteamCMD y credenciales locales.

## Compatibilidad [#compatibilidad]

La sección de seguridad heredada de README/SECURITY no constituye una matriz actual de compatibilidad de Unity. Comprueba siempre la versión del Editor, los paquetes y las dependencias externas del proyecto consumidor.
