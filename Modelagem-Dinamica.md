[Início](Home.md)

# Diagrama de Sequência
>   - Pedir avaliação ao recusar
>   - Recusar todas as contrapropostas em análise depois de finalizar proposta
# Diagrama de Estado
>       - Estados de Proposta (ENUM)
>           - Rascunho
>           - Homologação
>           - Ativa
>           - Negociado
>           - Finalizado
>           - Cancelado
>       - Estados de Contrapoposta (ENUM)
>           - Cancelado
>           - Em análise
>       - Mudanças Possiveis:
>           - proposta
>               - [Rascunho, Homologação, Ativa] ---> Cancelado
>               - Negociado ---> Ativa
>           - contrapoposta
>               - [Em Análise, Negociado] ---> Recusado 
>               - [Rascunho, Em Análise]  ---> Cancelado