# Diagrama de Classes
```mermaid
classDiagram
    direction BT

    class EstadosProposta {
        <<enumeration>>
        RASCUNHO
        HOMOLOGACAO
        ATIVA
        NEGOCIADA
        FINALIZADA
        CANCELADA
    }

    class Usuario {
        -Long id
        -String nome
        -String email
        -LocalDateTime dataCriacao
        +getters/setters()
    }

    class Item {
        -Long id
        -String titulo
        -String descricao
        -Usuario usuarioProprietario
        -LocalDateTime dataCriacao
        +getters/setters()
    }

    class Proposta {
        -Long id
        -String descricao
        -Item item
        -Usuario usuario
        -EstadosProposta status
        -Proposta proposta
        +getters/setters()
        +mudarEstadoPara(novoEstado) void
    }

    class Avaliacao {
        -Long id
        -Usuario usuario
        -Usuario usuarioAvaliado
        -int nota
        -String descricao
        -LocalDateTime data
        +getters/setters()
    }

    class Historico {
        -Long id
        -Proposta proposta
        -String motivo
        -EstadosProposta statusAnterior
        -EstadosProposta statusNovo
        -Usuario usuario
        -LocalDateTime data
        +getters/setters()
    }

    Item "0..n" --> "1" Usuario : usuarioProprietario
    Proposta "0..n" --> "0..1" Proposta : contraproposta
    Proposta "0..n" --> "1" Usuario : usuario
    Proposta "0..n" --> "1" Item : item
    Avaliacao "0..n" --> "1" Usuario : usuario
    Avaliacao "0..n" --> "1" Usuario : usuarioAvaliado
    Historico "0..n" --> "1" Proposta : proposta
    Historico "0..n" --> "1" Usuario : usuario
    Proposta ..> EstadosProposta : status
    Historico ..> EstadosProposta : monitora
```
