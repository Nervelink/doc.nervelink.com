# Inicio rápido (/docs/nix/v1)



# Nix [#nix]

Nix es la terminal interactiva de Nerve Link para proyectos Unity. Proporciona una consola integrada en el Editor y en tiempo de ejecución, construida sobre UI Toolkit, desde la que se pueden inspeccionar sistemas del proyecto y ejecutar comandos C# registrados mediante atributos.

<Callout title="No es una shell del sistema operativo" type="info">
  Nix interpreta comandos definidos en el proyecto Unity. No es PowerShell ni ejecuta comandos arbitrarios del sistema operativo. Cada comando registrado invoca un método C# concreto.
</Callout>

## Explora Nix [#explora-nix]

<Cards>
  <Card title="Fundamentos" href="/docs/nix/v1/fundamentos">
    Arquitectura, motor lógico, registro, parser y modelo de ejecución.
  </Card>

  <Card title="Guías" href="/docs/nix/v1/guias">
    Crear comandos, usar parámetros, objetivos, sugerencias y analizadores.
  </Card>

  <Card title="Referencia" href="/docs/nix/v1/referencia">
    Atributos, interfaces, eventos y tipos de token.
  </Card>

  <Card title="Requisitos" href="/docs/nix/v1/requisitos">
    Entorno, instalación y configuración del Editor/runtime.
  </Card>
</Cards>

## Primer recorrido [#primer-recorrido]

<div className="fd-steps">
  <div className="fd-step">
    ### Comprueba el entorno \[step] [#1-comprueba-el-entorno-step]

    Revisa [Requisitos y compatibilidad](/docs/nix/v1/requisitos). El código propio se encuentra en src/Assets/NerveLink/Nix/ dentro del [repositorio](https://github.com/Nervelink/nix).
  </div>

  <div className="fd-step">
    ### Abre la terminal \[step] [#2-abre-la-terminal-step]

    En Unity Editor, selecciona **Nerve Link → Nix**. En runtime, utiliza el prefab Resources/Nix/NixTerminal.prefab, que contiene PanelRenderer y el componente Nix. La tecla predeterminada es F1.
  </div>

  <div className="fd-step">
    ### Registra un comando \[step] [#3-registra-un-comando-step]

    Declara un método C# con el atributo \[Nix]. El registro descubre métodos estáticos y métodos de instancia en componentes MonoBehaviour concretos.
  </div>

  <div className="fd-step">
    ### Ejecuta el comando \[step] [#4-ejecuta-el-comando-step]

    Escribe el nombre registrado y sus argumentos. Nix analiza los tipos según la firma, muestra sugerencias y resuelve las sobrecargas disponibles.
  </div>
</div>

## Cómo funciona una entrada [#cómo-funciona-una-entrada]

Entrada → Terminal.Enviar → registro → análisis/tokenización → conversión → inyección/objetivos → invocación C# → historial/UI.

## Dos piezas distintas [#dos-piezas-distintas]

| Componente | Responsabilidad                                                   |
| ---------- | ----------------------------------------------------------------- |
| Nix        | Controlador visual Unity, activación y ciclo de vida de la vista. |
| Terminal   | Motor lógico que registra, analiza y ejecuta comandos.            |

La interfaz no resuelve por sí misma las sobrecargas ni convierte argumentos. Esa lógica vive en Terminal y sus componentes.

## Relación con otros sistemas [#relación-con-otros-sistemas]

Nix utiliza infraestructura compartida de Nvs, como Log y CanalLog. Nvs no forma parte del módulo propio de Nix. Nvh es otro sistema del ecosistema y tampoco forma parte de la terminal.

<Callout title="Fuente de verdad" type="info">
  Esta sección describe el código de [Nervelink/nix](https://github.com/Nervelink/nix). Si documentación e implementación discrepan, comprueba el código actual y registra la discrepancia. Los tests también deben contrastarse con la implementación.
</Callout>
