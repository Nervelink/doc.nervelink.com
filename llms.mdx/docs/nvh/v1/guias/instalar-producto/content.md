# Instalar un producto (/docs/nvh/v1/guias/instalar-producto)



# Instalar un producto [#instalar-un-producto]

La instalación valida la definición y sus dependencias, obtiene la fuente en Caché, incorpora el contenido y registra el resultado en el manifiesto.

## Antes de instalar [#antes-de-instalar]

<Cards>
  <Card title="Definición válida">
    El producto debe tener identificador, nombre y versión válidos.
  </Card>

  <Card title="Fuente accesible">
    URL, rama y directorio deben estar configurados y disponibles.
  </Card>

  <Card title="Dependencias satisfechas">
    Deben estar instaladas, activas y en una versión suficiente.
  </Card>
</Cards>

<Callout title="Una instalación por producto" type="warn">
  El producto no debe aparecer ya en el manifiesto del proyecto. Nvh no trata una segunda instalación como una actualización.
</Callout>

## Procedimiento [#procedimiento]

<div className="fd-steps">
  <div className="fd-step">
    ### Abrir el producto \[step] [#1-abrir-el-producto-step]

    Abre **Nerve Link → Nervhub**, selecciona la categoría y después el producto.
  </div>

  <div className="fd-step">
    ### Revisar sus datos \[step] [#2-revisar-sus-datos-step]

    Comprueba versión, método, fuente, rutas lógicas y dependencias. Resuelve primero las dependencias que falten.
  </div>

  <div className="fd-step">
    ### Ejecutar la instalación \[step] [#3-ejecutar-la-instalación-step]

    Pulsa **Instalar** y espera a que termine la tarea. No cierres el Editor mientras haya una operación activa.
  </div>

  <div className="fd-step">
    ### Verificar el resultado \[step] [#4-verificar-el-resultado-step]

    Comprueba que el contenido esté en las rutas esperadas y que el producto figure en el manifiesto.
  </div>
</div>

## Diferencias por método [#diferencias-por-método]

<Tabs items="['Repositorio Git', 'UnityPackage']">
  <Tab value="Repositorio Git">
    ```text
    Fuente remota
        ↓
    Clonar / actualizar Caché
        ↓
    Sparse Checkout
        ↓
    Preparar rutas temporales
        ↓
    Incorporar en Assets/
        ↓
    Registrar instalación
    ```

    Nvh configura Sparse Checkout con las rutas del producto, prepara el contenido en un directorio temporal y mueve las rutas al proyecto. Las rutas lógicas deben comenzar por `Assets/`.
  </Tab>

  <Tab value="UnityPackage">
    ```text
    Fuente configurada
        ↓
    Localizar <paqueteID>.unitypackage
        ↓
    Importar mediante Unity
        ↓
    Registrar instalación
    ```

    Nvh busca un archivo llamado `<paqueteID>.unitypackage` dentro del directorio configurado en la fuente y lo importa mediante Unity.
  </Tab>
</Tabs>

## Registro resultante [#registro-resultante]

Al finalizar, Nvh registra en `ManifiestoProyecto`:

| Dato          | Qué conserva                                   |
| ------------- | ---------------------------------------------- |
| Identificador | Qué producto se instaló.                       |
| Versión       | La versión incorporada.                        |
| Estado        | Estado inicial `Activo`.                       |
| Método        | Git o UnityPackage.                            |
| Rutas         | Rutas lógicas instaladas.                      |
| Dependencias  | Dependencias registradas para esa instalación. |

<Callout title="Las dependencias no se instalan solas" type="warn">
  Si falta una dependencia o no está activa, instala o activa ese producto y vuelve a ejecutar la instalación.
</Callout>

## API [#api]

`OperacionesInstalacion.InstalarAsync(Paquete, CancellationToken)`.

## Si necesitas continuar [#si-necesitas-continuar]

<Cards>
  <Card title="Actualizar" href="/docs/nvh/v1/guias/actualizar-producto">
    Sustituir una instalación por una versión superior.
  </Card>

  <Card title="Desinstalar" href="/docs/nvh/v1/guias/desinstalar-producto">
    Retirar las rutas que quedaron registradas.
  </Card>
</Cards>
