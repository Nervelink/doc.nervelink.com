# Abrir la terminal (/docs/nix/v1/guias/abrir-terminal)



# Abrir la terminal [#abrir-la-terminal]

Nix tiene dos entradas visuales.

## Desde Unity Editor [#desde-unity-editor]

1. Abre el proyecto que contiene Nix.
2. En la barra superior, selecciona **Nerve Link → Nix**.
3. La ventana se crea mediante EditorTerminalUI.
4. Si no aparece, comprueba que TerminalSingleton y sus referencias UXML/StyleSheet estén disponibles.

## Desde runtime [#desde-runtime]

1. Añade el prefab Resources/Nix/NixTerminal.prefab a la escena o asegúrate de que se instancia desde el flujo de tu juego.
2. Comprueba que contiene PanelRenderer y Nix.
3. Asigna el TerminalConfig correcto.
4. Ejecuta la escena y pulsa la tecla configurada (F1 por defecto).

Cuando el campo de entrada tiene foco, Nix marca ConFoco. Los enlaces de teclado no deben ejecutar comandos mientras el usuario escribe.
