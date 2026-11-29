# Instalar un producto (/docs/nvh/v1/guias/instalar-producto)



# Instalar un producto [#instalar-un-producto]

La instalación valida la definición y sus dependencias, descarga la fuente a Caché, incorpora el contenido y registra la instalación en el manifiesto.

## Requisitos [#requisitos]

* El producto debe tener identificador, nombre y versión válidos.
* La fuente debe estar configurada.
* Las dependencias deben estar instaladas, activas y en una versión suficiente.
* El producto no debe aparecer ya en el manifiesto.

## Procedimiento [#procedimiento]

1. Abre **Nerve Link → Nervhub**.
2. Selecciona la categoría y el producto.
3. Revisa versión, fuente, rutas y dependencias.
4. Pulsa **Instalar**.
5. Espera a que termine la tarea.

## Repositorio Git [#repositorio-git]

Nvh descarga la fuente en Caché, configura Sparse Checkout con las rutas del producto, copia el contenido a un directorio temporal y mueve las rutas al proyecto. Las rutas lógicas deben comenzar por `Assets/`.

## UnityPackage [#unitypackage]

Nvh busca un archivo llamado `<paqueteID>.unitypackage` dentro del directorio configurado en la fuente y lo importa mediante Unity.

## Registro [#registro]

Al finalizar, Nvh registra identificador, versión, estado inicial Activo, método de instalación, rutas y dependencias en `ManifiestoProyecto`.

Las dependencias no se instalan automáticamente. Si falta alguna, debe instalarse antes de repetir la operación.

## API [#api]

`OperacionesInstalacion.InstalarAsync(Paquete, CancellationToken)`.
