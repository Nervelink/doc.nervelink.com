# Integraciones y herramientas (/docs/kings-origin/v1/integraciones-y-herramientas)



## Steam [#steam]

El proyecto integra Steam mediante Steamworks.NET y crea `SteamManager` durante el arranque de Alexandria. El código de aplicación contiene operaciones de logros, leaderboards y presencia.

La presencia se actualiza en función del estado del juego, por ejemplo menú, exploración o mazmorra. La implementación de Alexandria debe seguir siendo el punto de coordinación; evita distribuir llamadas directas al SDK por todas las clases de gameplay.

No copies claves, tokens ni identificadores privados de configuración a documentación o ejemplos.

## Discord [#discord]

Alexandria crea `DiscordManager` como componente persistente. El trayecto actualiza el estado de presencia con información del día y la partida. Encapsula en DiscordManager las llamadas del SDK y contempla el caso en que el servicio no esté disponible.

La ausencia de Discord no debe confundirse con un fallo del estado de juego.

## Analíticas y Cronista [#analíticas-y-cronista]

La inicialización de aplicación configura el módulo de analítica y registra el inicio del juego. `Cronista` mantiene datos analíticos internos y recibe actualizaciones durante el recorrido y la progresión.

No documentes tokens, claves o payloads privados. Para modificar eventos, inspecciona el nombre y la estructura de las propiedades en el código antes de alterar su significado.

## Argos [#argos]

Argos es el sistema de informes y feedback del proyecto. Su implementación incluye utilidades para recopilar información y conectar el flujo de reporte con servicios externos. La integración no forma parte del bucle de combate; mantén su lógica encapsulada y evita enviar datos sensibles o credenciales en los informes.

## Nix [#nix]

Nix es una terminal de comandos de NerveLink integrada en el proyecto. Alexandria carga su prefab desde `Resources/Nix/NixTerminal`.

La infraestructura de Nix incluye análisis de comandos, argumentos tipados, registro de comandos, ayuda, sugerencias e interfaz de terminal. Los sistemas del juego pueden exponer comandos para consultar o ejecutar operaciones; esos comandos deben delegar en el sistema propietario en vez de duplicar sus reglas.

## Herramientas de editor [#herramientas-de-editor]

`Assets/NerveLink/Editor` contiene herramientas de configuración, registro, Nix y gestión de paquetes. El ensamblado de editor propio es `Nvl.Editor`.

Las herramientas de editor no deben convertirse en dependencias runtime del juego. Conserva su separación y comprueba las restricciones de plataforma de cualquier código que se comparta entre editor y build.

## Validación de integraciones [#validación-de-integraciones]

Prueba el comportamiento con el servicio disponible, sin cliente instalado, sin conexión y ante fallos de inicialización. No ejecutes llamadas de producción en pruebas automáticas. Comprueba las dependencias nativas y las plataformas soportadas antes de actualizar SDKs.

## Fuentes [#fuentes]

* [Alexandria.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Sistemas/Alexandria.cs)
* [NerveLink/Nucleo](https://github.com/Nervelink/kings-origin/tree/main/src/Assets/NerveLink/Nucleo)
* [NerveLink/Editor](https://github.com/Nervelink/kings-origin/tree/main/src/Assets/NerveLink/Editor)
* [Packages/manifest.json](https://github.com/Nervelink/kings-origin/blob/main/src/Packages/manifest.json)
