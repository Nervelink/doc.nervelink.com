# Arquitectura (/docs/dungeon-depths/v1/arquitectura)



## Estructura general [#estructura-general]

Dungeon Depths se organiza alrededor de Pandora y sus módulos de lógica. El proyecto también incluye infraestructura compartida de Nerve Link, recursos externos y herramientas de desarrollo.

```text
src/
├── Assets/
│   ├── Pandora/
│   │   ├── Datos/
│   │   ├── Logica/
│   │   │   ├── Motor/
│   │   │   └── Nucleo/
│   │   │       ├── Core/
│   │   │       ├── Editor/
│   │   │       └── Tests/
│   │   └── Recursos/
│   ├── NerveLink/
│   │   ├── Nvs/
│   │   ├── Nix/
│   │   └── Red/
│   ├── Contenido/
│   └── Plugins/
└── Packages/
```

La estructura concreta puede evolucionar. Inspecciona el árbol actual antes de asumir que una clase o carpeta sigue existiendo.

## Sistemas principales [#sistemas-principales]

### Alexandria: ciclo de vida [#alexandria-ciclo-de-vida]

Alexandria crea la raíz persistente de los sistemas antes de cargar la primera escena. Consume un proveedor de sistemas, crea las instancias en el orden de prioridad declarado, llama a Iniciar y conserva las instancias para apagarlas en orden inverso.

El proveedor integrado determina la lista efectiva; no presupongas que Alexandria hace por sí solo una búsqueda ilimitada de todos los tipos del ensamblado. El evento `eventoSistemasIniciados` se emite al completar el proceso. Los suscriptores tardíos deben consultar `Inicializado` antes de esperar ese evento.

Consulta [Sistemas e inicialización](/docs/dungeon-depths/v1/sistemas-de-inicializacion).

### Atenea: datos de juego [#atenea-datos-de-juego]

Atenea se encuentra en `Pandora/Logica/Nucleo/Core/Atenea/`. Se inicializa como sistema y carga `Resources/Atenea/Atenea`, que contiene AteneaDatos. Expone listas de modos, mapas, torres y héroes y permite obtener definiciones por ID.

Atenea no contiene toda la información serializada del juego. Algunos tipos, como las habilidades generales y los estados alterados, se resuelven desde assets propios.

### Cardinal y Ordinal: estado y utilidades [#cardinal-y-ordinal-estado-y-utilidades]

Cardinal mantiene estado global de juego, el registro de modos, la selección de héroe y torres, el mapeo de jugadores y ranuras, además de la abstracción de entrada. Cuando Rewired está disponible, utiliza sus mapas de entrada; en la configuración alternativa usa la entrada legacy de Unity.

Ordinal concentra utilidades de cursor y herramientas de diagnóstico. No es propietario del progreso persistente ni de las reglas de combate.

### Hestia: persistencia [#hestia-persistencia]

Hestia gestiona configuración, progreso global y datos de la ranura activa. Guarda y carga de forma asíncrona con UniTask y MemoryPack. Su modelo persistente se describe en [Persistencia y progresión](/docs/dungeon-depths/v1/persistencia-y-progresion).

### Núcleo de gameplay [#núcleo-de-gameplay]

El núcleo contiene, entre otros, tablero, áreas, torres, héroes, enemigos, oleadas, habilidades, estados alterados, secuencias, datos de partida y componentes de HUD.

Responsabilidades representativas:

| Componente                                 | Responsabilidad                                                   |
| ------------------------------------------ | ----------------------------------------------------------------- |
| TorreBase                                  | Runtime común de torres y héroes.                                 |
| TorreProyectil / TorreBarraca / TorreApoyo | Comportamientos específicos de defensas.                          |
| Constructor                                | Previsualización, detección y colocación de defensas.             |
| Tablero / Area                             | Ocupación, reservas, áreas y conectividad.                        |
| BuscadorCaminos                            | Rutas y distancias ponderadas para las unidades.                  |
| Oleadas                                    | Aparición, recuento y progresión del combate.                     |
| Enemigo / Aliado                           | Movimiento, emparejamiento, daño y defensa móvil.                 |
| MapaBase                                   | Ciclo de vida y resultado de la partida.                          |
| SesionRed                                  | Coordinación de la sesión y operaciones autoritativas de partida. |

Guías detalladas: [Tablero y rutas](/docs/dungeon-depths/v1/tablero-y-rutas), [Oleadas y unidades](/docs/dungeon-depths/v1/oleadas-y-unidades), [Combate y defensa](/docs/dungeon-depths/v1/combate-y-defensa) y [Modos, mapas y progresión](/docs/dungeon-depths/v1/modos-mapas-y-progresion).

### Eco/Red: comunicación [#ecored-comunicación]

El código integrado de red está en `src/Assets/NerveLink/Red/`. La lógica de juego que usa esa infraestructura se encuentra principalmente en `SesionRed`, además de los métodos de sincronización de entidades.

Eco/Red nació como fork de TNet 3 y ha evolucionado de forma sustancial. TNet upstream sigue teniendo actividad; el origen no define la API actual. La copia integrada de Dungeon Depths es la fuente de verdad para el comportamiento que ejecuta el juego. Consulta [Multijugador](/docs/dungeon-depths/v1/multijugador).

## Ciclo de una acción de juego [#ciclo-de-una-acción-de-juego]

Una acción puede recorrer varias capas:

1. La UI recibe una selección o entrada.
2. El componente de gameplay valida el contexto local y prepara la solicitud.
3. SesionRed envía la operación mediante Eco cuando la acción requiere autoridad o sincronización.
4. El host valida propietario, entidad, área y condiciones de partida.
5. La lógica runtime aplica el resultado.
6. Eco replica los cambios relevantes a los participantes.
7. La UI y los componentes visuales presentan el nuevo estado.
8. Hestia guarda el progreso persistente cuando corresponde.

No todas las acciones recorren todos los pasos. Sigue el flujo concreto antes de añadir eventos, sincronización o guardado.

## Sistemas externos y límites [#sistemas-externos-y-límites]

* Nvs aporta infraestructura compartida, no reglas específicas de torres.
* Nix aporta terminal y comandos de desarrollo, no el runtime de combate.
* Eco/Red gestiona red y objetos, mientras SesionRed aplica reglas específicas de la partida.
* Hestia persiste progreso, pero no es el propietario de las estadísticas runtime de TorreBase.
* Atenea proporciona datos; no reemplaza los componentes que ejecutan esos datos.
* Orfeo gestiona audio; no valida las reglas de una acción de gameplay.
* La UI presenta y solicita operaciones; el sistema responsable conserva la autoridad.

Evita mover lógica a otra capa sólo para reducir el número de llamadas. Mantén un propietario claro para cada estado.

## Más información [#más-información]

* [Sistemas e inicialización](/docs/dungeon-depths/v1/sistemas-de-inicializacion)
* [Integraciones y presentación](/docs/dungeon-depths/v1/integraciones-y-presentacion)
* [Requisitos y entorno](/docs/dungeon-depths/v1/requisitos)
