# API Nix (/docs/nix/v1/referencia/api-nix)



# API Nix [#api-nix]

Nix es el controlador visual MonoBehaviour que conecta UI Toolkit con el motor lógico Terminal. Requiere PanelRenderer mediante RequireComponent.

## Propiedades [#propiedades]

<TypeTable
  type="{
  Terminal: {
    type: 'Terminal',
    description: 'Acceso directo al motor lógico asociado a la vista actual. Puede ser null antes de construir la vista.',
  },
  ConFoco: {
    type: 'static bool',
    description: 'Indica si el campo de entrada de Nix tiene el foco. El estado es estático.',
  },
}"
/>

## Métodos públicos [#métodos-públicos]

<TypeTable
  type="{
  ForzarFoco: {
    type: 'void ForzarFoco()',
    description: 'Programa el foco del campo de entrada y selecciona su contenido.',
  },
  ObtenerVista: {
    type: 'VistaTerminal ObtenerVista()',
    description: 'Devuelve la vista actual.',
  },
  Activador: {
    type: 'TerminalActivador Activador()',
    description: 'Devuelve el activador de la terminal.',
  },
}"
/>

## Ciclo de vida visual [#ciclo-de-vida-visual]

Nix registra el callback de recarga de PanelRenderer. Cuando recibe un árbol visual nuevo, comprueba su versión, valida que haya contenido y que exista TerminalConfig, crea VistaTerminal y localiza los elementos game-window e input-field.

No llames a la construcción de vista por separado sin comprender ese ciclo.
