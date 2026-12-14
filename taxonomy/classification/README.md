# Classificação das práticas DevOps

| Instrumento | Uso |
|---|---|
| [Instanciação original](devops_classification.xlsx) | Consultar a avaliação histórica da V1, anterior aos ajustes preliminares. |
| [Instanciação revisada](devops_classification_revised.xlsx) | Consultar as classificações consolidadas do artigo e as justificativas por cenário. |
| [Matriz de reavaliação](devops_classification_reassessment_matrix.xlsx) | Rastrear a fundamentação, as propostas, as decisões, as afirmações e seus vínculos com as evidências. |

## Como reproduzir as diferenças

Em cada cenário são 60 elementos. Na modernização ocorreram três ajustes preliminares antes da reavaliação.

| Elemento | Justificativa | Original | Após ajuste |
|---|---|---|---|
| T_02 · Team.blame | M_02 | TRUE | FALSE |
| T_35 · Cultural_Value [blame] | M_32 | TRUE | FALSE |
| MG_04 · get_set_metrics (value) | M_41 | partial | absent |

Para reproduzir a base intermediária dos valores, considere esses três ajustes na leitura da original. A etapa também revisou 14 justificativas. A troca de prefixo LM_XX por L_XX preservou a numeração. Compare por elemento e cenário, pois códigos de justificativa podem ser compartilhados.

Das 120 classificações da base ajustada, 64 foram mantidas e 56 alteradas. A diferença acumulada entre a original histórica e a revisada é de 59 classificações. Já a comparação entre legado e modernização na versão consolidada registra 43 avanços, 16 permanências e uma evolução heterogênea em 60 elementos.

## Como consultar

Nas três abas de instanciação, siga os códigos das colunas D e F até Motivo Legado e Motivo Modernização. Nas células compartilhadas use o cabeçalho [Element_ID]. Para textos extensos, expanda a barra de fórmulas. Na reavaliação, consulte Instanciações por elemento e cenário, depois Avaliação, Propostas e Decisões. Em Comparação leia H e a fundamentação correspondente, observando N e O para T_01–T_08. Evidências, Afirmações e Vínculos analíticos documentam a proveniência.

A indicação de acesso restrito conserva a referência científica a documento interno que não acompanha o pacote. Não pressupõe verificação independente. Os códigos L1–L8 identificam os oito sistemas legados na matriz de reavaliação e nos diagramas UML. Os códigos L_01–L_50 identificam as justificativas do cenário legado.

## Diagramas revisados

- Legado · [PDF](../instantiation/legacy/taxonomy_instantiation_legacy_revised.pdf) e [PNG](../instantiation/legacy/taxonomy_instantiation_legacy_revised.png)
- Modernização · [PDF](../instantiation/modernization/taxonomy_instantiation_modernization_revised.pdf) e [PNG](../instantiation/modernization/taxonomy_instantiation_modernization_revised.png)
