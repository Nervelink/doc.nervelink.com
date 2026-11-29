# Inicio rápido (/docs/nvs/v1)



# NERvSDK [#nervsdk]

NERvSDK (NVS) reúne bibliotecas y herramientas para proyectos Unity. El código propio se encuentra en `src/Assets/NerveLink/Nvs/` del [repositorio Nervelink/nvs](https://github.com/Nervelink/nvs) y utiliza principalmente el espacio de nombres `Nvl`.

<Callout title="Proyecto y biblioteca" type="info">
  El repositorio contiene un proyecto Unity completo, recursos y código de Editor. No todas las carpetas son una API runtime autónoma: algunas utilidades dependen de recursos, tipos o rutas de Pandora.
</Callout>

## Explora NVS [#explora-nvs]

<Cards>
  <Card title="Fundamentos" href="/docs/nvs/v1/fundamentos">
    Arquitectura, módulos, ciclo de vida e identidad.
  </Card>

  <Card title="Guías" href="/docs/nvs/v1/guias">
    Instalación, integración y flujos de trabajo.
  </Card>

  <Card title="Referencia" href="/docs/nvs/v1/referencia">
    Tipos, métodos, contratos y valores comprobados.
  </Card>

  <Card title="Requisitos" href="/docs/nvs/v1/requisitos">
    Versión de Unity, paquetes y dependencias.
  </Card>
</Cards>

## Primer recorrido [#primer-recorrido]

<div className="fd-steps">
  <div className="fd-step">
    ### Comprueba el entorno \[step] [#1-comprueba-el-entorno-step]

    Revisa [Requisitos y dependencias](/docs/nvs/v1/requisitos). La versión del Editor y los paquetes se obtienen del proyecto incluido en el repositorio.
  </div>

  <div className="fd-step">
    ### Incorpora el SDK \[step] [#2-incorpora-el-sdk-step]

    El README del repositorio describe la descarga desde [GitHub Releases](https://github.com/Nervelink/nvs/releases), la administración desde [Nervhub](https://github.com/Nervelink/nvh) y la clonación para desarrollo. Sigue [Instalación e integración](/docs/nvs/v1/guias/instalacion).
  </div>

  <div className="fd-step">
    ### Identifica el módulo \[step] [#3-identifica-el-módulo-step]

    Empieza por [Arquitectura](/docs/nvs/v1/fundamentos/arquitectura) para distinguir los módulos runtime, las herramientas de Editor y las integraciones externas.
  </div>

  <div className="fd-step">
    ### Consulta la API \[step] [#4-consulta-la-api-step]

    La [referencia](/docs/nvs/v1/referencia) recoge contratos y APIs verificadas. No asumas que una clase descrita en comentarios está terminada o disponible en cualquier ensamblado.
  </div>
</div>

## Módulos principales [#módulos-principales]

| Módulo         | Función                                                       |
| -------------- | ------------------------------------------------------------- |
| Sistemas       | Cardinal, contratos de sistema e identidad global.            |
| Vesta          | Pooling y reutilización de GameObjects.                       |
| Log            | Canales, severidades y registro de sesiones.                  |
| Dados          | Fórmulas y reglas de tiradas.                                 |
| Produccion     | Perfiles, compilación, versionado y publicación con SteamCMD. |
| IMGUI e Iconos | Controles y recursos de Editor.                               |
| Lineas         | Herramientas de dibujo y renderizado.                         |

## Alcance de esta documentación [#alcance-de-esta-documentación]

NERvSDK contiene más utilidades que las APIs desarrolladas en profundidad en esta sección. Las páginas de Fundamentos, Guías y Referencia cubren principalmente Cardinal, IDGlobal, Vesta, Log, Dados y Producción. Los módulos de interfaz, dibujo y Editor se describen a nivel de arquitectura cuando dependen de recursos o integraciones del proyecto anfitrión.

| Área adicional           | Alcance                                                                          |
| ------------------------ | -------------------------------------------------------------------------------- |
| **IMGUI e Iconos**       | Controles, estilos, recursos e iconos para herramientas de Editor.               |
| **Lineas**               | Utilidades de dibujo y adaptadores para pipelines gráficos.                      |
| **ConfiguradorProyecto** | Herramientas de Editor y comprobación de requisitos del proyecto.                |
| **Primitivas**           | Utilidades para crear y organizar objetos desde el Editor.                       |
| **MiniScripts**          | Componentes auxiliares reutilizables; no constituyen un framework independiente. |

La presencia de una carpeta no garantiza que todas sus clases sean runtime, autónomas o libres de recursos de Pandora. Consulta [Arquitectura y módulos](/docs/nvs/v1/fundamentos/arquitectura) y [Requisitos](/docs/nvs/v1/requisitos) antes de integrar una utilidad de forma aislada.

## Relación con los demás sistemas [#relación-con-los-demás-sistemas]

Nvs proporciona contratos e infraestructura compartida, pero no absorbe a los sistemas que la utilizan.

| Sistema           | Uso comprobado de Nvs                                                                                    |
| ----------------- | -------------------------------------------------------------------------------------------------------- |
| **Eco · NetCode** | Implementa ISistema, hereda de IDGlobal y utiliza Log / CanalLog. Cardinal administra su inicialización. |
| **Nix**           | Utiliza Log y CanalLog para registrar actividad.                                                         |
| **Nvh**           | Gestor de productos del Editor. No forma parte del SDK runtime ni se inicializa mediante Cardinal.       |

Eco integra además comandos de diagnóstico mediante Nix; esa relación pertenece a Eco, no convierte a Nix en un módulo de Nvs.

## Fuente de verdad [#fuente-de-verdad]

<Callout title="Documentación ligada a la implementación" type="info">
  Esta sección describe el estado del repositorio [Nervelink/nvs](https://github.com/Nervelink/nvs). Si el código cambia, hay que revisar las páginas afectadas. Las limitaciones conocidas se indican expresamente; no se presentan propuestas como funcionalidades disponibles.
</Callout>
