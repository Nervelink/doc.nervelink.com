# Datos y contenido (/docs/dungeon-depths/v1/datos-y-contenido)



## Atenea y sus referencias [#atenea-y-sus-referencias]

Las clases principales están en:

* `Pandora/Logica/Nucleo/Core/Atenea/Atenea.cs`
* `Pandora/Logica/Nucleo/Core/Atenea/AteneaDatos.cs`
* `Pandora/Datos/Nucleo/Resources/Atenea/Atenea.asset`

Atenea carga el asset principal desde Resources y expone las listas de modos, mapas, torres y héroes. Antes de crear un ScriptableObject, determina cómo se descubre: referencia directa, lista de Atenea, Resources.Load o Resources.LoadAll.

No presupongas que todos los datos nuevos se registran en AteneaDatos. EstadoAlteradoDatos, por ejemplo, tiene búsqueda propia por ID dentro de Resources/EstadosAlterados.

## Tipos de contenido habituales [#tipos-de-contenido-habituales]

| Contenido             | Definición / carpeta                              |
| --------------------- | ------------------------------------------------- |
| Torres                | TorreDatos y Resources/Torres/                    |
| Héroes                | HeroeDatos y Resources/Heroes/                    |
| Habilidades generales | HabilidadDatos y Resources/Habilidades/           |
| Estados alterados     | EstadoAlteradoDatos y Resources/EstadosAlterados/ |
| Modos                 | ModoDatosBase y derivados, Resources/Modos/       |
| Mapas                 | MapaDatos, Resources/Mapas/                       |
| Oleadas               | DatosOleada y Resources/Oleadas/                  |
| Secuencias            | SecuenciaDatos y Resources/Secuencias/            |

La tabla indica el modelo de contenido observado; comprueba el árbol y el mecanismo de carga antes de crear assets.

## IDs, rutas y nombres [#ids-rutas-y-nombres]

Los IDs y las rutas pueden ser utilizados por datos serializados, UI, localización y mensajes de red. Antes de añadir contenido:

1. Busca el ID y comprueba que no esté utilizado.
2. Identifica si el ID es local a la colección o se usa en red/persistencia.
3. Comprueba las referencias de progresión y desbloqueo.
4. Verifica los nombres de Resources que consume el runtime.
5. Comprueba que las claves de I2 Localization existen en los idiomas soportados.
6. Conserva .meta y GUID de todos los assets enlazados.

No renombres un asset de Resources suponiendo que Unity actualiza rutas almacenadas como string.

## Prefabs y componentes [#prefabs-y-componentes]

Distingue:

* Prefab final de torre/héroe.
* Prefab de plantilla utilizado en la previsualización.
* Prefab de proyectil.
* Prefab de unidad de barraca o aliado.
* Recursos de presentación: VFX, audio, animación e iconos.

Comprueba los componentes requeridos por el código, especialmente TorreBase o su derivado, y las referencias serializadas del prefab.

## Modo de trabajo recomendado [#modo-de-trabajo-recomendado]

Utiliza los inspectores personalizados existentes cuando estén disponibles. TorreDatosInspector, HeroeDatosInspector y HabilidadDatosEditor incorporan lógica de presentación y edición que no debe duplicarse en scripts auxiliares.

Un asset creado no está integrado hasta que Atenea o el mecanismo de carga correspondiente lo encuentre, sus referencias sean válidas y el runtime pueda construir su instancia.
