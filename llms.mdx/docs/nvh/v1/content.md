# Inicio Rápido (/docs/nvh/v1)



# Nerve Hub [#nerve-hub]

Nerve Hub (Nvh) es el gestor de productos del ecosistema Nerve Link para proyectos Unity. Mantiene un catálogo y coordina la instalación, actualización, activación, desinstalación y publicación de productos mediante Git o UnityPackage.

<Callout title="Qué administra Nvh" type="info">
  Nvh incorpora productos al proyecto Unity y mantiene el registro de lo instalado. No es un gestor de paquetes genérico de runtime ni administra los módulos internos de Pandora.
</Callout>

## El recorrido de un producto [#el-recorrido-de-un-producto]

El ciclo de vida combina una definición del catálogo, una fuente de distribución, operaciones controladas y un registro local.

```text
Catálogo  →  Validar  →  Obtener fuente  →  Instalar
   ↑                                      ↓
Publicar  ←  Desarrollo  ←  Actualizar / Retirar
```

<Cards>
  <Card title="Fundamentos" href="/docs/nvh/v1/fundamentos">
    Comprende la arquitectura, los modelos, el versionado y dónde se guarda cada dato.
  </Card>

  <Card title="Guías" href="/docs/nvh/v1/guias">
    Sigue los procedimientos de instalación, actualización, activación, desinstalación y publicación.
  </Card>

  <Card title="Referencia" href="/docs/nvh/v1/referencia">
    Consulta modelos, operaciones, enumeraciones y rutas concretas.
  </Card>
</Cards>

## Primer recorrido [#primer-recorrido]

<div className="fd-steps">
  <div className="fd-step">
    ### Comprobar el entorno \[step] [#1-comprobar-el-entorno-step]

    Revisa [Requisitos y limitaciones](/docs/nvh/v1/requisitos). El proyecto actual se encuentra en `src/` y utiliza Unity Editor.
  </div>

  <div className="fd-step">
    ### Abrir Nervhub \[step] [#2-abrir-nervhub-step]

    Abre el proyecto y selecciona **Nerve Link → Nervhub** en el menú del Editor. Consulta [Abrir el administrador](/docs/nvh/v1/guias/abrir-administrador) si la ventana no aparece.
  </div>

  <div className="fd-step">
    ### Revisar el producto \[step] [#3-revisar-el-producto-step]

    Selecciona una categoría y un producto. Comprueba su versión, fuente, rutas declaradas y dependencias antes de ejecutar una operación.
  </div>

  <div className="fd-step">
    ### Instalar \[step] [#4-instalar-step]

    Sigue [Instalar un producto](/docs/nvh/v1/guias/instalar-producto). Las dependencias deben estar instaladas y activas previamente; Nvh no las descarga automáticamente.
  </div>
</div>

## Cuatro conceptos que conviene separar [#cuatro-conceptos-que-conviene-separar]

<Cards>
  <Card title="Catálogo" href="/docs/nvh/v1/fundamentos/modelo-de-datos">
    Define qué productos se pueden distribuir y con qué metadatos.
  </Card>

  <Card title="Manifiesto" href="/docs/nvh/v1/fundamentos/almacenamiento">
    Registra qué versión y qué rutas están instaladas en este proyecto.
  </Card>

  <Card title="Caché" href="/docs/nvh/v1/guias/repositorio-desarrollo">
    Conserva copias temporales que se pueden volver a descargar.
  </Card>

  <Card title="Desarrollo" href="/docs/nvh/v1/guias/repositorio-desarrollo">
    Mantiene repositorios persistentes para trabajo y publicación.
  </Card>
</Cards>

## Elegir método de distribución [#elegir-método-de-distribución]

<Tabs items="['Repositorio Git', 'UnityPackage']">
  <Tab value="Repositorio Git">
    El producto declara rutas lógicas del proyecto. Nvh obtiene esas rutas mediante Sparse Checkout, las prepara y las incorpora a `Assets/`.
  </Tab>

  <Tab value="UnityPackage">
    La fuente contiene un archivo llamado `<paqueteID>.unitypackage` dentro del directorio configurado. Unity realiza la importación.
  </Tab>
</Tabs>

<Callout title="Fuente de verdad" type="info">
  Esta documentación describe la implementación del repositorio [Nervelink/nvh](https://github.com/Nervelink/nvh). Si la documentación y el código discrepan, comprueba el comportamiento real del código y registra la discrepancia antes de modificar cualquiera de los dos.
</Callout>

## Relación con el ecosistema Nerve Link [#relación-con-el-ecosistema-nerve-link]

Nvh es una herramienta del Editor dedicada a administrar productos y sus instalaciones. No es una dependencia de runtime de los sistemas que distribuye.

| Sistema           | Responsabilidad                                                          | Relación con Nvh                                                                                                   |
| ----------------- | ------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ |
| **Nvs · NERvSDK** | Bibliotecas compartidas, ciclo de vida, identidad, logging y utilidades. | Puede distribuirse como producto; Nvh no ejecuta sus sistemas.                                                     |
| **Eco · NetCode** | Conexiones, canales, jugadores, objetos y comunicación de red.           | Puede distribuirse como producto; su runtime no depende de la ventana Nvh.                                         |
| **Nix**           | Terminal interactiva de Unity para ejecutar comandos C# registrados.     | Puede distribuirse como producto; Nvh no interviene en la ejecución de comandos.                                   |
| **Pandora**       | Gestor independiente de módulos e integraciones propios.                 | Nvh puede distribuir Pandora como producto, pero no administra sus módulos ni comparte su almacén de repositorios. |

Nvh administra catálogo, fuentes, versiones e instalaciones. Las APIs y los ciclos de vida de Nvs, Eco y Nix pertenecen a sus respectivos repositorios.
