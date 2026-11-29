# Cardinal y ciclo de vida (/docs/nvs/v1/fundamentos/sistemas)



## Contrato declarativo [#contrato-declarativo]

Un sistema gestionado por Cardinal es un componente concreto que hereda de `MonoBehaviour`, implementa `ISistema` y declara `SistemaAttribute`.

```csharp
[Sistema("Audio", prioridad: 100)]
public sealed class SistemaAudio : MonoBehaviour, ISistema
{
    public void Iniciar() { /* Inicializar recursos. */ }
    public void Apagar() { /* Liberar recursos. */ }
}
```

`ISistema` exige dos métodos: `Iniciar()` y `Apagar()`. El atributo permite definir nombre de GameObject, prioridad y una dependencia directa.

## Secuencia de arranque [#secuencia-de-arranque]

1. Cardinal se crea antes de cargar la primera escena y se conserva entre escenas.
2. Descubre los tipos del ensamblado que contiene la implementación de Cardinal.
3. Resuelve dependencias y prioridad.
4. Crea los GameObjects e instancias de todos los sistemas.
5. Ejecuta `Iniciar()` en el orden resuelto.
6. Registra el tiempo y los errores de cada inicialización.

```text
Descubrir → Resolver dependencias/prioridad → Crear todos
                                           ↓
                         Iniciar en orden → Registrar resultado
```

## Prioridad y dependencia [#prioridad-y-dependencia]

La prioridad menor se inicia antes entre los sistemas que estén disponibles. `DependeDe` establece una dependencia directa obligatoria. Si la dependencia no está registrada o existe un ciclo, Cardinal no puede resolver el orden y registra un error de arranque.

## Apagado [#apagado]

Los sistemas se apagan en orden inverso al utilizado durante el inicio. Las excepciones de apagado se registran y no detienen el intento de apagar los sistemas anteriores.

<Callout title="Límite del descubrimiento" type="warn">
  Cardinal usa `Assembly.GetExecutingAssembly().GetTypes()`. No descubre automáticamente sistemas de otros ensamblados. Una excepción en `Iniciar()` se registra, pero el recorrido continúa; no se cancela automáticamente la inicialización de sistemas dependientes.
</Callout>

## Cardinal y Ordinal [#cardinal-y-ordinal]

Cardinal implementa el ciclo de vida. `Ordinal` existe como clase, pero actualmente no contiene lógica de intervención, aleatorización o alteración de otros sistemas. `ISistemaProveedor` también está declarado, pero no debe confundirse con el mecanismo de descubrimiento utilizado por Cardinal.
