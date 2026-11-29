# Usar parámetros (/docs/nix/v1/guias/usar-parametros)



# Usar parámetros [#usar-parámetros]

Nix interpreta los argumentos según los tipos de la firma del método. El comando no necesita analizar manualmente sus propios parámetros.

## Argumentos tipados [#argumentos-tipados]

```csharp
[Nix("ajustar")]
private static void Ajustar(int cantidad, Vector3 posicion, string etiqueta)
{
    // Lógica del comando
}
```

Ejemplo de entrada: ajustar 5 (10, 4, 2) "Punto de control".

## Listas [#listas]

Los analizadores pueden resolver `List<T>` cuando existe un analizador para el tipo de elemento.

```csharp
[Nix("sumar")]
private static void Sumar(List<int> valores)
{
    int total = valores.Sum();
}
```

Entrada: sumar \[2, 4, 6, 8].

## Booleanos [#booleanos]

El conversor actual reconoce si y no. Algunos tests del repositorio todavía esperan true y false; revisa la discrepancia antes de depender de esos últimos valores.

## Sobrecargas [#sobrecargas]

Puedes registrar varias firmas bajo un mismo nombre. Evita firmas ambiguas para la misma entrada.

## Parámetros inyectados [#parámetros-inyectados]

```csharp
[Nix("estado")]
private static void Estado([Injectar] Terminal terminal, string sistema)
{
    terminal.Log($"Consultando {sistema}");
}
```

El usuario sólo escribe el argumento sistema; Terminal se resuelve desde Inyector.

<Callout title="Registra las fábricas" type="warn">
  La inyección automática sólo cubre los tipos registrados. La instancia de Terminal se registra durante su construcción; para otros tipos, registra una fábrica antes de invocar el comando.
</Callout>
