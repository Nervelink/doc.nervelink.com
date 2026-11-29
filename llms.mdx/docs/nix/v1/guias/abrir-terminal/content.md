# Abrir la terminal (/docs/nix/v1/guias/abrir-terminal)



# Abrir la terminal [#abrir-la-terminal]

Nix tiene dos entradas visuales. Utiliza la que corresponda al contexto en el que estés trabajando.

## Desde Unity Editor [#desde-unity-editor]

<Steps>
  <Step>
    Abre el proyecto que contiene el módulo Nix.
  </Step>

  <Step>
    En la barra superior, selecciona 

    **Nerve Link → Nix**

    .
  </Step>

  <Step>
    La ventana se crea mediante EditorTerminalUI y utiliza el asset TerminalSingleton.
  </Step>

  <Step>
    Si no aparece, comprueba que el asset de configuración y sus referencias UXML/StyleSheet estén disponibles.
  </Step>
</Steps>

## Desde runtime [#desde-runtime]

<Steps>
  <Step>
    Añade a la escena el prefab Resources/Nix/NixTerminal.prefab o asegúrate de que se instancia desde el flujo de tu juego.
  </Step>

  <Step>
    Comprueba que contiene PanelRenderer y el componente Nix.
  </Step>

  <Step>
    Asigna el TerminalConfig correcto y comprueba sus referencias UXML.
  </Step>

  <Step>
    Ejecuta la escena y pulsa la tecla configurada (F1 por defecto).
  </Step>
</Steps>

## Foco [#foco]

Cuando el campo de entrada tiene foco, Nix marca ConFoco. Los enlaces de teclado comprueban este estado para no ejecutar comandos mientras el usuario está escribiendo en la terminal.
