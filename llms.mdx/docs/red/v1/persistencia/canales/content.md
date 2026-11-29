# Canales persistentes (/docs/red/v1/persistencia/canales)



# Canales persistentes [#canales-persistentes]

Un canal puede marcarse como persistente para permanecer abierto aunque temporalmente no tenga jugadores. El protocolo de entrada incluye esta propiedad explícitamente.

## Canal normal [#canal-normal]

```text
Último jugador sale
       ↓
Canal puede cerrarse
       ↓
Estado liberado
```

## Canal persistente [#canal-persistente]

```text
Último jugador sale
       ↓
Canal permanece abierto
       ↓
Estado conservado
       ↓
Otro jugador entra posteriormente
```

Esto resulta útil para mundos persistentes, lobbies estables o espacios que no deben desaparecer simplemente porque estén vacíos.

## Persistente no significa inmortal [#persistente-no-significa-inmortal]

El servidor sigue pudiendo cerrar explícitamente el canal. El protocolo incluye la operación de cierre de canal, que debe interpretarse según el estado de la sesión y las reglas de administración.

## Memoria [#memoria]

La persistencia y la memoria activa son conceptos distintos. `ServidorJuego.Sleep(bool)` puede dormir los canales de una instancia del servidor y reactivarlos cuando se le pasa `false`. El propio servidor realiza este trabajo automáticamente durante el guardado; no hace falta invocarlo desde gameplay de forma rutinaria.

## Elegir persistencia [#elegir-persistencia]

| Caso                                    | Persistente    |
| --------------------------------------- | -------------- |
| Partida temporal de cuatro jugadores    | Normalmente no |
| Mundo persistente                       | Sí             |
| Evento que debe desaparecer al terminar | No             |
| Lobby estable                           | Puede serlo    |

## Referencias [#referencias]

<Card title="Varios canales simultáneos" href="/docs/red/v1/guias/multiples-canales">
  Uso de varios canales desde un único cliente.
</Card>
