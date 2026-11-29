# Abrir el administrador (/docs/nvh/v1/guias/abrir-administrador)



# Abrir el administrador [#abrir-el-administrador]

Nvh se ejecuta en Unity Editor mediante una ventana IMGUI.

## Abrir Nervhub [#abrir-nervhub]

<div className="fd-steps">
  <div className="fd-step">
    ### Abrir el proyecto \[step] [#1-abrir-el-proyecto-step]

    Abre el proyecto Unity que contiene Nvh.
  </div>

  <div className="fd-step">
    ### Esperar la compilación \[step] [#2-esperar-la-compilación-step]

    Espera a que Unity termine de compilar los assemblies. Comprueba que no haya errores pendientes en la consola.
  </div>

  <div className="fd-step">
    ### Abrir la ventana \[step] [#3-abrir-la-ventana-step]

    Selecciona **Nerve Link → Nervhub** en la barra de menús.

    <Callout title="Punto de entrada" type="info">
      La ventana está implementada en `Nervhub : EditorWindow` y su menú se declara mediante `MenuItem`.
    </Callout>
  </div>
</div>

## Distribución de la ventana [#distribución-de-la-ventana]

La ventana presenta las categorías y productos en la barra lateral, y la ficha del producto seleccionado en el panel principal.

| Zona          | Información                                                           |
| ------------- | --------------------------------------------------------------------- |
| Barra lateral | Categorías y productos del catálogo.                                  |
| Ficha         | Nombre, descripción, versión, autor, etiquetas y datos de fuente.     |
| Dependencias  | Productos requeridos y sus versiones mínimas.                         |
| Acciones      | Operaciones disponibles según el estado del producto y el manifiesto. |

## Información que conviene revisar [#información-que-conviene-revisar]

<Cards>
  <Card title="Versión">
    Comprueba la versión publicada y, cuando exista instalación, la versión registrada.
  </Card>

  <Card title="Fuente">
    Revisa URL, rama y directorio interno.
  </Card>

  <Card title="Rutas">
    Comprueba qué contenido pertenece al producto.
  </Card>

  <Card title="Dependencias">
    Verifica qué productos deben estar instalados y activos.
  </Card>
</Cards>

## Si la ventana no aparece [#si-la-ventana-no-aparece]

1. Comprueba que no haya errores de compilación en la consola.
2. Verifica que Nvh esté instalado dentro de `Assets`.
3. Vuelve a abrir **Nerve Link → Nervhub**.
4. Si persiste, revisa el estado de inicialización y los mensajes del Editor.

## Siguiente paso [#siguiente-paso]

<Cards>
  <Card title="Agregar un producto" href="/docs/nvh/v1/guias/agregar-producto-catalogo">
    Preparar una definición en el catálogo.
  </Card>

  <Card title="Instalar un producto" href="/docs/nvh/v1/guias/instalar-producto">
    Incorporar una definición existente al proyecto.
  </Card>
</Cards>
