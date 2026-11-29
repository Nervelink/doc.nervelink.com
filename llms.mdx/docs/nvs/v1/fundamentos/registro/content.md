# Registro y sesiones (/docs/nvs/v1/fundamentos/registro)



## Canales [#canales]

`CanalLog` representa un canal nombrado y activable/desactivable. Cada subsistema puede tener su propio canal:

```csharp
private static readonly CanalLog _canal = new("Audio");
Log.Info(_canal, "Reproducción iniciada");
```

Los mensajes de error se emiten incluso si el canal está desactivado o el nivel mínimo los filtraría.

## Severidades [#severidades]

`TipoLog` declara Cardinal, Ordinal, Info, Ok, Advertencia, Error y Debug. `Log.NivelMinimo` establece el nivel mínimo global, aunque Error siempre se emite.

Los métodos `Cardinal` y `Ordinal` tienen atributos `Conditional` para Editor y Development Build. No generalices esa condición al resto de métodos: comprueba los atributos de cada API.

<Callout title="Discrepancia en comentarios" type="warn">
  El comentario XML general de `Log` dice que todos los métodos se eliminan en Release, pero no todos los métodos públicos tienen atributo `Conditional`. El comportamiento real depende de cada método y de los símbolos de compilación.
</Callout>

## SesionLog [#sesionlog]

`SesionLog` se inicializa antes del splash screen, escucha `Application.logMessageReceived` y `Application.quitting`, y escribe archivos de sesión e historial maestro. Mantiene un máximo de diez archivos de sesión rotados.

La ruta de Editor se construye a partir de `Application.dataPath` y una ruta relativa del repositorio. En builds se construye a partir de la ubicación de `Application.dataPath`. Consulta `RutaCarpeta` en el código antes de asumir una ubicación fija.

<Callout title="Ruta descrita y ruta construida" type="warn">
  La documentación XML de la clase menciona `Application.persistentDataPath/Logs/`, pero la propiedad `RutaCarpeta` no utiliza esa ruta. La implementación actual es la referencia para conocer la ubicación efectiva.
</Callout>
