# Requisitos y limitaciones (/docs/nvh/v1/requisitos)



# Requisitos y limitaciones [#requisitos-y-limitaciones]

## Entorno del repositorio [#entorno-del-repositorio]

| Elemento     | Valor                          |
| ------------ | ------------------------------ |
| Unity Editor | 7000.0.0a20 (Unity 7 Alpha 20) |
| Proyecto     | Directorio `src/`              |
| Interfaz     | Unity Editor IMGUI             |
| Git          | Ejecutable externo `git`       |

La versión se obtiene de `src/ProjectSettings/ProjectVersion.txt`. Comprueba ese archivo antes de afirmar compatibilidad con otra versión.

## Unity Editor [#unity-editor]

Nvh utiliza APIs de `UnityEditor`, AssetDatabase y el importador de UnityPackage. Es una herramienta del Editor, no una biblioteca de runtime destinada a ejecutarse en una build del juego.

## Git [#git]

Las operaciones se ejecutan mediante el ejecutable externo Git, que debe estar disponible para el proceso del Editor. La clonación utiliza partial clone, Sparse Checkout y single branch. No se declara una versión mínima de Git en el repositorio; verifica que la versión instalada admita las opciones utilizadas.

Las credenciales y permisos de acceso a repositorios privados corresponden a la configuración Git del usuario. Nvh no almacena directamente contraseñas o tokens de GitHub.

## Limitaciones funcionales [#limitaciones-funcionales]

* Las rutas lógicas de los productos Git deben comenzar por `Assets/`.
* El método UnityPackage espera un archivo llamado `<paqueteID>.unitypackage` dentro del directorio configurado en la fuente.
* Las dependencias deben estar instaladas, activas y en una versión suficiente; no se instalan automáticamente.
* Activar y desactivar cambia el estado registrado, pero no habilita ni deshabilita ensamblados, archivos o símbolos de compilación.
* La actualización requiere una versión del catálogo estrictamente superior a la instalada.
* El repositorio de Desarrollo es persistente y no debe tratarse como caché descartable.
* No existe en el repositorio una matriz de compatibilidad certificada para todas las combinaciones de Unity, Git y sistema operativo.

## Diferencia de capitalización en la ruta del catálogo [#diferencia-de-capitalización-en-la-ruta-del-catálogo]

<Callout title="Compatibilidad en sistemas sensibles a mayúsculas" type="warn">
  En el árbol versionado el asset aparece bajo `Assets/NerveLink/Nvh/Datos/CatalogoPaquetes.asset`, mientras que `RutasNervhub.RUTA_CATALOGO` y la ruta de creación del almacenamiento utilizan `Assets/Nervelink/Nvh/Datos`. Windows normalmente no distingue estas escrituras, pero un sistema de archivos sensible a mayúsculas sí. Esta discrepancia debe corregirse antes de considerar validada esa compatibilidad.
</Callout>

## Comprobaciones previas [#comprobaciones-previas]

1. Abre el proyecto con la versión de Unity declarada o una versión cuya compatibilidad hayas probado.
2. Comprueba `git --version` y que Git esté disponible para el Editor.
3. Verifica el acceso a las fuentes remotas.
4. Revisa las rutas declaradas y que no se solapen con contenido de otros productos.
5. Prueba las operaciones en un proyecto de desarrollo o una copia de seguridad.
