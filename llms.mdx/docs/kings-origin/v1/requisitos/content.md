# Requisitos y entorno (/docs/kings-origin/v1/requisitos)



## Proyecto Unity [#proyecto-unity]

El proyecto que se abre en el editor está en `src/`. La versión fijada en `src/ProjectSettings/ProjectVersion.txt` es:

| Elemento                       | Valor          |
| ------------------------------ | -------------- |
| Unity Editor                   | `6000.3.8f1`   |
| Product Name                   | `Kings Origin` |
| Company Name                   | `Nerve Link`   |
| Rama principal del repositorio | `main`         |

No debe confundirse la carpeta histórica `alexandria/` con el proyecto Unity. Esa carpeta conserva materiales de preproducción y producción; el proyecto editable está en `src/`.

## Escenas incluidas en la build [#escenas-incluidas-en-la-build]

`src/ProjectSettings/EditorBuildSettings.asset` registra estas escenas habilitadas:

| Escena         | Ruta                                   |
| -------------- | -------------------------------------- |
| Menú y entrada | `Assets/Contenido/Escenas/main.unity`  |
| Juego          | `Assets/Contenido/Escenas/juego.unity` |

El repositorio también contiene `juegoDuplicado.unity`, pero no aparece habilitada en la configuración de build inspeccionada. No debe asumirse que forma parte de la secuencia de ejecución publicada.

## Paquetes principales [#paquetes-principales]

Las dependencias se declaran en `src/Packages/manifest.json` y quedan resueltas en `packages-lock.json`. Entre las dependencias observadas están:

| Paquete         | Versión o referencia declarada |
| --------------- | ------------------------------ |
| UniTask         | Git URL de Cysharp             |
| Steamworks.NET  | Git URL de Steamworks.NET      |
| Cinemachine     | `3.1.5`                        |
| Burst           | `1.8.27`                       |
| Collections     | `2.6.2`                        |
| Post Processing | `3.5.1`                        |
| Shader Graph    | `17.3.0`                       |
| ProBuilder      | `6.0.8`                        |
| Recorder        | `5.1.4`                        |
| UGUI            | `2.0.0`                        |
| SoftMaskForUGUI | Git URL, referencia `3.5.0`    |
| UIEffect        | Git URL de UIEffect            |

El proyecto también integra plugins bajo `Assets/Plugins`, entre ellos DOTween/DOTween Pro, Easy Save 3, I2 Localization, TextMeshPro, Text Animator, Rewired y Discord Game SDK. Para conocer la versión efectiva de un plugin hay que inspeccionar el propio plugin o sus metadatos; no se debe inferir a partir de esta lista.

## Ensamblados [#ensamblados]

Los ensamblados propios explícitos identificados son:

* `Assets/NerveLink/Nucleo/Nvl.asmdef`: ensamblado `Nvl`.
* `Assets/NerveLink/Editor/Nvl.Editor.asmdef`: ensamblado de herramientas de editor.

No se encontró un asmdef propio para `Assets/Pandora/Logica`; ese código forma parte del ensamblado predeterminado de Unity. También existen asmdef correspondientes a plugins de terceros.

No añadas un nuevo Assembly Definition File como solución por defecto. Un cambio de ensamblados requiere analizar referencias, restricciones de plataforma y el impacto sobre el código de Pandora y NerveLink.

## Requisitos publicados para jugadores [#requisitos-publicados-para-jugadores]

La [ficha de Kings Origin en Steam](https://store.steampowered.com/app/2907320/Kings_Origin/) publica estos requisitos mínimos y recomendados de ejecución:

| Componente        | Mínimo                                        | Recomendado                                |
| ----------------- | --------------------------------------------- | ------------------------------------------ |
| Sistema operativo | Windows 10 21H1 (build 19043) o posterior     | Igual                                      |
| Procesador        | Intel Core i3-3240 / AMD FX-4300              | Intel Core i5-3470                         |
| Memoria           | 4 GB RAM                                      | 8 GB RAM                                   |
| Gráfica           | GeForce GTX 560 Ti 1 GB / Radeon HD 7750 1 GB | GeForce GTX 1050 2 GB / Radeon R9 380 2 GB |
| DirectX           | Versión 10                                    | Versión 10                                 |
| Almacenamiento    | 4 GB disponibles                              | 4 GB disponibles                           |

Estos requisitos de ejecución no sustituyen los requisitos de desarrollo de Unity.

## Pruebas y automatización [#pruebas-y-automatización]

El repositorio no contiene workflows de GitHub Actions. Se identificaron fuentes de pruebas NUnit para Nix dentro de `Assets/NerveLink/Editor/Nix/Tests`, pero no se identificó un asmdef de pruebas separado que permita afirmar que Unity Test Runner las descubre y ejecuta automáticamente.

Tampoco se encontró una suite automatizada equivalente para los sistemas de juego de Pandora. Por tanto, distingue entre:

* archivos de test presentes;
* tests descubiertos por Unity;
* tests ejecutados y con resultado comprobado;
* validación manual en el Editor;
* compilación de una build para la plataforma objetivo.

Para cambios que afecten a escenas, prefabs, ScriptableObjects, paquetes o configuración, abre el proyecto con la versión fijada y comprueba la consola, las referencias serializadas y las escenas afectadas.

## Fuentes [#fuentes]

* [ProjectVersion.txt](https://github.com/Nervelink/kings-origin/blob/main/src/ProjectSettings/ProjectVersion.txt)
* [EditorBuildSettings.asset](https://github.com/Nervelink/kings-origin/blob/main/src/ProjectSettings/EditorBuildSettings.asset)
* [Packages/manifest.json](https://github.com/Nervelink/kings-origin/blob/main/src/Packages/manifest.json)
* [AGENTS.md](https://github.com/Nervelink/kings-origin/blob/main/AGENTS.md)
