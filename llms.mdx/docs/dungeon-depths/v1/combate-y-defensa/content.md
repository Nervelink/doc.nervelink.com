# Combate, estadísticas y defensa (/docs/dungeon-depths/v1/combate-y-defensa)



## Entidades de combate [#entidades-de-combate]

Torres, héroes, enemigos y aliados comparten parte del modelo de atributos, estadísticas y defensa. TorreBase es la base runtime de las defensas y héroes; UnidadBase es la base de las unidades móviles que combaten en el mapa.

Cada entidad inicializa sus datos a partir de su definición y crea estructuras runtime. No todas las categorías usan exactamente el mismo conjunto de estadísticas ni la misma inicialización: revisa los overloads de TorreBase y UnidadBase antes de añadir una propiedad.

Referencias principales:

* [TorreBase.cs](https://github.com/Nervelink/dungeon-depths/blob/master/src/Assets/Pandora/Logica/Nucleo/Core/Componentes/Torres/TorreBase.cs)
* [UnidadBase.cs](https://github.com/Nervelink/dungeon-depths/blob/master/src/Assets/Pandora/Logica/Nucleo/Core/Componentes/Unidades/UnidadBase.cs)
* [CalculadorDerivadas.cs](https://github.com/Nervelink/dungeon-depths/blob/master/src/Assets/Pandora/Logica/Nucleo/Core/Componentes/Utilidades/CalculadorDerivadas.cs)

## Atributos y estadísticas [#atributos-y-estadísticas]

Los atributos fundamentales de una entidad son:

* Fuerza.
* Vitalidad.
* Destreza.
* Agilidad.
* Magia.

Atributos conserva valores base y modificadores. CalculadorDerivadas transforma los atributos en estadísticas que dependen del Arquetipo. Entre los perfiles definidos están los arquetipos de héroe (rango, tanque, mago y variantes) y los perfiles de torre (rango, barraca, área, apoyo y mágico, normales o especializados).

No existe una fórmula universal que deba copiarse desde una torre a un héroe. CalculadorDerivadas contiene cálculos específicos por arquetipo. Al añadir una entidad, selecciona el perfil adecuado y valida sus estadísticas derivadas dentro del juego.

EstadisticasBase almacena valores numéricos y fórmulas de dados, además de modificadores de estadísticas y de propiedades. Los modificadores pueden asociarse a una fuente para retirarlos más adelante sin eliminar contribuciones de otros sistemas.

## Fórmula de ataque [#fórmula-de-ataque]

El ataque usa FormulaDados: número de dados, caras y bonificador. En runtime, Estadisticas.TirarAtaque genera el valor utilizado por el atacante.

La clase CalculadorCombate aplica un multiplicador según el tipo de ataque y el tipo de defensa del objetivo. La tabla implementada es:

| Ataque \ Defensa | Normal | Ligera | Media | Pesada | Guardiana | Divina |
| ---------------- | -----: | -----: | ----: | -----: | --------: | -----: |
| Normal           |      1 |      1 |   1,5 |      1 |      0,75 |    0,5 |
| Perforante       |      1 |      2 |  0,75 |    0,5 |      0,75 |    0,5 |
| Mágico           |      1 |   1,25 |  0,75 |      2 |       0,5 |    0,5 |
| Guardián         |      1 |      1 |     1 |      1 |         1 |   0,75 |
| Divino           |      1 |      1 |     1 |      1 |         1 |      1 |

Los nombres del enum TipoAtaque son Normal, Perforante, Magico, Guardian y Divino. Los nombres de TipoDefensa son Normal, Ligera, Media, Pesada, Guardian y Divino. Los valores de la tabla son multiplicadores de daño, no porcentajes de reducción.

## Orden de resolución del daño [#orden-de-resolución-del-daño]

En UnidadBase, RecibirDps solo procesa daño cuando la entidad no está muerta, la instancia es el anfitrión y Defensa está inicializada. Primero se aplica el multiplicador de CalculadorCombate y luego DefensaEntidad resuelve el daño recibido.

El flujo de DefensaEntidad.RecibirDaño es:

1. Rechaza daño si la salud ya está agotada.
2. Pasa el daño por SistemaDefensivo.ProcesarDaño.
3. Resta el daño absorbido por las protecciones.
4. Aplica la mitigación de armadura al daño restante.
5. Aplica el daño final a Salud.
6. Emite el evento alRecibirDaño con el ResultadoDaño.

La armadura es una reducción porcentual acotada entre 0 y 1. Por ejemplo, 0,30 reduce un 30 % del daño que llega a la fase de armadura. No es un valor plano que se reste al ataque.

## Salud, escudo y barrera [#salud-escudo-y-barrera]

DefensaEntidad agrupa tres estructuras:

* Salud: puntos actuales, máximos, porcentaje y estado de vida.
* Protecciones: colección de capas que absorben daño.
* Mitigacion: valor de armadura que reduce el daño restante.

TipoProteccion define Ninguna, Escudo y Barrera. Escudo y Barrera no reciben todos los tipos de ataque:

| Protección | Tipos que puede absorber |
| ---------- | ------------------------ |
| Escudo     | Mágico y Divino          |
| Barrera    | Perforante y Divino      |

SistemaDefensivo ordena las protecciones por prioridad; un número menor representa una prioridad mayor. Procesa cada protección activa, absorbe hasta su valor actual y pasa el daño restante a la siguiente capa.

La protección almacena valor máximo, valor actual, prioridad y fuente. Puede restaurarse, actualizar su máximo o eliminarse por referencia de fuente. Esto permite que efectos temporales retiren su propia protección sin eliminar otras capas de la entidad.

RecibirDañoDirecto es un flujo distinto: aplica el daño directamente a Salud y omite protecciones y mitigación. No lo uses como sustituto del daño normal salvo que la mecánica requiera explícitamente ignorar ambas defensas.

## Selección de objetivos de torre [#selección-de-objetivos-de-torre]

TorreProyectil selecciona enemigos vivos que se encuentran en sus áreas de alcance y cumplen el filtro de objetivo de la torre. Los tipos de objetivo disponibles son:

| Tipo       | Criterio                                              |
| ---------- | ----------------------------------------------------- |
| MasCercano | Menor distancia entre áreas respecto a la torre.      |
| MasLejano  | Mayor distancia entre áreas respecto a la torre.      |
| MasVida    | Mayor salud actual.                                   |
| MenosVida  | Menor salud actual.                                   |
| Primero    | Menor distancia calculada hasta el objetivo del mapa. |
| Ultimo     | Mayor distancia calculada hasta el objetivo del mapa. |
| Barrera    | Mayor protección de tipo Barrera actual.              |
| Escudo     | Mayor protección de tipo Escudo actual.               |

Cuando hay empate, la implementación usa el ID de enemigo como segundo criterio para las opciones ordenadas. Primero y Ultimo consultan la distancia de BuscadorCaminos; no representan el orden de creación ni la distancia física a la torre.

El filtro de alcance de objetivo distingue Todos, Tierra y Aire. Comprueba el enum RangoObjetivo al crear o modificar una defensa aérea/terrestre.

## Proyectiles: trayectoria e impacto [#proyectiles-trayectoria-e-impacto]

La trayectoria define cómo se desplaza el proyectil; el impacto define qué hace cuando alcanza un objetivo. Son dos dimensiones distintas.

Trayectorias disponibles:

| TipoTrayectoria | Comportamiento                                       |
| --------------- | ---------------------------------------------------- |
| Directa         | Viaje recto al punto objetivo.                       |
| Parabolica      | Arco con corrección suave del destino.               |
| Curva           | Recorrido curvado.                                   |
| Perseguidora    | Corrige su trayectoria para perseguir al objetivo.   |
| Instantanea     | Resuelve el impacto inmediatamente.                  |
| RayoContinuo    | Mantiene un rayo durante un intervalo.               |
| CaidaVertical   | Cae desde arriba siguiendo la posición del objetivo. |
| Estatica        | Permanece en el origen y resuelve inmediatamente.    |

Tipos de impacto:

| TipoImpacto | Comportamiento configurado                            |
| ----------- | ----------------------------------------------------- |
| Unico       | Resuelve un único objetivo.                           |
| Explosion   | Afecta a objetivos dentro del radio.                  |
| Rebote      | Puede rebotar hacia otros objetivos.                  |
| Penetrante  | Permite continuar después de impactar.                |
| Cadena      | Salta entre objetivos.                                |
| Invocacion  | Genera una entidad, efecto o proyectiles adicionales. |

Proyectil también admite efectos adicionales mediante EfectoProyectil. La implementación concreta determina cómo se resuelven los objetivos golpeados y cuándo se aplica cada efecto.

## Sincronización [#sincronización]

El host resuelve el daño y la muerte. TorreBase y UnidadBase replican la información necesaria para mantener a los demás participantes alineados: salud, salud máxima, escudo, barrera, armadura, estadísticas derivadas, ataques, estados y presentaciones de habilidades.

No implementes una segunda resolución de daño en el cliente. El cliente puede mostrar el resultado recibido, pero no debe calcular un resultado alternativo que compita con la autoridad del host.

## Lista de comprobación [#lista-de-comprobación]

* Revisa el Arquetipo y el cálculo de estadísticas derivadas.
* Comprueba la fórmula de dados y sus bonificadores.
* Valida el multiplicador ataque/defensa.
* Prueba absorción de escudo y barrera con tipos compatibles e incompatibles.
* Comprueba el orden de las protecciones y su retirada por fuente.
* Comprueba armadura al 0 %, valores intermedios y 100 %.
* Distingue daño normal de daño directo.
* Prueba todos los objetivos y filtros tierra/aire.
* Prueba cada combinación de trayectoria e impacto que utilice el prefab.
