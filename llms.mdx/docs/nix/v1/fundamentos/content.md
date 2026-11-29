# Fundamentos (/docs/nix/v1/fundamentos)



# Fundamentos [#fundamentos]

Nix combina un motor lógico de comandos con una interfaz visual para Unity. La separación permite utilizar el motor sin acoplar la lógica de análisis a los elementos visuales.

<Cards>
  <Card title="Arquitectura" href="/docs/nix/v1/fundamentos/arquitectura">
    Responsabilidades y estructura del módulo.
  </Card>

  <Card title="Motor Terminal" href="/docs/nix/v1/fundamentos/motor-terminal">
    Construcción, eventos, historial y ejecución.
  </Card>

  <Card title="Registro de comandos" href="/docs/nix/v1/fundamentos/registro-de-comandos">
    Descubrimiento por reflexión, atributos y sobrecargas.
  </Card>

  <Card title="Análisis y tokenización" href="/docs/nix/v1/fundamentos/analisis-y-tokenizacion">
    Estados de token, conversiones y analizadores.
  </Card>

  <Card title="Inyección y objetivos" href="/docs/nix/v1/fundamentos/inyeccion-y-objetivos">
    Resolución de dependencias y selección de objetos.
  </Card>

  <Card title="Interfaz y ciclo de vida" href="/docs/nix/v1/fundamentos/interfaz-y-ciclo-de-vida">
    Runtime, Editor, PanelRenderer y VistaTerminal.
  </Card>
</Cards>

## Orden recomendado [#orden-recomendado]

<Steps>
  <Step>
    Empieza por la 

    [arquitectura](./arquitectura)

     para separar el controlador visual del motor lógico.
  </Step>

  <Step>
    Comprende cómo Terminal recibe y procesa las 

    [entradas](./motor-terminal)

    .
  </Step>

  <Step>
    Revisa cómo se descubren los 

    [comandos](./registro-de-comandos)

    .
  </Step>

  <Step>
    Profundiza en el 

    [parser](./analisis-y-tokenizacion)

     y en la 

    [inyección y los objetivos](./inyeccion-y-objetivos)

    .
  </Step>

  <Step>
    Consulta el 

    [ciclo de vida de la interfaz](./interfaz-y-ciclo-de-vida)

     si vas a modificar UI Toolkit.
  </Step>
</Steps>
