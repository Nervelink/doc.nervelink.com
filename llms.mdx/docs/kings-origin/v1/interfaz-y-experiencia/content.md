# Interfaz y experiencia (/docs/kings-origin/v1/interfaz-y-experiencia)



## Interfaz de juego [#interfaz-de-juego]

La interfaz de Kings Origin se encuentra principalmente en `src/Assets/Pandora/Logica/UI` y utiliza Unity UI/UGUI junto con TextMeshPro. La estructura incluye HUD, paneles, selectores, notificaciones, información de niveles y componentes comunes.

Las escenas y prefabs contienen referencias serializadas hacia estos componentes. Al modificar la jerarquía de un Canvas, un panel o un prefab, comprueba los enlaces de Inspector y sus consumidores antes de reordenar objetos.

## Separación entre UI y lógica [#separación-entre-ui-y-lógica]

La interfaz presenta información y solicita operaciones; no debe convertirse en propietaria de las reglas de combate, progresión o economía.

* Para la información del contenido, consulta los datos expuestos por Atenea.
* Para el modo, los costes y los modificadores, consulta Ordinal.
* Para el estado global, la configuración y las mejoras, consulta Cardinal.
* Para la mazmorra y las unidades, utiliza los componentes runtime correspondientes.
* Para las operaciones de persistencia, delega en Hestia.

Evita duplicar cálculos de coste, objetivos, daño o desbloqueo dentro de callbacks de UI.

## Localización [#localización]

I2 Localization está integrado en el proyecto. El código consulta traducciones mediante `LocalizationManager.GetTranslation` y utiliza componentes `Localize` en la interfaz.

Los modelos de mapas, salas, habilidades y efectos construyen claves desde el identificador de contenido. Conserva las claves existentes y mantén sincronizadas las tablas de idiomas al añadir contenido.

Alexandria se suscribe a `LocalizationManager.OnLocalizeEvent` y vuelve a aplicar ajustes tipográficos cuando cambia el idioma. El sistema agrupa ajustes de tipografía por idioma; por tanto, un cambio de localización puede afectar al espaciado y a los márgenes de los textos.

## Audio y animación [#audio-y-animación]

Eco es el sistema central de audio. Los flujos de trayecto y de jornada seleccionan música para distintos tipos de encuentro mediante Eco, mientras que los datos de habilidades y unidades pueden asociar clips de audio.

DOTween y otros recursos visuales participan en transiciones, animaciones y feedback. Al añadir una secuencia, vincula su ciclo de vida al componente que la crea y evita que un tween continúe después de destruir o desactivar la pantalla o unidad correspondiente.

## Lumen y Nix [#lumen-y-nix]

Lumen gestiona descripciones emergentes y tooltips. No lo confundas con Nix: Nix es la terminal de comandos de NerveLink y tiene su propia UI.

La presentación de Nix pertenece a la infraestructura compartida, no al HUD ni a los paneles de gameplay de Pandora.

## Revisión visual [#revisión-visual]

Valida los cambios en Unity con:

* ambas escenas principales;
* resoluciones y escalas distintas;
* textos largos y todos los idiomas admitidos;
* estados normal, seleccionado, bloqueado, error y confirmación;
* navegación mediante los dispositivos de entrada que soporte el proyecto;
* eventos, corutinas y tweens al cerrar o cambiar de panel.

## Fuentes [#fuentes]

* [UI de Pandora](https://github.com/Nervelink/kings-origin/tree/main/src/Assets/Pandora/Logica/UI)
* [Alexandria.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Sistemas/Alexandria.cs)
* [Eco.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Sistemas/Eco.cs)
* [Lumen.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Sistemas/Lumen.cs)
