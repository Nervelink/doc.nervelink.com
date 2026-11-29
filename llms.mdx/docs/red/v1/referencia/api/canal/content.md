# Canal (/docs/red/v1/referencia/api/canal)



# Canal [#canal]

`Canal` representa un ámbito lógico de estado compartido. Un mismo cliente puede pertenecer a varios canales y un canal puede contener jugadores, objetos dinámicos, datos y operaciones persistentes.

Namespace: `Nvl.Red`.

## Identidad y estado [#identidad-y-estado]

| Miembro        | Propósito                                                   |
| -------------- | ----------------------------------------------------------- |
| `id`           | Identidad del canal.                                        |
| `level`        | Nombre del nivel asociado.                                  |
| `password`     | Contraseña de entrada.                                      |
| `isPersistent` | Mantener el canal aunque quede vacío.                       |
| `isClosed`     | Impedir nuevas entradas.                                    |
| `isLocked`     | Estado de bloqueo del canal.                                |
| `isLeaving`    | El canal está en proceso de abandono.                       |
| `playerLimit`  | Límite de jugadores.                                        |
| `jugadores`    | Participantes actuales.                                     |
| `host`         | Anfitrión actual.                                           |
| `rfcs`         | Operaciones remotas persistentes (estructura heredada RFC). |
| `created`      | Objetos dinámicos creados y conservados por el canal.       |
| `destroyed`    | IDs de objetos dinámicos destruidos.                        |
| `hasData`      | Indica si el canal contiene datos que se pueden guardar.    |

## Entrada [#entrada]

`isOpen` devuelve verdadero cuando el canal no está cerrado y todavía no ha alcanzado su límite de jugadores:

```csharp
if (canal.isOpen)
{
    // El canal puede aceptar una entrada.
}
```

El hecho de que un canal exista no implica que un cliente concreto ya haya terminado de entrar en él.

## Objetos dinámicos [#objetos-dinámicos]

Eco reserva los IDs del 1 al 32767 para objetos de escena. Los IDs dinámicos se asignan por encima de ese rango.

```text
Canal
├── Objetos estáticos de escena
└── Objetos dinámicos
    ├── created
    └── destroyed
```

El estado de objetos creados, persistentes y destruidos forma parte de la representación que Eco conserva para reconstruir el canal.

## Jugadores y ownership [#jugadores-y-ownership]

`jugadores` contiene los jugadores actuales, mientras que `host` referencia al anfitrión del canal. Cuando un jugador abandona, Eco actualiza su pertenencia y trata los objetos de su propiedad según sus reglas de ciclo de vida.

## RFC persistentes [#rfc-persistentes]

La lista `rfcs` mantiene operaciones remotas guardadas asociadas al canal. Es una estructura de protocolo heredada que permite reconstruir parte del estado para participantes que se incorporan después.

## Sleep y Wake [#sleep-y-wake]

El ciclo de reposo se coordina desde `ServidorJuego.Sleep(bool)`, que recorre los canales y llama a sus operaciones internas de reposo o reactivación. No es una operación que el gameplay habitual deba invocar directamente sobre un `Canal`.

```csharp
ServidorJuego servidor = Servidor.game;
servidor?.Sleep(true);  // dormir
servidor?.Sleep(false); // despertar
```

El servidor también realiza tareas automáticas de guardado y reposo. No uses esta API como una operación rutinaria sobre un único canal sin comprender el efecto sobre todos los canales gestionados por esa instancia.

## API relacionada [#api-relacionada]

* [Canales](/docs/red/v1/modelo/canales)
* [Persistencia](/docs/red/v1/persistencia)
* [Canal.cs](https://github.com/Nervelink/eco/blob/main/src/Assets/NerveLink/Red/Comun/Canal.cs)
* [ServidorJuego.cs](https://github.com/Nervelink/eco/blob/main/src/Assets/NerveLink/Red/Servidor/ServidorJuego.cs)
