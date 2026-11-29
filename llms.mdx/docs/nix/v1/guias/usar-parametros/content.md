# Usar parámetros (/docs/nix/v1/guias/usar-parametros)



# Usar parámetros [#usar-parámetros]

Nix interpreta los argumentos según los tipos de la firma del método.

## Argumentos tipados [#argumentos-tipados]

```csharp
[Nix("ajustar")]
private static void Ajustar(int cantidad, Vector3 posicion, bool activo)
{
    // Lógica del comando
}
```

La sintaxis depende del analizador asociado al tipo. Para vectores se utilizan tuplas; para texto con espacios, comillas.

## Sobrecargas [#sobrecargas]

Puedes registrar varias firmas bajo un mismo nombre. El parser evalúa la entrada frente a cada firma. Evita firmas que resulten ambiguas para los mismos tokens.

## Parámetros inyectados [#parámetros-inyectados]

```csharp
[Nix("estado")]
private static void Estado([Injectar] Terminal terminal, bool detallado)
{
    terminal.Log(detallado ? "Estado detallado" : "Estado");
}
```

El usuario sólo escribe el argumento detallado. Terminal se resuelve desde el inyector.

<Callout title="Registra las fábricas" type="warn">
  La inyección automática sólo cubre los tipos registrados. La instancia de Terminal se registra en la construcción; para otros tipos, registra una fábrica antes de invocar el comando.
</Callout>
