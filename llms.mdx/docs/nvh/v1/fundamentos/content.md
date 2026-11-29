# Fundamentos (/docs/nvh/v1/fundamentos)



# Fundamentos [#fundamentos]

Antes de utilizar las operaciones conviene distinguir qué datos describe Nvh, dónde se guardan y qué componente es responsable de cada tarea.

<Cards>
  <Card title="Arquitectura" href="/docs/nvh/v1/fundamentos/arquitectura">
    Cómo se conectan la ventana IMGUI, el inicializador, las operaciones y la infraestructura.
  </Card>

  <Card title="Modelo de datos" href="/docs/nvh/v1/fundamentos/modelo-de-datos">
    Qué representa cada tipo y cómo se separan definición e instalación.
  </Card>

  <Card title="Versiones y dependencias" href="/docs/nvh/v1/fundamentos/versionado-y-dependencias">
    Cómo se comparan las versiones y cuándo una dependencia se considera satisfecha.
  </Card>

  <Card title="Almacenamiento" href="/docs/nvh/v1/fundamentos/almacenamiento">
    Catálogo, manifiestos, Caché, Desarrollo y rutas compartidas.
  </Card>
</Cards>

## Orden recomendado [#orden-recomendado]

<div className="fd-steps">
  <div className="fd-step">
    ### Entender las responsabilidades \[step] [#1-entender-las-responsabilidades-step]

    Empieza por [Arquitectura](./arquitectura) para saber dónde reside cada operación.
  </div>

  <div className="fd-step">
    ### Entender los datos \[step] [#2-entender-los-datos-step]

    Continúa con [Modelo de datos](./modelo-de-datos) y separa el catálogo de las instalaciones reales.
  </div>

  <div className="fd-step">
    ### Comprender las reglas \[step] [#3-comprender-las-reglas-step]

    Revisa [Versiones y dependencias](./versionado-y-dependencias) antes de crear productos relacionados.
  </div>

  <div className="fd-step">
    ### Localizar los datos \[step] [#4-localizar-los-datos-step]

    Termina con [Almacenamiento](./almacenamiento) para saber qué directorios son temporales y cuáles deben preservarse.
  </div>
</div>
