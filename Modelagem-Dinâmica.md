# Diagrama de Estados
```mermaid
stateDiagram-v2
    state Proposta {
        [*] --> Rascunho
        Rascunho --> Homologacao : Enviar
        Homologacao --> Ativa : Aprovar
        Homologacao --> Rascunho : Reprovar
        Homologacao --> Rascunho : Editar
        Ativa --> Rascunho : Editar
        Ativa --> Negociada : Selecionar contraproposta
        Negociada --> Ativa : Desistir
        Negociada --> Finalizada : Confirmar troca

        Rascunho --> Cancelada : Cancelar
        Homologacao --> Cancelada : Cancelar
        Ativa --> Cancelada : Cancelar
        Finalizada --> [*]
        Cancelada --> [*]
    }

    state Contraproposta {
        [*] --> CP_Rascunho : Criar
        CP_Rascunho --> CP_EmAnalise : Enviar
        CP_EmAnalise --> CP_Negociada : Aceita para negociação
        CP_Negociada --> CP_Finalizada : Confirmar troca
        
        CP_EmAnalise --> CP_Recusada : Recusar
        CP_Negociada --> CP_Recusada : Recusar
        
        CP_Rascunho --> CP_Cancelada : Cancelar
        CP_EmAnalise --> CP_Cancelada : Cancelar

        CP_Recusada --> [*]
        CP_Finalizada --> [*]
        CP_Cancelada --> [*]
    }
```
> [!NOTE]
> Contrapropostas não negociadas são canceladas automaticamente pelo sistema quando a proposta chegar a um estado terminal.

# Diagrama de Sequência
```mermaid
sequenceDiagram
    autonumber
    actor A as Dono da Proposta
    participant Proposta as Proposta
    actor B as Dono da Contraproposta
    participant Avaliacao as Avaliação
    actor Admin as Administrador

    A ->> Proposta: criarProposta()
    Proposta -->> A: proposta (RASCUNHO)

    A ->> Proposta: enviarParaHomologacao()
    Proposta ->> Admin: notificarPropostaParaHomologacao()

    alt Homologação: Aprovada
        Admin ->> Proposta: aprovarRascunho()
        Proposta -->> A: notificarPropostaAtiva()

        B ->> Proposta: criarContraproposta()
        Proposta -->> B: contraproposta (RASCUNHO)
        B ->> Proposta: enviarContraproposta()
        Proposta ->> A: notificarNovaContraproposta()

        alt Decisão: Aceitar Contraproposta
            A ->> Proposta: selecionarContraproposta()
            Proposta ->> B: notificarContrapropostaAceita()

            Note over A, B: Partes realizam a troca dos itens

            A ->> Proposta: confirmarTroca()
            Proposta -->> A: status alterado para FINALIZADA
            Proposta -->> B: status alterado para FINALIZADA

            loop
                Proposta ->> Proposta: cancelar contrapropostas não negociadas
            end
            
            Proposta ->> Avaliacao: solicitarAvaliacao()
            Avaliacao -->> A: solicitação: Avaliar Dono da contraproposta
            Avaliacao -->> B: solicitação: Avaliar Dono da proposta

        else Decisão: Recusar Contraproposta
            A ->> Proposta: recusarContraproposta()
            Proposta -->> B: status alterado para RECUSADA
            Proposta ->> Avaliacao: solicitarAvaliacao()
            Avaliacao -->> A: solicitação: Avaliar Dono da contraproposta
            Note over Avaliacao: Dono da contraproposta não avalia
        end
    else Homologação: Reprovada
        Admin ->> Proposta: reprovarRascunho()
        Proposta -->> A: notificarRascunhoReprovado()
    end
```
