# API Terminal (/docs/nix/v1/referencia/api-terminal)



# API Terminal [#api-terminal]

Terminal es el motor lógico de Nix. Cada instancia mantiene su registro, tokenizador, analizador, inyector e historial.

## Propiedades [#propiedades]

<TypeTable
  type="{
  AnalisisComando: {
    type: 'AnalisisComando',
    description: 'Motor que analiza el nombre y los argumentos de una entrada.',
  },
  Entradas: {
    type: 'IReadOnlyList<TerminalEntrada>',
    description: 'Historial visible de la terminal.',
  },
  Registro: {
    type: 'RegistroComando',
    description: 'Catálogo de comandos, activación y caché de instancias.',
  },
  Inyector: {
    type: 'Inyector',
    description: 'Fábricas de dependencias para parámetros marcados con Injectar.',
  },
  Sugeridor: {
    type: 'RegistroSugerencia',
    description: 'Registro de proveedores de sugerencias.',
  },
  Tokenizador: {
    type: 'Tokenizador',
    description: 'Análisis y conversión de tokens.',
  },
  ResaltadorNucleo: {
    type: 'TerminalResaltadorNucleo',
    description: 'Construcción del resaltado sintáctico de una entrada.',
  },
  EntradasSilenciadas: {
    type: 'HashSet<string>',
    description: 'Entradas cuyo error no debe mostrarse normalmente.',
  },
}"
/>

## Constructor [#constructor]

```csharp
public Terminal(
    PaletaResaltadores pR = null,
    int maxEntrada = 1000)
```

El constructor configura el inyector, escanea comandos, prepara objetivos y sugerencias, crea analizadores y construye el ejecutor. El valor predeterminado del historial es 1000 entradas.

## Métodos [#métodos]

<TypeTable
  type="{
  Limpiar: {
    type: 'void Limpiar()',
    description: 'Vacía el historial y emite alLimpiar.',
  },
  Log: {
    type: 'void Log(string texto, Color? color = null, CategoriaLog cat = CategoriaLog.Log)',
    description: 'Añade una entrada al historial. Si se alcanza el máximo, elimina la más antigua.',
  },
  CrearTemporal: {
    type: 'HandleTemporal CrearTemporal(string texto, Color? color = null)',
    description: 'Añade una línea temporal y devuelve un handle para actualizarla.',
  },
  ActualizarTemporal: {
    type: 'void ActualizarTemporal(HandleTemporal handle, string texto, Color? color = null)',
    description: 'Actualiza el contenido de una línea temporal existente.',
  },
  CerrarTemporal: {
    type: 'void CerrarTemporal(HandleTemporal handle)',
    description: 'Deja fija la línea temporal en el historial.',
  },
  EliminarUltimaEntrada: {
    type: 'void EliminarUltimaEntrada()',
    description: 'Elimina la entrada más reciente.',
  },
  Enviar: {
    type: 'void Enviar(string entrada)',
    description: 'Emite los eventos de envío, añade el comando al historial y ejecuta el texto.',
  },
}"
/>

Consulta [Eventos](./eventos) para conocer el orden de invocación y los argumentos de cada evento. Recuerda que los eventos de envío ocurren antes de la ejecución.
