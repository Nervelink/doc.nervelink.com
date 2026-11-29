# Realizar tiradas (/docs/nvs/v1/guias/usar-dados)



<div className="fd-steps">
  <div className="fd-step">
    ## Procesar una fórmula \[step] [#1-procesar-una-fórmula-step]

    ```csharp
    if (FormulaDados.Procesar("2d6+1", out FormulaDados formula))
    {
        int resultado = Dados.Tirar(in formula);
    }
    ```

    El parser acepta fórmulas como `d20`, `2d6+1`, `3d8-2` y bonus aislados como `+3`.
  </div>

  <div className="fd-step">
    ## Utilizar ventaja o desventaja \[step] [#2-utilizar-ventaja-o-desventaja-step]

    ```csharp
    int ventaja = Dados.TirarConVentaja(in formula);
    int desventaja = Dados.TirarConDesventaja(in formula);
    ```

    Cada método realiza dos tiradas y devuelve el valor mayor o menor, respectivamente.
  </div>

  <div className="fd-step">
    ## Aplicar reglas DnD \[step] [#3-aplicar-reglas-dnd-step]

    ```csharp
    var resultado = DadosDnD.Tirar(
        in formula,
        DadosDnD.Reglas.Explosivo |
        DadosDnD.Reglas.CriticoNatural
    );
    ```

    El resultado incluye total, bonus, tiradas individuales, crítico natural, fallo natural y validez.
  </div>

  <div className="fd-step">
    ## Usar semilla determinista \[step] [#4-usar-semilla-determinista-step]

    ```csharp
    Dados.EstablecerSemilla(12345);
    ```

    Establece el generador aleatorio de la clase estática. Evita cambiar la semilla global desde sistemas concurrentes o gameplay sin coordinar el flujo de aleatoriedad.
  </div>
</div>
