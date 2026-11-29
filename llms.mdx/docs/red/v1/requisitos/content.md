# Requisitos y limitaciones (/docs/red/v1/requisitos)



# Requisitos y limitaciones [#requisitos-y-limitaciones]

Esta página define las condiciones que debes comprobar antes de construir gameplay dependiente de Eco. La implementación del repositorio `Nervelink/eco` es la fuente de verdad cuando exista una diferencia con ejemplos antiguos de TNet.

<Callout title="Alcance de Eco" type="info">
  El producto NetCode está delimitado por `src/Assets/NerveLink/Red/`. El proyecto Unity contiene también otros sistemas del ecosistema, como **Nvs, Nvh y Nix**. Son dependencias o integraciones externas: no forman parte del producto Eco ni se contabilizan como módulos de NetCode.
</Callout>

<Callout title="No asumas compatibilidad por herencia" type="warn">
  Que TNet documente una API no significa que Eco la exponga con el mismo nombre, ciclo de vida o restricciones.
</Callout>

## Versión de Unity del proyecto de referencia [#versión-de-unity-del-proyecto-de-referencia]

El proyecto incluido declara **Unity 7.0.0 Alpha 20** en `src/ProjectSettings/ProjectVersion.txt`:

```text
m_EditorVersion: 7000.0.0a20
```

Esto identifica la versión del proyecto de desarrollo. No constituye por sí solo una matriz de compatibilidad para todas las versiones de Unity ni garantiza que cada distribución de Eco funcione en cualquier Editor.

## Límites entre producto y entorno [#límites-entre-producto-y-entorno]

| Elemento                    | Relación con Eco                                                              | ¿Parte de NetCode? |
| --------------------------- | ----------------------------------------------------------------------------- | ------------------ |
| `src/Assets/NerveLink/Red/` | Implementación propia de red.                                                 | Sí                 |
| Nvs                         | Contratos e infraestructura base: `ISistema`, `IDGlobal`, logging y Cardinal. | No                 |
| Nix                         | API de terminal usada por comandos de diagnóstico incluidos en `Eco.cs`.      | No                 |
| Nvh                         | Gestión de productos desde Unity Editor.                                      | No                 |

Nvs y Nix son dependencias de código/integración de la revisión actual; Nvh es una herramienta externa de distribución. No incluyas sus APIs ni carpetas en el inventario de módulos de Eco.

## Matriz de integración [#matriz-de-integración]

<Tabs items="['Cliente', 'Servidor', 'Modo local']">
  <Tab value="Cliente">
    Requiere la parte cliente de Eco y sus dependencias externas declaradas para la versión integrada. El punto de acceso de alto nivel es `Eco`.
  </Tab>

  <Tab value="Servidor">
    Requiere `ServidorJuego`, configuración de persistencia y los transportes habilitados por la build objetivo.
  </Tab>

  <Tab value="Modo local">
    Puede combinar cliente y servidor dentro del mismo proceso para pruebas sin sockets. No sustituye una prueba de red real entre procesos.
  </Tab>
</Tabs>

## Transporte [#transporte]

<Tabs items="['TCP', 'UDP']">
  <Tab value="TCP">
    Es el transporte principal del cliente y proporciona el camino fiable de conexión y protocolo.
  </Tab>

  <Tab value="UDP">
    Es opcional y está pensado para determinados paquetes frecuentes o sensibles a latencia. Su uso depende de la plataforma y de la configuración compilada.
  </Tab>
</Tabs>

## Limitaciones del modelo [#limitaciones-del-modelo]

<Cards>
  <Card title="Canales">
    Son ámbitos lógicos, no conexiones físicas. Un cliente puede participar en varios simultáneamente.
  </Card>

  <Card title="Ownership">
    La visibilidad de un objeto no otorga autoridad para modificarlo.
  </Card>

  <Card title="Transiciones">
    Entrada a canales y cambios de nivel pueden dejar operaciones temporalmente pendientes.
  </Card>

  <Card title="Servidor local">
    El modo sin sockets no reproduce todas las condiciones de una conexión real entre procesos.
  </Card>
</Cards>

## Rendimiento [#rendimiento]

La red no debe modelarse como una extensión directa de `Update()`. Evalúa si el dato ha cambiado, la frecuencia de envío, los destinatarios y la autoridad. Los sistemas automáticos que utilizan reflexión, como `AutoSincronizar`, deben evaluarse con el perfil real de la aplicación.

## Seguridad y autoridad [#seguridad-y-autoridad]

Eco proporciona infraestructura de comunicación, no reglas de confianza de tu juego.

<Callout title="El servidor sigue siendo la autoridad crítica" type="error">
  No aceptes directamente desde el cliente valores que puedan decidir resultados importantes sin validación. Una RFC correctamente deserializada puede seguir siendo una petición inválida para tu juego.
</Callout>

## Escenas y canales [#escenas-y-canales]

El estado de red y el estado de Unity no son intercambiables. Una escena puede cambiar mientras un canal conserva identidad y estado lógico. Por eso los flujos de [cambio de nivel](/docs/red/v1/guias/cambiar-nivel) y [transferencia de objetos](/docs/red/v1/guias/transferir-objeto-canal) deben tratarse como operaciones coordinadas.

## Qué debe considerarse estable [#qué-debe-considerarse-estable]

| Parte                    | Recomendación                                                         |
| ------------------------ | --------------------------------------------------------------------- |
| API de alto nivel de Eco | Utilízala como contrato de gameplay de la versión integrada.          |
| Implementación interna   | Puede evolucionar; comprueba el código de la versión correspondiente. |
| Nvs, Nvh y Nix           | Dependencias/integraciones externas; no son módulos de Eco.           |
| TNet upstream            | Referencia histórica/comparativa.                                     |
| Ejemplos antiguos        | No utilizarlos como fuente normativa.                                 |
| DeepWiki                 | Útil para explorar, pero verifica contra el código de Eco.            |

## Checklist [#checklist]

1. Comprueba la versión de Unity y la build objetivo.
2. Verifica las dependencias externas requeridas por la versión de Eco.
3. Define quién puede modificar cada estado.
4. Decide qué estado debe sobrevivir a la salida de todos los jugadores.
5. Elige TCP o UDP según las garantías necesarias.
6. Comprueba las directivas de compilación que habilitan cada extensión.

## Fuente de verdad [#fuente-de-verdad]

Cuando exista una contradicción entre documentación, TNet antiguo y Eco, prevalece la implementación actual de `Nervelink/eco`.
