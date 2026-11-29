# Requisitos y limitaciones (/docs/nvh/v1/requisitos)



# Requisitos y limitaciones [#requisitos-y-limitaciones]

Esta página separa el entorno observado en el repositorio de las condiciones que debes comprobar al utilizar Nvh en otro equipo.

## Entorno del repositorio [#entorno-del-repositorio]

| Elemento     | Valor actual                   |
| ------------ | ------------------------------ |
| Unity Editor | 7000.0.0a20 (Unity 7 Alpha 20) |
| Proyecto     | Directorio `src/`              |
| Interfaz     | Unity Editor IMGUI             |
| Git          | Ejecutable externo `git`       |

<Callout title="Compatibilidad" type="warn">
  La versión declarada es la del proyecto de desarrollo. No equivale a una matriz de compatibilidad certificada para todas las versiones de Unity, Git y sistemas operativos.
</Callout>

## Dependencias del entorno [#dependencias-del-entorno]

<Cards>
  <Card title="Unity Editor" href="#unity-editor">
    Nvh utiliza APIs del Editor, AssetDatabase e importadores.
  </Card>

  <Card title="Git" href="#git">
    Las operaciones Git se ejecutan mediante un proceso externo.
  </Card>

  <Card title="Fuentes y credenciales" href="#fuentes-y-credenciales">
    El acceso a repositorios depende de la configuración Git del usuario.
  </Card>
</Cards>

## Unity Editor [#unity-editor]

Nvh utiliza APIs de `UnityEditor`, `AssetDatabase` y el importador de UnityPackage. Es una herramienta del Editor, no una biblioteca de runtime destinada a ejecutarse en una build del juego.

La versión se obtiene de `src/ProjectSettings/ProjectVersion.txt`. Comprueba ese archivo antes de afirmar compatibilidad con otra versión.

## Git [#git]

Las operaciones se ejecutan mediante el ejecutable externo Git, que debe estar disponible para el proceso del Editor. La clonación utiliza partial clone, Sparse Checkout y single branch. No se declara una versión mínima de Git en el repositorio; verifica que la versión instalada admita las opciones utilizadas.

### Fuentes y credenciales [#fuentes-y-credenciales]

Las credenciales y permisos de acceso a repositorios privados corresponden a la configuración Git del usuario. Nvh no almacena directamente contraseñas o tokens de GitHub.

<Tabs items="['Repositorio accesible', 'Repositorio privado']">
  <Tab value="Repositorio accesible">
    Comprueba que la URL, la rama y el directorio interno existan y que Git pueda acceder a ellos desde el equipo.
  </Tab>

  <Tab value="Repositorio privado">
    Comprueba que la cuenta o credencial configurada en Git tenga acceso de lectura para instalar y actualizar, y los permisos necesarios para publicar.
  </Tab>
</Tabs>

## Limitaciones funcionales [#limitaciones-funcionales]

| Área          | Comportamiento actual                                                                                    |
| ------------- | -------------------------------------------------------------------------------------------------------- |
| Rutas Git     | Las rutas lógicas deben comenzar por `Assets/`.                                                          |
| UnityPackage  | Se espera `<paqueteID>.unitypackage` dentro del directorio configurado en la fuente.                     |
| Dependencias  | Deben estar instaladas, activas y en una versión suficiente; no se instalan automáticamente.             |
| Activación    | Cambia el estado registrado; no habilita ni deshabilita ensamblados, archivos o símbolos de compilación. |
| Actualización | Requiere una versión del catálogo estrictamente superior a la instalada.                                 |
| Desarrollo    | Es persistente y no debe tratarse como caché descartable.                                                |

## Comprobaciones previas [#comprobaciones-previas]

<div className="fd-steps">
  <div className="fd-step">
    ### Verificar Unity \[step] [#1-verificar-unity-step]

    Abre el proyecto con la versión declarada o con una versión cuya compatibilidad hayas probado.
  </div>

  <div className="fd-step">
    ### Verificar Git \[step] [#2-verificar-git-step]

    Ejecuta `git --version` y comprueba que Git esté disponible para el proceso del Editor.
  </div>

  <div className="fd-step">
    ### Verificar acceso \[step] [#3-verificar-acceso-step]

    Prueba que el equipo puede acceder a cada fuente remota con las credenciales previstas.
  </div>

  <div className="fd-step">
    ### Revisar rutas y dependencias \[step] [#4-revisar-rutas-y-dependencias-step]

    Comprueba que las rutas declaradas pertenecen al producto, no se solapan con otros productos y que las dependencias satisfacen las versiones mínimas.
  </div>

  <div className="fd-step">
    ### Probar en un entorno seguro \[step] [#5-probar-en-un-entorno-seguro-step]

    Realiza la primera instalación, actualización y desinstalación en un proyecto de desarrollo o sobre una copia de seguridad.

    <Callout title="Diferencia de capitalización en la ruta del catálogo" type="warn">
      En el árbol versionado el asset aparece bajo `Assets/NerveLink/Nvh/Datos/CatalogoPaquetes.asset`, mientras que `RutasNervhub.RUTA_CATALOGO` y la ruta de creación del almacenamiento utilizan `Assets/Nervelink/Nvh/Datos`. Windows normalmente no distingue estas escrituras, pero un sistema de archivos sensible a mayúsculas sí. Esta discrepancia debe corregirse antes de considerar validada esa compatibilidad.
    </Callout>
  </div>
</div>
