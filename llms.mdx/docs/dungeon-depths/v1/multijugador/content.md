# Multijugador y autoridad (/docs/dungeon-depths/v1/multijugador)



## Eco/Red y su linaje [#ecored-y-su-linaje]

El código integrado de red se encuentra en `src/Assets/NerveLink/Red/`. Eco/Red nació como fork de TNet 3 y ha evolucionado durante años con cambios propios de organización, contratos y comportamiento.

TNet upstream sigue activo. No debe describirse como abandonado ni como una referencia normativa para la API de Eco. Sirve para comprender el origen y comparar conceptos. El código integrado en Dungeon Depths determina el comportamiento que ejecuta el juego.

* [Eco de Nerve Link](https://github.com/Nervelink/eco)
* [TNet upstream](https://github.com/tasharen/tnet)

La copia integrada puede diferir tanto del repositorio de Eco como del upstream. Comprueba las revisiones antes de trasladar cambios.

## SesionRed [#sesionred]

La lógica específica de la partida vive en:

`Pandora/Logica/Nucleo/Core/Componentes/Red/SesionRed.cs`

SesionRed coordina solicitudes, validaciones, construcción, mejoras, habilidades, sincronizaciones, oleadas, creación de unidades, dianas y efectos visuales. No debe confundirse con Eco: Eco proporciona la infraestructura de red y SesionRed aplica reglas del juego.

## Autoridad del host [#autoridad-del-host]

El host ejecuta operaciones que necesitan autoridad de partida. La implementación utiliza comprobaciones como:

```csharp
Eco.EstaAlojando(Partida.CANAL_SALA)
```

Antes de aceptar una operación, comprueba la entidad, el jugador propietario, el estado de construcción, los datos necesarios y las condiciones del tablero. Que una solicitud haya llegado por red no la hace válida.

## RMR y RCR [#rmr-y-rcr]

La integración usa las operaciones de Eco:

* **RMR:** invoca un método remoto registrado.
* **RCR:** crea un objeto de red en los participantes del canal.
* **Set/Sync:** replica cambios de estado mediante el contrato del objeto.

No uses las siglas históricas de TNet como si fueran los nombres de la API actual. Tampoco copies ejemplos de TNet por sustitución mecánica de nombres.

## Ejemplo: construcción [#ejemplo-construcción]

La construcción ilustra la diferencia entre petición, autoridad y creación replicada:

1. Constructor inicia la previsualización y solicita un fantasma.
2. El host comprueba el área, ocupación, reservas, núcleo, presencia de enemigos/aliados y conectividad.
3. Al confirmar, registra la construcción pendiente, retira el fantasma y la añade a la cola.
4. La creación se distribuye mediante RCR.
5. CrearConstruccion resuelve el prefab, comprueba TorreBase, inicializa la entidad y registra su área.
6. El tablero recalcula los caminos.

No omitas el fantasma ni invoques directamente Instantiate desde el cliente para reemplazar el flujo de creación de red.

## Habilidades y estados [#habilidades-y-estados]

Las habilidades únicas de héroe solicitan el lanzamiento a SesionRed. El host comprueba el propietario, la existencia de la habilidad y su disponibilidad antes de ejecutar el comportamiento de servidor y sincronizar a los participantes.

TorreBase sincroniza defensa, estadísticas y estados alterados. Estos últimos se replican con su ID, duración restante y acumulaciones. Consulta [Héroes y habilidades](/docs/dungeon-depths/v1/heroes-y-habilidades) y [Estados alterados](/docs/dungeon-depths/v1/estados-alterados).

## Pruebas necesarias [#pruebas-necesarias]

Para cambios de red, distingue entre revisión estática y prueba ejecutada:

* Compilación del proyecto.
* Host local.
* Dos clientes.
* Rechazo de solicitudes inválidas.
* Desconexión y transición de canal.
* Creación y destrucción de objetos persistentes.
* Sincronización de habilidades, estados y estadísticas.

No afirmes que una prueba multijugador pasó si no se ejecutó.
