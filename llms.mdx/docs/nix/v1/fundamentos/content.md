# Fundamentos (/docs/nix/v1/fundamentos)



# Fundamentos [#fundamentos]

Nix combina un motor lógico de comandos con una interfaz visual para Unity. Comprender esta separación permite ampliar la terminal sin duplicar responsabilidades.

<Cards>
  <Card title="Arquitectura" href="/docs/nix/v1/fundamentos/arquitectura">
    Relación entre la UI, el motor lógico y los subsistemas.
  </Card>

  <Card title="Motor Terminal" href="/docs/nix/v1/fundamentos/motor-terminal">
    Construcción, eventos, historial y pipeline de ejecución.
  </Card>

  <Card title="Registro de comandos" href="/docs/nix/v1/fundamentos/registro-de-comandos">
    Descubrimiento por reflexión, atributos y sobrecargas.
  </Card>

  <Card title="Análisis y tokenización" href="/docs/nix/v1/fundamentos/analisis-y-tokenizacion">
    Estados de token, conversiones y analizadores.
  </Card>

  <Card title="Inyección y objetivos" href="/docs/nix/v1/fundamentos/inyeccion-y-objetivos">
    Parámetros resueltos por el contenedor y selección de objetos.
  </Card>

  <Card title="Interfaz y ciclo de vida" href="/docs/nix/v1/fundamentos/interfaz-y-ciclo-de-vida">
    Runtime, Editor, PanelRenderer y VistaTerminal.
  </Card>
</Cards>

Orden recomendado: arquitectura → motor → registro → parser → inyección/objetivos → interfaz.
