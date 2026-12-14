
# Ciclo Proposto de Avaliação e Evolução da Maturidade DevOps

![Etapas](https://img.shields.io/badge/Etapas-4-blue)
![Perspectivas](https://img.shields.io/badge/Perspectivas-3-blue)
![Abordagem](https://img.shields.io/badge/Abordagem-Incremental-blue)
![Status](https://img.shields.io/badge/Status-Proposta_de_pesquisa-orange)
![Validação](https://img.shields.io/badge/Validação_empírica_do_ciclo-Pendente-lightgrey)

> Proposta de continuidade da pesquisa sobre a adoção de práticas DevOps na modernização e no rejuvenescimento sustentável de sistemas legados.

## Visão geral

A instanciação da taxonomia harmonizada de DevOps (Díaz et al., 2024), além de permitir a caracterização da maturidade sociotécnica, pode subsidiar o planejamento da evolução incremental das práticas DevOps.

A partir das lacunas identificadas, podem ser planejadas melhorias nas práticas organizacionais, técnicas e operacionais, cuja evolução poderá ser acompanhada mediante a reinstanciação periódica da taxonomia.

A utilização da mesma estrutura conceitual em diferentes momentos poderá favorecer a identificação das mudanças e permanências nas práticas DevOps, permitindo acompanhar sua evolução no contexto organizacional estudado.

### Características da proposta

| Característica | Descrição |
|----------------|-----------|
| Instrumento de avaliação | Taxonomia harmonizada de DevOps. |
| Perspectivas consideradas | Team, Management e Technology. |
| Abordagem | Avaliação e evolução incremental das práticas DevOps. |
| Etapas do ciclo | 4 |
| Etapas realizadas no estudo de caso | 2 |
| Etapas propostas para continuidade da pesquisa | 2 |
| Validação empírica do ciclo completo | Pendente. |

> [!IMPORTANT]
> O ciclo constitui uma proposta de continuidade da pesquisa. A instanciação da taxonomia e a identificação das lacunas foram realizadas no estudo de caso, mas o ciclo completo ainda não foi validado empiricamente.

---

## Sumário

- [Visão geral](#visão-geral)
- [Acesso rápido](#acesso-rápido)
- [Representação do ciclo](#representação-do-ciclo)
- [Descrição das etapas](#descrição-das-etapas)
- [Relação com o estudo de caso](#relação-com-o-estudo-de-caso)
- [Exemplos de oportunidades de melhoria](#exemplos-de-oportunidades-de-melhoria)
- [Relação com a análise longitudinal do pipeline](#relação-com-a-análise-longitudinal-do-pipeline)
- [Evolução incremental das práticas DevOps](#evolução-incremental-das-práticas-devops)
- [Reinstanciação da taxonomia](#reinstanciação-da-taxonomia)
- [Resultados esperados](#resultados-esperados)
- [Escopo e limitações](#escopo-e-limitações)
- [Continuidade da pesquisa](#continuidade-da-pesquisa)
- [Referência conceitual](#referência-conceitual)
- [Material complementar](#material-complementar)
- [Navegação](#navegação)

---

## Acesso rápido

| Artefato | Finalidade | Acesso |
|----------|------------|--------|
| Representação do ciclo | Visualização das etapas propostas. | [SVG](./devops-maturity-evolution-cycle.svg) |
| Instanciação da taxonomia | Diagramas revisados dos dois cenários. | [Documentação](../instantiation/README.md) |
| Instanciação revisada | Classificações vigentes e justificativas dos dois cenários. | [XLSX](../classification/devops_classification_revised.xlsx) |
| Matriz de reavaliação | Rastreabilidade das evidências, dos ajustes e das decisões classificatórias. | [XLSX](../classification/devops_classification_reassessment_matrix.xlsx) |
| Evidências empíricas | Consulta aos relatórios de evidências e à documentação da rastreabilidade das fontes empíricas, observadas as restrições de acesso e divulgação. | [Documentação](../../evidence/README.md) |
| Análise longitudinal do pipeline | Consulta à evolução das práticas de automação dos pipelines V1–V4. | [Documentação](../../pipeline/README.md) |

[↑ Voltar ao sumário](#sumário)

---

## Representação do ciclo

O ciclo proposto considera quatro etapas relacionadas à avaliação e à evolução incremental das práticas DevOps.

[![Ciclo proposto de avaliação e evolução da maturidade DevOps](./devops-maturity-evolution-cycle.svg)](./devops-maturity-evolution-cycle.svg)

*Figura 1 – Ciclo proposto de avaliação e evolução da maturidade DevOps.*

A representação estabelece uma relação entre a instanciação da taxonomia, a identificação das lacunas, o planejamento das melhorias e a evolução das práticas DevOps.

Após a incorporação das melhorias, o ciclo retorna à etapa de instanciação da taxonomia, permitindo uma nova avaliação das práticas identificadas.

### Representação complementar do fluxo

```mermaid
flowchart TD
    A["1. Instanciação da taxonomia"]
    B["2. Identificação das lacunas"]
    C["3. Planejamento das melhorias"]
    D["4. Evolução das práticas DevOps"]

    A --> B
    B --> C
    C --> D
    D -->|Reinstanciação periódica| A
```

A representação complementar mantém as quatro etapas apresentadas na Figura 1, explicitando o retorno à instanciação da taxonomia após a evolução das práticas DevOps.

**Arquivo original:** [devops-maturity-evolution-cycle.svg](./devops-maturity-evolution-cycle.svg)

[↑ Voltar ao sumário](#sumário)

---

## Descrição das etapas

| Etapa | Descrição |
|-------|-----------|
| 1. Instanciação da taxonomia | Caracterizar a maturidade das práticas DevOps com base nas evidências disponíveis. |
| 2. Identificação das lacunas | Identificar práticas ausentes, incipientes ou parcialmente incorporadas. |
| 3. Planejamento das melhorias | Priorizar as oportunidades de melhoria considerando as necessidades e capacidades organizacionais. |
| 4. Evolução das práticas DevOps | Incorporar incrementalmente as melhorias planejadas. |

### 1. Instanciação da taxonomia

A instanciação da taxonomia permite representar as práticas DevOps identificadas no contexto organizacional analisado, considerando as perspectivas Team, Management e Technology.

A classificação dos elementos da taxonomia é fundamentada nas evidências disponíveis e nas justificativas associadas aos valores atribuídos.

| Aspecto | Descrição |
|---------|-----------|
| Entradas | Evidências técnicas e organizacionais. |
| Instrumento | Taxonomia harmonizada de DevOps. |
| Atividade | Classificação dos elementos da taxonomia. |
| Resultado | Representação das práticas DevOps identificadas no cenário analisado. |

A instanciação realizada no estudo de caso está documentada nos seguintes artefatos:

- [Instanciação revisada](../classification/devops_classification_revised.xlsx) e [matriz de reavaliação](../classification/devops_classification_reassessment_matrix.xlsx).
- [Documentação de classificação e acesso à instanciação original](../classification/README.md).
- [Diagrama revisado do cenário legado](../instantiation/legacy/taxonomy_instantiation_legacy_revised.pdf).
- [Diagrama revisado do cenário modernizado](../instantiation/modernization/taxonomy_instantiation_modernization_revised.pdf).

### 2. Identificação das lacunas

A partir da instanciação da taxonomia, podem ser identificadas práticas ausentes, incipientes ou parcialmente incorporadas ao contexto organizacional.

A identificação das lacunas considera as classificações atribuídas, suas respectivas justificativas e as condições organizacionais e tecnológicas relacionadas à adoção das práticas DevOps.

| Aspecto | Descrição |
|---------|-----------|
| Entradas | Classificações, justificativas e evidências associadas. |
| Atividade | Análise das práticas identificadas e de suas limitações. |
| Resultado | Identificação de lacunas e oportunidades de melhoria. |

A comparação entre as instanciações do cenário legado e do cenário modernizado permite identificar mudanças e permanências nas práticas DevOps durante o processo de modernização.

### 3. Planejamento das melhorias

As lacunas identificadas podem subsidiar o planejamento de melhorias nas práticas organizacionais, técnicas e operacionais.

O planejamento deverá considerar as necessidades organizacionais, as características dos sistemas, a capacidade das equipes e as dependências existentes entre as práticas DevOps.

| Aspecto | Descrição |
|---------|-----------|
| Entradas | Lacunas e oportunidades de melhoria identificadas. |
| Atividade proposta | Análise e priorização das oportunidades de melhoria. |
| Critérios possíveis | Necessidades organizacionais, capacidade das equipes, dependências, riscos e benefícios esperados. |
| Resultado esperado | Conjunto priorizado de melhorias. |

A existência de uma lacuna não implica, necessariamente, que sua resolução deva ser priorizada em relação às demais.

A priorização deverá considerar as condições e necessidades do contexto organizacional.

### 4. Evolução das práticas DevOps

A evolução das práticas DevOps corresponde à incorporação incremental das melhorias planejadas.

Essa evolução poderá envolver mudanças nos processos de trabalho, na organização das equipes, na gestão do produto e nos mecanismos tecnológicos utilizados nas atividades de desenvolvimento e operação.

| Aspecto | Descrição |
|---------|-----------|
| Entradas | Melhorias priorizadas. |
| Atividade proposta | Incorporação incremental das melhorias. |
| Resultado esperado | Evolução das práticas DevOps no contexto organizacional. |
| Acompanhamento proposto | Coleta de novas evidências e posterior reinstanciação da taxonomia. |

Após a evolução das práticas DevOps, o ciclo retorna à etapa de instanciação da taxonomia.

A reinstanciação periódica, associada à validação independente das classificações, poderá contribuir para o acompanhamento da evolução da maturidade sociotécnica e para a identificação de novas oportunidades de melhoria.

[↑ Voltar ao sumário](#sumário)

---

## Relação com o estudo de caso

A instanciação da taxonomia e a identificação das lacunas correspondem às atividades realizadas no estudo de caso.

As demais etapas integram uma proposta de continuidade da pesquisa, buscando investigar a contribuição da evolução da maturidade DevOps para o rejuvenescimento sustentável dos sistemas legados.

### Abrangência das atividades realizadas

| Etapa | Situação | Resultado |
|-------|----------|-----------|
| Instanciação da taxonomia | Realizada | Classificação das práticas DevOps nos cenários legado e modernizado. |
| Identificação das lacunas | Realizada | Identificação das limitações e permanências nas práticas DevOps. |
| Planejamento das melhorias | Proposta | Priorização das oportunidades de evolução. |
| Evolução das práticas DevOps | Proposta | Incorporação incremental das melhorias planejadas. |
| Reinstanciação periódica | Proposta | Acompanhamento da evolução das práticas DevOps. |

### Delimitação entre o estudo realizado e a proposta

```mermaid
flowchart TD
    subgraph S1["Atividades realizadas no estudo de caso"]
        A["Instanciação do cenário legado"]
        B["Instanciação do cenário modernizado"]
        C["Comparação entre os cenários"]
        D["Identificação das lacunas"]

        A --> C
        B --> C
        C --> D
    end

    subgraph S2["Proposta de continuidade da pesquisa"]
        E["Planejamento das melhorias"]
        F["Evolução das práticas DevOps"]
        G["Reinstanciação da taxonomia"]
        H["Identificação de novas lacunas"]

        E --> F --> G --> H
        H --> E
    end

    D --> E
```

> [!IMPORTANT]
> A comparação entre os cenários legado e modernizado foi realizada no estudo de caso. Entretanto, essa comparação não constitui uma validação empírica do ciclo completo de avaliação e evolução proposto.

[↑ Voltar ao sumário](#sumário)

---

## Exemplos de oportunidades de melhoria

A instanciação da taxonomia no cenário modernizado permitiu identificar capacidades incorporadas e limitações relacionadas às práticas DevOps.

As lacunas identificadas podem subsidiar o planejamento de melhorias em cada uma das perspectivas da taxonomia.

### Perspectivas organizacionais e tecnológicas

| Perspectiva | Exemplos de oportunidades de melhoria |
|-------------|----------------------------------------|
| Team | Ampliação do compartilhamento de responsabilidades, da colaboração e da integração das práticas de desenvolvimento e operação. |
| Management | Aprimoramento da gestão integrada do ciclo de vida do produto e do alinhamento das atividades às necessidades organizacionais. |
| Technology | Ampliação da automação, da integração das ferramentas e dos mecanismos de monitoramento e recuperação. |

### Práticas relacionadas à automação do ciclo de vida da aplicação

A instanciação da perspectiva Technology identificou mecanismos de automação disponibilizados pela plataforma corporativa, embora permaneçam limitações relacionadas à integração dessas capacidades ao fluxo de desenvolvimento e operação.

| Prática | Classificação no cenário modernizado | Limitação identificada | Oportunidade de melhoria |
|---------|:------------------------------------:|------------------------|--------------------------|
| Continuous Delivery | `present` | Ausência de evidências de construção única e promoção do mesmo artefato entre ambientes. | Investigar a adoção de mecanismos de construção única e promoção do artefato entre ambientes. |
| Continuous Deployment | `partial` | Dependência de acionamento manual da implantação e ausência de promoção automática entre ambientes. | Investigar a integração entre validação do código e acionamento automatizado da implantação. |
| Recovery Automation | `partial` | Dependência de identificação manual da falha e acionamento manual do rollback. | Investigar a integração entre detecção de falhas e mecanismos de recuperação. |

As classificações apresentadas correspondem às operações da interface `ALM_Interface`, na perspectiva Technology.

A construção única e a promoção do mesmo artefato entre ambientes são oportunidades de aprimoramento. A promoção automática não é requisito para atribuir `present` a TC_05.

As justificativas associadas a essas classificações estão registradas na matriz de classificação:

| Prática | Justificativa |
|---------|---------------|
| Continuous Delivery | `M_52` |
| Continuous Deployment | `M_53` |
| Recovery Automation | `M_55` |

**Fontes:** [Instanciação revisada](../classification/devops_classification_revised.xlsx) e [matriz de reavaliação](../classification/devops_classification_reassessment_matrix.xlsx).

### Da identificação da lacuna ao planejamento

```mermaid
flowchart TD
    A["Evidências disponíveis"]
    B["Classificação da prática DevOps"]
    C["Identificação das capacidades incorporadas"]
    D["Identificação das limitações"]
    E["Oportunidades de melhoria"]
    F["Análise das condições organizacionais"]
    G["Priorização das melhorias"]

    A --> B
    B --> C
    B --> D
    C --> E
    D --> E
    E --> F --> G
```

> [!NOTE]
> As oportunidades apresentadas possuem caráter ilustrativo. Não constituem um plano de melhorias aprovado, implementado ou validado no estudo de caso.

A identificação dessas oportunidades não implica a necessidade de adoção imediata de todas as práticas ou mecanismos de automação.

Sua priorização deverá considerar as necessidades organizacionais, as características dos sistemas e as capacidades das equipes envolvidas.

[↑ Voltar ao sumário](#sumário)

---

## Relação com a análise longitudinal do pipeline

A análise longitudinal dos pipelines das versões V1, V2, V3 e V4 permite identificar mudanças e permanências nas práticas de automação observáveis nos artefatos técnicos do sistema estudado.

A extração automática das evidências técnicas e sua classificação por meio de uma rubrica determinística contribuem para a caracterização da evolução da automação do pipeline.

Essas evidências podem complementar a instanciação da taxonomia e subsidiar a identificação de oportunidades de melhoria.

### Procedimentos complementares

| Procedimento | Escopo | Contribuição para o ciclo proposto |
|--------------|--------|------------------------------------|
| Instanciação da taxonomia | Práticas DevOps identificadas no contexto organizacional. | Caracterização das práticas e identificação de lacunas nas perspectivas Team, Management e Technology. |
| Análise longitudinal do pipeline | Práticas de automação observáveis nos artefatos técnicos das versões analisadas. | Identificação de capacidades técnicas, limitações e mudanças entre versões. |
| Análise das evidências organizacionais | Processos de trabalho, responsabilidades e mecanismos utilizados pelas equipes. | Contextualização das classificações e das oportunidades de melhoria. |

### Integração das evidências

```mermaid
flowchart TD
    A["Artefatos técnicos V1–V4"]
    B["Extração automática de evidências"]
    C["Análise longitudinal do pipeline"]

    D["Evidências organizacionais"]
    E["Mecanismos da plataforma corporativa"]
    F["Taxonomia harmonizada DevOps"]

    G["Instanciação da taxonomia"]
    H["Identificação das lacunas"]
    I["Planejamento das melhorias"]

    A --> B --> C
    B --> G
    D --> G
    E --> G
    F --> G

    G --> H
    C --> H
    H --> I
```

A classificação da automação do pipeline e a classificação das práticas na instanciação da taxonomia possuem escopos distintos.

Enquanto a primeira considera as evidências observáveis nos artefatos técnicos analisados, a segunda considera também evidências relacionadas ao contexto organizacional, aos processos de trabalho e aos mecanismos de automação disponibilizados pela plataforma corporativa.

> [!IMPORTANT]
> A classificação determinística da automação do pipeline não representa, isoladamente, a maturidade DevOps global da equipe, do projeto ou da organização.

Em uma aplicação futura do ciclo, a análise de novos artefatos técnicos poderá contribuir para o acompanhamento das mudanças nas práticas de automação, complementando as evidências consideradas na reinstanciação da taxonomia.

### Artefatos relacionados

| Artefato | Acesso |
|----------|--------|
| Documentação da análise longitudinal | [README do pipeline](../../pipeline/README.md) |
| Notebook de análise | [pipeline_technical_analysis_colab.ipynb](../../pipeline/notebooks/pipeline_technical_analysis_colab.ipynb) |
| Notebook de geração do relatório HTML | [generate-analysis-html.ipynb](../../pipeline/notebooks/generate-analysis-html.ipynb) |
| Relatório HTML | [pipeline-technical-analysis.html](../../pipeline/reports/pipeline-technical-analysis.html) |

[↑ Voltar ao sumário](#sumário)

---

## Evolução incremental das práticas DevOps

A adoção das práticas DevOps envolve mudanças nas dimensões organizacionais e tecnológicas relacionadas às atividades de desenvolvimento e operação.

Essas mudanças podem apresentar dependências entre si, uma vez que a disponibilidade de mecanismos tecnológicos não implica, isoladamente, sua incorporação aos processos de trabalho das equipes.

Dessa forma, a evolução das práticas DevOps poderá ocorrer incrementalmente, considerando as condições organizacionais e as necessidades relacionadas à evolução dos sistemas.

### Aspectos considerados na evolução

| Aspecto | Possível contribuição |
|---------|-----------------------|
| Organização das equipes | Ampliação da colaboração e do compartilhamento de responsabilidades. |
| Gestão do produto | Alinhamento das atividades de desenvolvimento e operação às necessidades organizacionais. |
| Automação | Redução da dependência de atividades manuais e ampliação da repetibilidade dos processos. |
| Integração das ferramentas | Melhoria da rastreabilidade e da integração das atividades do ciclo de vida da aplicação. |
| Monitoramento e feedback | Ampliação da capacidade de identificar problemas e subsidiar melhorias. |
| Aprendizado organizacional | Incorporação dos conhecimentos adquiridos durante a evolução das práticas. |

A evolução incremental não pressupõe que todas as práticas devam evoluir simultaneamente ou atingir o mesmo nível de classificação.

A priorização das melhorias deverá considerar as dependências entre as práticas, as capacidades disponíveis e os resultados esperados no contexto organizacional.

[↑ Voltar ao sumário](#sumário)

---

## Reinstanciação da taxonomia

Após a incorporação das melhorias, a taxonomia poderá ser novamente instanciada, considerando as evidências disponíveis no novo contexto organizacional.

A utilização da mesma estrutura conceitual e de critérios de classificação comparáveis poderá favorecer a identificação das mudanças e permanências nas práticas DevOps ao longo do tempo.

### Procedimento proposto

| Atividade | Finalidade |
|-----------|------------|
| Coleta de novas evidências | Identificar as condições organizacionais e tecnológicas após a incorporação das melhorias. |
| Revisão das justificativas | Fundamentar as classificações atribuídas no novo cenário. |
| Reinstanciação da taxonomia | Representar as práticas DevOps identificadas no novo contexto. |
| Validação independente | Avaliar a consistência das classificações atribuídas. |
| Comparação entre instanciações | Identificar mudanças, permanências e novas lacunas. |
| Revisão das oportunidades de melhoria | Subsidiar o planejamento de um novo ciclo de evolução. |

### Representação longitudinal proposta

```mermaid
flowchart LR
    A["Instanciação inicial"]
    B["Identificação das lacunas"]
    C["Planejamento e evolução"]
    D["Nova instanciação"]
    E["Comparação das classificações"]
    F["Novas oportunidades de melhoria"]

    A --> B --> C --> D
    A --> E
    D --> E
    E --> F
    F --> C
```

A reinstanciação deverá preservar a rastreabilidade entre as evidências consideradas, as justificativas registradas e as classificações atribuídas.

Eventuais mudanças nos critérios de classificação deverão ser documentadas, de modo a preservar a interpretação das comparações realizadas.

> [!NOTE]
> A periodicidade da reinstanciação não foi definida no estudo de caso e constitui uma questão a ser investigada na aplicação futura do ciclo.

[↑ Voltar ao sumário](#sumário)

---

## Resultados esperados

A aplicação futura do ciclo poderá contribuir para investigar a utilização da taxonomia harmonizada de DevOps como instrumento de avaliação e acompanhamento da evolução das práticas DevOps.

Entre os resultados esperados, destacam-se:

- caracterização periódica das práticas DevOps;
- identificação de lacunas organizacionais e tecnológicas;
- planejamento de melhorias fundamentado nas evidências disponíveis;
- acompanhamento incremental das mudanças nas práticas DevOps;
- ampliação da rastreabilidade entre as evidências e as classificações;
- identificação de novas oportunidades de melhoria;
- investigação da relação entre a evolução das práticas DevOps e o rejuvenescimento sustentável dos sistemas legados.

Esses resultados constituem expectativas relacionadas à aplicação futura do ciclo e não resultados empiricamente demonstrados pelo estudo de caso.

[↑ Voltar ao sumário](#sumário)

---

## Escopo e limitações

O ciclo proposto está fundamentado na utilização da taxonomia harmonizada de DevOps como instrumento analítico no estudo de caso sobre a modernização de sistemas legados.

### Limitações da proposta

| Limitação | Descrição |
|-----------|-----------|
| Validação empírica | O ciclo completo ainda não foi validado empiricamente. |
| Validação das classificações | A validação independente constitui uma oportunidade de continuidade da pesquisa. |
| Periodicidade | Não foi estabelecida uma periodicidade para a reinstanciação da taxonomia. |
| Priorização | Não foi definido um método formal de priorização das melhorias. |
| Indicadores de evolução | Não foram estabelecidos indicadores específicos para avaliar os resultados da aplicação do ciclo. |
| Generalização | A aplicabilidade do ciclo em outros contextos organizacionais ainda deverá ser investigada. |
| Causalidade | A relação entre a evolução das práticas DevOps e o rejuvenescimento sustentável dos sistemas legados ainda deverá ser investigada. |

A quantidade de classificações alteradas entre diferentes instanciações não constitui, isoladamente, um índice de maturidade DevOps.

Os elementos da taxonomia possuem naturezas e critérios de classificação distintos, cuja interpretação deverá considerar as evidências e as condições organizacionais relacionadas a cada prática.

> [!WARNING]
> O ciclo não constitui um modelo de maturidade DevOps empiricamente validado, nem estabelece uma escala global de maturidade para a organização.

A proposta busca investigar a utilização da taxonomia como instrumento de caracterização das práticas DevOps e de apoio à sua evolução incremental.

[↑ Voltar ao sumário](#sumário)

---

## Continuidade da pesquisa

A aplicação e a avaliação do ciclo proposto constituem oportunidades de continuidade da pesquisa.

Entre as atividades que poderão ser investigadas em trabalhos futuros, destacam-se:

| Atividade | Finalidade |
|-----------|-----------|
| Validação independente das classificações | Avaliar a consistência das classificações atribuídas aos elementos da taxonomia. |
| Definição de critérios de priorização | Apoiar a seleção das oportunidades de melhoria. |
| Aplicação do ciclo | Investigar sua utilização no contexto organizacional. |
| Reinstanciação periódica | Acompanhar as mudanças e permanências nas práticas DevOps. |
| Definição de indicadores | Apoiar a avaliação dos resultados das melhorias incorporadas. |
| Análise longitudinal das práticas | Investigar a evolução das práticas DevOps ao longo do tempo. |
| Aplicação em outros contextos | Investigar a aplicabilidade e as limitações da proposta. |
| Avaliação do rejuvenescimento | Investigar a contribuição da evolução das práticas DevOps para a evolução sustentável dos sistemas legados. |

A continuidade da pesquisa poderá contribuir para avaliar em que condições a instanciação periódica da taxonomia, associada ao planejamento e à incorporação incremental de melhorias, pode apoiar o rejuvenescimento sustentável dos sistemas legados.

[↑ Voltar ao sumário](#sumário)

---

## Referência conceitual

Díaz et al. (2024). Harmonizing DevOps taxonomies — A grounded theory study. Journal of Systems and Software.

### Material suplementar da taxonomia original

| Recurso | Descrição | Acesso |
|---------|-----------|--------|
| Repositório dos autores | Material suplementar da taxonomia harmonizada DevOps — versão V1.0.0. | [GitHub](https://github.com/jdiazfernandez/devops_taxonomies.github.io/tree/V1.0.0) |
| Material de replicação | Artefatos disponibilizados pelos autores da taxonomia. | [Zenodo](https://doi.org/10.5281/zenodo.6948397) |

> [!NOTE]
> A taxonomia harmonizada de DevOps constitui o instrumento conceitual utilizado como referência. O ciclo de avaliação e evolução apresentado neste documento constitui uma proposta de continuidade da pesquisa desenvolvida no contexto do estudo de caso.

[↑ Voltar ao sumário](#sumário)

---

## Material complementar

| Artefato | Descrição | Acesso |
|----------|-----------|--------|
| Instanciação da taxonomia | Diagramas revisados dos dois cenários. | [Documentação](../instantiation/README.md) |
| Instanciação revisada | Classificações vigentes e justificativas dos dois cenários. | [XLSX](../classification/devops_classification_revised.xlsx) |
| Matriz de reavaliação | Rastreabilidade das evidências, dos ajustes e das decisões classificatórias. | [XLSX](../classification/devops_classification_reassessment_matrix.xlsx) |
| Evidências empíricas | Consulta aos relatórios de evidências e à documentação da rastreabilidade das fontes empíricas, observadas as restrições de acesso e divulgação. | [Documentação](../../evidence/README.md) |
| Análise longitudinal do pipeline | Procedimentos e resultados da análise das versões V1–V4. | [Consultar](../../pipeline/README.md) |
| Documentação da taxonomia | Organização dos artefatos relacionados à taxonomia harmonizada DevOps. | [Consultar](../README.md) |

[↑ Voltar ao sumário](#sumário)

---

## Navegação

| Destino | Acesso |
|---------|--------|
| README principal do repositório | [Voltar ao repositório](../../README.md) |
| Documentação da taxonomia DevOps | [Voltar à taxonomia](../README.md) |
| Sumário deste documento | [Voltar ao sumário](#sumário) |
| Representação do ciclo | [Consultar figura](#representação-do-ciclo) |
| Instanciação da taxonomia | [Consultar instanciações](../instantiation/README.md) |
| Instanciação revisada | [XLSX](../classification/devops_classification_revised.xlsx) |
| Matriz de reavaliação | [XLSX](../classification/devops_classification_reassessment_matrix.xlsx) |
| Diagramas revisados | [Legado](../instantiation/legacy/taxonomy_instantiation_legacy_revised.pdf) e [modernização](../instantiation/modernization/taxonomy_instantiation_modernization_revised.pdf) |
| Evidências empíricas | Consulta aos relatórios de evidências e à documentação da rastreabilidade das fontes empíricas, observadas as restrições de acesso e divulgação. [Documentação](../../evidence/README.md) |
| Análise longitudinal do pipeline | [Consultar análise](../../pipeline/README.md) |

---

*Proposta de continuidade da pesquisa sobre a adoção de práticas DevOps na modernização e no rejuvenescimento sustentável de sistemas legados.*
