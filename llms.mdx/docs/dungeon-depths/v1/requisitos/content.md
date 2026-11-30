# Requisitos y entorno (/docs/dungeon-depths/v1/requisitos)



## Versión del proyecto [#versión-del-proyecto]

La revisión de referencia declara **Unity 6000.4.9f1** en:

`src/ProjectSettings/ProjectVersion.txt`

Comprueba siempre ese archivo antes de actualizar la documentación o recomendar una versión distinta. No deduzcas la versión instalada a partir de documentación antigua, capturas o metadatos de paquetes.

## Proyecto Unity [#proyecto-unity]

La raíz del proyecto Unity está en `src/`. Para trabajar con el código, abre esa carpeta con la versión declarada en ProjectVersion.txt.

El proyecto utiliza paquetes oficiales de Unity y dependencias de terceros. La lista vigente se encuentra en:

* `src/Packages/manifest.json`
* `src/Packages/packages-lock.json`

Consulta ambos archivos cuando una tarea dependa de la versión exacta de UniTask, Steamworks.NET, URP, Input System u otra biblioteca. No mantengas una lista paralela de versiones que pueda quedarse obsoleta.

## Sistemas del ecosistema [#sistemas-del-ecosistema]

| Sistema | Función en el proyecto                                    |
| ------- | --------------------------------------------------------- |
| Pandora | Juego y módulos de lógica, datos, recursos y Editor.      |
| Nvs     | Infraestructura compartida del ecosistema Nerve Link.     |
| Nix     | Terminal integrada y herramientas de comandos.            |
| Eco/Red | NetCode integrado para sesiones y objetos de red.         |
| Hestia  | Persistencia de configuración, progreso y ranuras.        |
| Atenea  | Acceso runtime a las bases de datos principales de juego. |

Que un sistema esté dentro del mismo proyecto Unity no significa que pertenezca a la lógica de Dungeon Depths. Revisa la frontera y el namespace antes de modificarlo.

## Repositorios relacionados [#repositorios-relacionados]

* [Dungeon Depths](https://github.com/Nervelink/dungeon-depths): proyecto de juego y revisión integrada.
* [Nvs](https://github.com/Nervelink/nvs): infraestructura común.
* [Nix](https://github.com/Nervelink/nix): terminal.
* [Eco](https://github.com/Nervelink/eco): repositorio propio del sistema NetCode.
* [TNet upstream](https://github.com/tasharen/tnet): origen de la arquitectura base de Eco/Red.

**La implementación integrada en Dungeon Depths es la referencia para el comportamiento del juego.** Los repositorios Nvs, Nix y Eco pueden tener diferencias respecto a las copias incluidas. Contrasta las revisiones antes de sincronizar código.
