# Inicio Rápido (/docs/nvh/v1)



# Nerve Hub [#nerve-hub]

Nerve Hub (Nvh) es el gestor de productos del ecosistema Nerve Link para proyectos Unity. Mantiene un catálogo y coordina la instalación, actualización, activación, desinstalación y publicación de productos mediante Git o UnityPackage.

<Callout title="Fuente de verdad" type="info">
  Esta documentación describe la implementación del repositorio [Nervelink/nvh](https://github.com/Nervelink/nvh). Si la documentación y el código discrepan, comprueba el comportamiento real del código y registra la discrepancia antes de modificar cualquiera de los dos.
</Callout>

## Primer recorrido [#primer-recorrido]

1. Comprueba los requisitos de Unity y Git en [Requisitos](./requisitos).
2. Abre el proyecto Unity situado en `src/`.
3. Selecciona **Nerve Link → Nervhub** en el menú del Editor.
4. Explora las categorías y selecciona un producto.
5. Comprueba su versión, fuente, rutas y dependencias antes de instalarlo.

## Conceptos principales [#conceptos-principales]

* **Catálogo:** define los productos disponibles.
* **Manifiesto:** registra los productos instalados en el proyecto.
* **Caché:** contiene copias temporales utilizadas por instalaciones y actualizaciones.
* **Desarrollo:** conserva repositorios persistentes para trabajo y publicación.

## Documentación [#documentación]

<Cards>
  <Card title="Fundamentos" href="/docs/nvh/v1/fundamentos">
    Arquitectura, modelos, versiones, dependencias y almacenamiento.
  </Card>

  <Card title="Guías" href="/docs/nvh/v1/guias">
    Procedimientos del ciclo de vida de los productos.
  </Card>

  <Card title="Referencia" href="/docs/nvh/v1/referencia">
    Tipos, operaciones, enumeraciones y rutas.
  </Card>
</Cards>

## Ecosistema Nerve Link [#ecosistema-nerve-link]

Nvh gestiona productos incorporados a un proyecto Unity. Nvs proporciona bibliotecas compartidas. Pandora mantiene un gestor independiente de sus módulos e integraciones. Nvh puede distribuir Pandora como producto, pero no administra sus paquetes internos.
