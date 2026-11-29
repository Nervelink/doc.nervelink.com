# Preguntas frecuentes (/docs/nix/v1/preguntas-frecuentes)



# Preguntas frecuentes [#preguntas-frecuentes]

<Accordions type="single">
  <Accordion title="¿Nix es una terminal del sistema operativo?">
    No. Nix es una terminal integrada en Unity que analiza nombres de comandos registrados y ejecuta métodos C#. No es PowerShell ni CMD y no ejecuta comandos arbitrarios del sistema operativo por defecto.
  </Accordion>

  <Accordion title="¿Cómo se registra un comando?">
    Mediante el atributo [Nix] aplicado a un método. Opcionalmente puedes añadir [NixDescripcion], [NixEtiqueta], [NixObjetivo] y atributos de parámetros como [Injectar] o [Sugerencia].
  </Accordion>

  <Accordion title="¿Puede registrar métodos privados?">
    Sí. RegistroComando inspecciona métodos estáticos públicos y privados. Para métodos de instancia, el tipo debe ser un MonoBehaviour concreto.
  </Accordion>

  <Accordion title="¿Qué ocurre si un comando de instancia tiene varias instancias en escena?">
    Sin [NixObjetivo], el ejecutor llama al método en todas las instancias encontradas del tipo. Con [NixObjetivo], se especifica un objetivo mediante el nombre del GameObject. Los nombres duplicados pueden seleccionar varias instancias.
  </Accordion>

  <Accordion title="¿Puedo inyectar dependencias?">
    Sí. Marca el parámetro con [Injectar] y registra una fábrica para su tipo exacto en Terminal.Inyector. La instancia de Terminal se registra automáticamente. No se resuelven todos los tipos del proyecto por convención.
  </Accordion>

  <Accordion title="¿Puedo añadir tipos de argumento propios?">
    Sí. Implementa ITokenAnalisis. El registro crea automáticamente las implementaciones concretas con constructor público sin parámetros; utiliza RegistroAnalisis.Registrar<T> cuando necesites proporcionar una fábrica o configuración. Registra la fábrica antes de construir Terminal.
  </Accordion>

  <Accordion title="¿Cómo se registran sugerencias propias?">
    Implementa ISugerencia y asocia la clase a un tipo de token con [SugeridorPara]. La clase necesita un constructor público sin parámetros, salvo los proveedores internos que se crean mediante constructores específicos.
  </Accordion>

  <Accordion title="¿La activación de comandos es un mecanismo de seguridad?">
    No. El estado se aplica por nombre de comando y controla su disponibilidad. Las operaciones sensibles deben validar permisos en su propia lógica.
  </Accordion>

  <Accordion title="¿Qué relación tiene con Nvs y Nvh?">
    Nix utiliza infraestructura compartida de Nvs, por ejemplo el logging. Nvs y Nvh son sistemas independientes y no forman parte del módulo propio de Nix.
  </Accordion>
</Accordions>

## Discrepancias conocidas [#discrepancias-conocidas]

La implementación actual del conversor booleano acepta `si/no`, mientras algunos tests esperan `true/false`. También hay una discrepancia en los delimitadores de comandos compuestos: el conversor implementa `<comando>`, mientras que `BoundCommandParserTests.cs` espera `>comando<`. Consulta [Análisis y tokenización](/docs/nix/v1/fundamentos/analisis-y-tokenizacion) antes de utilizar esos formatos.
