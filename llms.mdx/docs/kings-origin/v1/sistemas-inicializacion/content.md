# Sistemas e inicialización (/docs/kings-origin/v1/sistemas-inicializacion)



## Alexandria: punto de entrada [#alexandria-punto-de-entrada]

`Pandora.Alexandria` es un `MonoBehaviour` creado antes de cargar la primera escena mediante `RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.BeforeSceneLoad)`.

El método estático `CargaInicial()` crea un GameObject llamado `Alexandria` y le añade el componente. En `Awake`, Alexandria:

1. establece la instancia estática `Alexandria.I` si todavía no existe;
2. destruye el objeto duplicado si ya existe otra instancia;
3. se conserva entre escenas mediante `DontDestroyOnLoad`;
4. registra los eventos de salida, carga de escena y localización;
5. ejecuta `Init()`;
6. aplica los ajustes tipográficos iniciales.

En `Start()` normaliza el cursor y lo bloquea para el estado inicial de aplicación.

Código: [Alexandria.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Sistemas/Alexandria.cs).

## Orden de creación [#orden-de-creación]

`Init()` crea los sistemas explícitamente. No es un descubrimiento automático de tipos ni un registro genérico de todos los componentes del proyecto.

| Orden | Sistema        | Forma de creación                                                             |
| ----: | -------------- | ----------------------------------------------------------------------------- |
|     1 | Cardinal       | GameObject y `AddComponent<Cardinal>()`; después `Inicializar()`.             |
|     2 | Ordinal        | GameObject y `AddComponent<Ordinal>()`; después `Inicializar()`.              |
|     3 | Hestia         | GameObject y `AddComponent<Hestia>()`; se asigna `Hestia.I`.                  |
|     4 | Eco            | GameObject y `AddComponent<Eco>()`.                                           |
|     5 | Hermes         | Prefab cargado desde `Resources/Utiles/Hermes`; se instancia y se inicializa. |
|     6 | Atenea         | GameObject y `AddComponent<Atenea>()`; después `Inicializar()`.               |
|     7 | Lumen          | Prefab cargado desde `Resources/Utiles/Lumen`.                                |
|     8 | SteamManager   | GameObject y `AddComponent<SteamManager>()`.                                  |
|     9 | DiscordManager | GameObject y `AddComponent<DiscordManager>()`.                                |
|    10 | Cronista       | GameObject y `AddComponent<Cronista>()`; después `Inicializar()`.             |
|    11 | AFPSCounter    | Prefab cargado desde `Resources/Utiles/FPS`; queda desactivado inicialmente.  |
|    12 | Nix            | Prefab cargado desde `Resources/Nix/NixTerminal`.                             |
|    13 | Argos          | Prefab cargado desde `Resources/Argos/Argos`.                                 |

Al final, Alexandria inicializa el módulo de analítica, registra el evento de inicio, asigna un Lord auxiliar a Ordinal y solicita a Hestia la carga de los datos persistidos.

El orden es un contrato práctico: algunos componentes consultan instancias creadas anteriormente. No lo reordenes sin revisar las referencias y el momento en que cada sistema consume los datos.

## Responsabilidades [#responsabilidades]

### Cardinal [#cardinal]

`Cardinal` expone configuración, mejoras y datos previos al inicio de una mazmorra. También mantiene referencias de acceso a `Mazmorra` y `Trayecto`, que obtiene de la escena cuando todavía no tiene una referencia en caché.

### Ordinal [#ordinal]

`Ordinal` contiene el objeto `modo`, el registro de la ejecución, el Lord seleccionado y diversos valores de economía, costes y multiplicadores. Es el estado de reglas de una ejecución; no reemplaza la persistencia de Hestia.

### Atenea [#atenea]

`Atenea.Inicializar()` establece `Atenea.I` y carga el asset `Resources/Atenea` como `DatosReferenciados`. A partir de ese asset expone los catálogos de mapas, salas, unidades, Lords, habilidades y otros contenidos.

### Hestia [#hestia]

Hestia se crea antes de Atenea, pero su carga de datos se solicita al final de `Init()`, cuando el resto de los sistemas principales ya se han creado. La carga es asíncrona; no asumas que los datos persistidos están disponibles inmediatamente después de llamar a `Cargar()`. Consulta `ArchivoCargado` cuando el flujo dependa de la finalización.

### Eco, Hermes y Lumen [#eco-hermes-y-lumen]

Eco administra audio; Hermes se instancia desde un prefab de Resources y gestiona la navegación/transición; Lumen proporciona descripciones emergentes. Su contenido serializado y sus referencias de escena deben conservarse al modificar prefabs.

### Steam, Discord, Cronista, Nix y Argos [#steam-discord-cronista-nix-y-argos]

Son componentes auxiliares inicializados desde Alexandria. No son propietarios de las reglas principales de mazmorra, unidades o combate. Encapsula las llamadas a sus integraciones en los componentes que ya las gestionan.

## Reglas al añadir sistemas [#reglas-al-añadir-sistemas]

* Comprueba primero si la responsabilidad pertenece a un sistema existente.
* Si el componente debe persistir, revisa su creación y destrucción junto a Alexandria.
* No crees una segunda instancia de Cardinal, Ordinal, Atenea o Hestia desde una escena.
* No dependas de que un prefab de Resources exista sin comprobar su ruta y referencias.
* Libera eventos, corutinas, tweens y recursos al destruir o sustituir componentes.
* Valida tanto el arranque desde `main` como la entrada a `juego` y el cambio posterior de escena.

## Fuentes [#fuentes]

* [Alexandria.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Sistemas/Alexandria.cs)
* [Atenea.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Sistemas/Atenea.cs)
* [Hestia.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Sistemas/Hestia.cs)
