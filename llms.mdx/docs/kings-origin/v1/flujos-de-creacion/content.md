# Flujos de creación (/docs/kings-origin/v1/flujos-de-creacion)



## Antes de crear contenido [#antes-de-crear-contenido]

Primero identifica el tipo de contenido y el catálogo que lo contiene. Los modelos actuales son ScriptableObjects y se relacionan entre sí mediante referencias y valores `uID`.

Antes de crear o modificar assets:

1. revisa el tipo de datos y su menú `CreateAssetMenu`;
2. localiza el catálogo correspondiente y cómo Atenea lo expone;
3. comprueba los IDs y nombres ya utilizados;
4. inspecciona referencias a los assets existentes;
5. conserva GUID y archivos `.meta`;
6. comprueba claves de localización y prefabs requeridos.

## Crear una definición de sala [#crear-una-definición-de-sala]

El tipo `SalaDatos` dispone del menú `Pandora/Mazmorra/Salas/ + Nueva`.

Una definición incluye identidad, tipo de sala, elemento, alcance, valores, progresión, capacidades de aliados/enemigos, formaciones y efectos. Para incorporarla al juego, comprueba también el catálogo `Salas` y el asset de datos de referencia que Atenea carga.

No basta con crear el asset: si el catálogo no lo referencia, las consultas del runtime no lo encontrarán.

## Crear un mapa [#crear-un-mapa]

`MapaDatos` dispone del menú `Pandora/Mazmorra/Mapa`. Configura dimensiones, salas, posición del trono, entradas, cámara y expansiones conforme al modelo.

Después revisa el catálogo `Mapas` y la selección del mapa a través de `Ordinal.modo`. Valida el mapa en la escena `juego`, incluyendo los límites y la configuración de cámara.

## Crear una unidad [#crear-una-unidad]

`UnidadDatos` describe identidad, nivel, rango, atributos, tipo de ataque, tipo de unidad, habilidades, objeto visual y parámetros de ataque.

Si la unidad participa en ataques a distancia de salas, comprueba además velocidad de ataque, forma y alcance, proyectil, dirección, efecto, cantidad de objetivos y radio. Revisa también las referencias a prefabs y los datos visuales.

Añade el asset al catálogo `Unidades` y valida la instanciación mediante las rutas que utilizan `Unidades.Obtener` o `SeleccionarUnidadAleatoria`.

## Crear una habilidad o un estado [#crear-una-habilidad-o-un-estado]

`HabilidadDatos` dispone del menú `Pandora/Unidades/Habilidad/ + Nueva`. Revisa coste, tipo de objetivo, elemento, rol, escala, efecto asociado, prefabs y audio.

Los efectos de estado derivan de `EfectoEstadoDatos`. Debes implementar su clase concreta cuando se requiera comportamiento propio, y configurar activación, cargas, política de acumulación y restricciones.

Registra el contenido en el catálogo correspondiente expuesto por Atenea y añade las claves de I2 Localization necesarias. No asumas que un asset se vuelve seleccionable sólo por existir.

## IDs y localización [#ids-y-localización]

* No reutilices `uID` de otro contenido.
* Conserva los IDs de assets que ya estén referenciados por partidas o datos serializados.
* Mantén los patrones de claves de localización definidos por cada modelo.
* No renombres claves de I2 sin actualizar todas sus tablas y consumidores.
* Comprueba los clones runtime y evita modificar el asset original de forma accidental.

## Validación final [#validación-final]

Para cada contenido nuevo:

* comprueba que aparece en su catálogo;
* revisa sus referencias a otros ScriptableObjects;
* valida prefab, sprite, audio y localización;
* prueba selección, instanciación y uso desde el runtime;
* revisa tanto el flujo normal como datos incompletos o referencias nulas;
* abre las escenas afectadas en Unity y comprueba la consola.

La documentación de este flujo describe los modelos y catálogos observados; los pasos exactos de edición en Inspector dependen de las propiedades actuales del asset y no deben inventarse.

## Fuentes [#fuentes]

* [Atenea.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Sistemas/Atenea.cs)
* [SalaDatos.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Mazmorra/Datos/SalaDatos.cs)
* [MapaDatos.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Mazmorra/Datos/MapaDatos.cs)
* [UnidadDatos.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Unidades/Datos/UnidadDatos.cs)
* [HabilidadDatos.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Unidades/Datos/HabilidadDatos.cs)
* [EfectoEstadoDatos.cs](https://github.com/Nervelink/kings-origin/blob/main/src/Assets/Pandora/Logica/Nucleo/Unidades/Datos/EfectoEstadoDatos.cs)
