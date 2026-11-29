# Abrir el administrador (/docs/nvh/v1/guias/abrir-administrador)



# Abrir el administrador [#abrir-el-administrador]

Nvh se ejecuta en Unity Editor mediante una ventana IMGUI.

1. Abre el proyecto Unity que contiene Nvh.
2. Espera a que termine la compilación.
3. Selecciona **Nerve Link → Nervhub** en la barra de menús.

La ventana presenta categorías y productos en la barra lateral, y la ficha del producto seleccionado en el panel principal.

## Información del producto [#información-del-producto]

La ficha muestra metadatos, versión, autor, descripción, etiquetas, dependencias, rutas y fuente. Las acciones disponibles dependen del estado detectado en el catálogo y en el manifiesto.

## Si la ventana no aparece [#si-la-ventana-no-aparece]

* Comprueba que no haya errores de compilación en la consola.
* Verifica que Nvh esté instalado dentro de Assets.
* Vuelve a abrir **Nerve Link → Nervhub**.

La ventana está implementada en `Nervhub : EditorWindow` y su menú se declara mediante `MenuItem`.
