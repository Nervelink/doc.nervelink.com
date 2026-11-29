# Arquitectura (/docs/nix/v1/fundamentos/arquitectura)



# Arquitectura [#arquitectura]

Nix se divide en dos áreas coordinadas: la terminal lógica y la interfaz Unity. La separación evita que el parser dependa de la presentación visual.

## Componentes principales [#componentes-principales]

| Componente         | Función                                                                           |
| ------------------ | --------------------------------------------------------------------------------- |
| Nix                | MonoBehaviour que controla activación, configuración y ciclo de vida de la vista. |
| VistaTerminal      | Crea una instancia de Terminal y compone los elementos visuales.                  |
| Terminal           | Mantiene registro, análisis, ejecución, eventos e historial.                      |
| RegistroComando    | Descubre y agrupa métodos registrados.                                            |
| AnalisisComando    | Evalúa la entrada frente a las firmas disponibles.                                |
| Tokenizador        | Reconoce y convierte argumentos tipados.                                          |
| EjecutorComando    | Resuelve inyección y objetivos e invoca el método.                                |
| RegistroSugerencia | Descubre proveedores de autocompletado.                                           |
| RegistroAnalisis   | Crea y ordena analizadores de tokens.                                             |

## Estructura del código [#estructura-del-código]

<Files>
  <Folder name="src/Assets/NerveLink/Nix">
    <Folder name="Scripts">
      <Folder name="Terminal">
        <Folder name="Atributos" />

        <Folder name="Comando" />

        <Folder name="Objetivos" />

        <Folder name="Sugerencias" />

        <Folder name="Token" />

        <File name="Inyector.cs" />

        <File name="Terminal.cs" />
      </Folder>

      <Folder name="UI">
        <File name="Nix.cs" />

        <File name="VistaTerminal.cs" />

        <File name="EditorTerminalUI.cs" />
      </Folder>

      <Folder name="Comandos" />

      <Folder name="ScriptableObjects" />

      <Folder name="Editor">
        <Folder name="Tests" />
      </Folder>
    </Folder>

    <Folder name="UI">
      <Folder name="UXML" />

      <Folder name="USS" />

      <Folder name="Icons" />
    </Folder>

    <Folder name="Resources">
      <Folder name="Nix">
        <File name="NixTerminal.prefab" />
      </Folder>
    </Folder>
  </Folder>
</Files>

## Flujo general [#flujo-general]

```text
Nix (controlador Unity)
  └── VistaTerminal
        └── Terminal
              ├── RegistroComando
              ├── AnalisisComando
              │     └── Tokenizador
              ├── RegistroSugerencia
              ├── ObjetivoEscena
              └── EjecutorComando
```

## Dos entradas visuales [#dos-entradas-visuales]

<Tabs items="['Runtime', 'Editor']">
  <Tab value="Runtime">
    El prefab Resources/Nix/NixTerminal.prefab contiene PanelRenderer y Nix. El componente carga TerminalConfig y construye VistaTerminal cuando el árbol visual está disponible.
  </Tab>

  <Tab value="Editor">
    EditorTerminalUI abre una ventana desde Nerve Link → Nix. Utiliza TerminalSingleton para cargar UXML, StyleSheet y TerminalConfig.
  </Tab>
</Tabs>

## Límites entre capas [#límites-entre-capas]

* La UI presenta controles, foco, historial y sugerencias; no decide las sobrecargas por su cuenta.
* Terminal coordina registro, análisis, inyección y ejecución.
* Los analizadores convierten valores según el tipo que exige la firma.
* Los proveedores de sugerencias proponen candidatos; no sustituyen la validación del parser.
* EjecutorComando invoca métodos mediante reflexión y resuelve las instancias de escena.

Nix utiliza APIs de Nvs, especialmente logging. Esta relación no convierte a Nvs en parte del módulo Nix. Nvh es también independiente. Mantén las responsabilidades y los contratos en sus respectivos repositorios.
