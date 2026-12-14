
# Taxonomia DevOps

![Taxonomia](https://img.shields.io/badge/Taxonomia-DevOps-blue)
![Cenários](https://img.shields.io/badge/Cenários-2-blue)
![Perspectivas](https://img.shields.io/badge/Perspectivas-3-blue)
![Classificações](https://img.shields.io/badge/Classificações-120-blue)
![Modelagem](https://img.shields.io/badge/Modelagem-UML-8A2BE2)
![Diagramas](https://img.shields.io/badge/Diagramas-PDF%20%7C%20PNG-lightgrey)
![Ciclo](https://img.shields.io/badge/Ciclo_de_evolução-Proposta-lightgrey)

> Material complementar ao estudo de caso sobre a adoção de práticas DevOps na modernização de sistemas legados.


## Instrumentos da reavaliação

Consulte a [instanciação original](./classification/devops_classification.xlsx), a [revisada](./classification/devops_classification_revised.xlsx) e a [matriz de reavaliação](./classification/devops_classification_reassessment_matrix.xlsx). O [guia de leitura](./classification/README.md) explica os três ajustes preliminares, as 56 reclassificações e as 59 diferenças acumuladas, além dos limites de acesso às evidências.

- Legado revisado · [PDF](./instantiation/legacy/taxonomy_instantiation_legacy_revised.pdf) e [PNG](./instantiation/legacy/taxonomy_instantiation_legacy_revised.png)
- Modernização revisado · [PDF](./instantiation/modernization/taxonomy_instantiation_modernization_revised.pdf) e [PNG](./instantiation/modernization/taxonomy_instantiation_modernization_revised.png)

Os diagramas revisados representam os valores vigentes. Os originais são registros históricos anteriores à reavaliação.

- Legado original · [PDF](./instantiation/legacy/taxonomy_instantiation_legacy.pdf) · [PNG](./instantiation/legacy/taxonomy_instantiation_legacy.png)
- Modernização original · [PDF](./instantiation/modernization/taxonomy_instantiation_modernization.pdf) · [PNG](./instantiation/modernization/taxonomy_instantiation_modernization.png)

As imagens sem o sufixo `_revised` documentam a etapa anterior. Para as justificativas vigentes, consulte a instanciação revisada.

## Visão geral

Este diretório reúne os artefatos utilizados na instanciação da taxonomia harmonizada de DevOps proposta por Díaz et al. (2024) e apresenta uma proposta para sua utilização no acompanhamento da evolução da maturidade sociotécnica.

A taxonomia é utilizada como instrumento analítico para caracterizar as práticas DevOps observadas no contexto da modernização de sistemas legados, permitindo comparar o cenário legado com o cenário modernizado.

A aplicação da mesma estrutura conceitual aos dois cenários permite identificar mudanças, permanências e lacunas nas práticas DevOps, considerando as perspectivas Team, Management e Technology.

### Características dos artefatos

| Característica | Informação |
|----------------|------------|
| Instrumento analítico | Taxonomia harmonizada de DevOps — Díaz et al. (2024). |
| Cenários analisados | Legado e modernizado. |
| Perspectivas | Team, Management e Technology. |
| Classificações por cenário | 60 |
| Total de classificações | 120 |
| Instrumentos de classificação e reavaliação | 3 arquivos XLSX |
| Diagramas de instanciação | PDF e PNG |
| Representação conceitual | UML |
| Proposta de evolução da maturidade | Ciclo de avaliação e evolução incremental. |

> [!IMPORTANT]
> A quantidade de classificações representa a abrangência da instanciação da taxonomia, não constituindo um índice global de maturidade DevOps.

---

## Sumário

- [Visão geral](#visão-geral)
- [Acesso rápido](#acesso-rápido)
- [Estrutura do diretório](#estrutura-do-diretório)
- [Organização dos artefatos](#organização-dos-artefatos)
- [Classificação da taxonomia](#classificação-da-taxonomia)
- [Instanciação da taxonomia](#instanciação-da-taxonomia)
- [Comparação entre os cenários](#comparação-entre-os-cenários)
- [Práticas de automação do ciclo de vida da aplicação](#práticas-de-automação-do-ciclo-de-vida-da-aplicação)
- [Relação com a análise longitudinal do pipeline](#relação-com-a-análise-longitudinal-do-pipeline)
- [Ciclo de avaliação e evolução da maturidade DevOps](#ciclo-de-avaliação-e-evolução-da-maturidade-devops)
- [Rastreabilidade](#rastreabilidade)
- [Consistência interna dos artefatos](#consistência-interna-dos-artefatos)
- [Relação com os demais artefatos](#relação-com-os-demais-artefatos)
- [Sanitização e anonimização](#sanitização-e-anonimização)
- [Escopo de interpretação e limitações](#escopo-de-interpretação-e-limitações)
- [Referência conceitual](#referência-conceitual)
- [Navegação](#navegação)

---

## Acesso rápido

### Matriz de classificação

| Instrumento | Finalidade | Acesso |
|----------|:-------:|--------|
| Instanciação revisada | Classificações vigentes e justificativas dos dois cenários. | [XLSX](./classification/devops_classification_revised.xlsx) |
| Matriz de reavaliação | Rastreabilidade das evidências, dos ajustes e das decisões classificatórias. | [XLSX](./classification/devops_classification_reassessment_matrix.xlsx) |
| Instanciação original | Registro histórico das classificações anteriores aos ajustes e à reavaliação. | [XLSX](./classification/devops_classification.xlsx) |

### Instanciação da taxonomia

| Artefato | PDF | PNG |
|----------|:---:|:---:|
| Cenário legado | [Consultar](./instantiation/legacy/taxonomy_instantiation_legacy_revised.pdf) | [Visualizar](./instantiation/legacy/taxonomy_instantiation_legacy_revised.png) |
| Cenário modernizado | [Consultar](./instantiation/modernization/taxonomy_instantiation_modernization_revised.pdf) | [Visualizar](./instantiation/modernization/taxonomy_instantiation_modernization_revised.png) |

### Ciclo de evolução da maturidade DevOps

| Artefato | Formato | Acesso |
|----------|:-------:|--------|
| Representação do ciclo proposto | SVG | [Visualizar](./evolution-cycle/devops-maturity-evolution-cycle.svg) |
| Descrição das etapas do ciclo | Markdown | [Consultar](./evolution-cycle/README.md) |

### Documentação complementar

| Documento | Acesso |
|-----------|--------|
| Instanciação da Taxonomia DevOps | [README](./instantiation/README.md) |
| Ciclo Proposto de Avaliação e Evolução da Maturidade DevOps | [README](./evolution-cycle/README.md) |
| Análise longitudinal dos pipelines V1–V4 | [README](../pipeline/README.md) |
| Evidências empíricas e quantitativas | [README](../evidence/README.md) |
| Material suplementar da pesquisa | [README principal](../README.md) |

> [!TIP]
> Recomenda-se iniciar a consulta pela matriz de classificação, utilizando os diagramas de instanciação para visualizar os elementos da taxonomia, seus relacionamentos e os valores atribuídos aos dois cenários.

[↑ Voltar ao sumário](#sumário)

---

## Estrutura do diretório

```text
taxonomy/
├── README.md
├── classification/
│   ├── README.md
│   ├── devops_classification.xlsx
│   ├── devops_classification_revised.xlsx
│   └── devops_classification_reassessment_matrix.xlsx
│
├── instantiation/
│   ├── README.md
│   ├── legacy/
│   │   ├── taxonomy_instantiation_legacy_revised.pdf
│   │   ├── taxonomy_instantiation_legacy_revised.png
│   │   ├── taxonomy_instantiation_legacy.pdf
│   │   └── taxonomy_instantiation_legacy.png
│   │
│   └── modernization/
│       ├── taxonomy_instantiation_modernization_revised.pdf
│       ├── taxonomy_instantiation_modernization_revised.png
│       ├── taxonomy_instantiation_modernization.pdf
│       └── taxonomy_instantiation_modernization.png
│
└── evolution-cycle/
    ├── README.md
    └── devops-maturity-evolution-cycle.svg
```

### Organização dos subdiretórios

| Diretório | Finalidade |
|-----------|------------|
| [`classification/`](./classification/) | Registro das classificações e das justificativas associadas às evidências consideradas no estudo. |
| [`instantiation/`](./instantiation/) | Representação visual da instanciação da taxonomia nos cenários legado e modernizado. |
| [`evolution-cycle/`](./evolution-cycle/) | Proposta de utilização da taxonomia no acompanhamento da evolução da maturidade DevOps. |

[↑ Voltar ao sumário](#sumário)

---

## Organização dos artefatos

Os artefatos disponibilizados neste diretório possuem funções complementares na caracterização das práticas DevOps e na identificação de oportunidades de evolução.

A matriz registra as classificações atribuídas e suas respectivas justificativas.

Os diagramas representam os elementos da taxonomia, seus relacionamentos e os valores atribuídos aos dois cenários.

A comparação entre as instanciações permite identificar lacunas nas práticas DevOps, subsidiando a proposta de avaliação e evolução incremental da maturidade.

### Visão integrada dos artefatos

```mermaid
flowchart TD
    A["Taxonomia harmonizada DevOps"]
    B["Evidências técnicas e organizacionais"]

    A --> C["Classificação das práticas DevOps"]
    B --> C

    C --> D["Matriz de classificação"]

    D --> E["Instanciação do cenário legado"]
    D --> F["Instanciação do cenário modernizado"]

    E --> G["Comparação entre os cenários"]
    F --> G

    G --> H["Identificação das lacunas"]
    H --> I["Proposta de evolução da maturidade DevOps"]
```

A representação apresenta as relações entre os principais artefatos deste diretório, distinguindo os procedimentos realizados no estudo de caso da proposta de continuidade da pesquisa.

[↑ Voltar ao sumário](#sumário)

---

## Classificação da taxonomia

O diretório [classification/](./classification/) reúne a instanciação original, a instanciação revisada e a matriz de reavaliação científica.

O arquivo [devops_classification_revised.xlsx](./classification/devops_classification_revised.xlsx) registra as classificações atribuídas aos cenários de legado e modernização, organizadas segundo as perspectivas Team, Management e Technology.

### Perspectivas da taxonomia

| Perspectiva | Aspectos considerados |
|-------------|----------------------|
| Team | Organização das equipes, autonomia, comunicação, colaboração e compartilhamento de conhecimentos, responsabilidades e ferramentas. |
| Management | Gestão de produtos, projetos, métricas, riscos e mecanismos de feedback. |
| Technology | Automação, infraestrutura, plataforma e ciclo de vida das aplicações. |

### Distribuição das classificações

| Perspectiva | Cenário legado | Cenário modernizado | Total |
|-------------|---------------:|--------------------:|------:|
| Team | 42 | 42 | 84 |
| Management | 10 | 10 | 20 |
| Technology | 8 | 8 | 16 |
| **Total** | **60** | **60** | **120** |

A utilização da mesma estrutura conceitual e dos mesmos critérios de classificação permite comparar os valores atribuídos aos dois cenários.

### Organização da matriz de classificação

| Aba | Finalidade |
|-----|------------|
| `Instanciação de Team` | Registro das classificações da perspectiva Team. |
| `Instanciação de Management` | Registro das classificações da perspectiva Management. |
| `Instanciação Tecnologia` | Registro das classificações da perspectiva Technology. |
| `Enumerations` | Valores das enumerações utilizados na instanciação. |
| `Motivo Legado` | Justificativas associadas às classificações do cenário legado. |
| `Motivo Modernização` | Justificativas associadas às classificações do cenário modernizado. |

Os valores das enumerações utilizados na instanciação estão organizados na aba `Enumerations`, em correspondência com as enumerações representadas nos diagramas UML.

As justificativas recebem identificadores `L_XX` e `M_XX`, correspondentes, respectivamente, aos cenários de legado e modernização.

Esses identificadores permitem estabelecer rastreabilidade entre as evidências consideradas, os valores atribuídos aos elementos da taxonomia e a análise apresentada no artigo.

### Estrutura conceitual da classificação

```mermaid
flowchart TD
    A["Taxonomia harmonizada DevOps"]

    A --> B["Team"]
    A --> C["Management"]
    A --> D["Technology"]

    B --> E["42 classificações por cenário"]
    C --> F["10 classificações por cenário"]
    D --> G["8 classificações por cenário"]

    E --> H["Matriz de classificação"]
    F --> H
    G --> H

    H --> I["Cenário legado — 60"]
    H --> J["Cenário modernizado — 60"]
```

A estrutura da matriz favorece a consulta às classificações, a verificação de suas justificativas e a reutilização do instrumento em outros estudos.

**Instrumentos e rastreabilidade:** [classificação e reavaliação](./classification/README.md).

> [!NOTE]
> A reutilização da matriz em outros contextos requer a análise das evidências disponíveis e a atribuição de classificações fundamentadas nas características do contexto estudado.

[↑ Voltar ao sumário](#sumário)

---

## Instanciação da taxonomia

O diretório [instantiation/](./instantiation/) contém as representações visuais da aplicação da taxonomia aos dois cenários considerados no estudo.

As representações utilizam a notação UML e são disponibilizadas nos formatos PDF e PNG.

Os diagramas complementam a matriz de classificação, permitindo visualizar os elementos da taxonomia, seus relacionamentos e os valores atribuídos durante a instanciação.

### Cenário legado

A instanciação do cenário legado representa as condições organizacionais e tecnológicas identificadas antes das ações de modernização dos sistemas analisados.

[![Instanciação da taxonomia DevOps no cenário legado](./instantiation/legacy/taxonomy_instantiation_legacy_revised.png)](./instantiation/legacy/taxonomy_instantiation_legacy_revised.pdf)

*Figura 1 – Instanciação da taxonomia harmonizada DevOps no cenário legado.*

| Formato | Acesso |
|---------|--------|
| PDF | [Consultar diagrama](./instantiation/legacy/taxonomy_instantiation_legacy_revised.pdf) |
| PNG | [Consultar imagem](./instantiation/legacy/taxonomy_instantiation_legacy_revised.png) |

### Cenário modernizado

A instanciação do cenário modernizado representa as condições identificadas durante a modernização dos sistemas legados e a consolidação incremental de suas funcionalidades no portal corporativo de informações históricas de RH.

A adoção de uma arquitetura e de uma plataforma corporativas favoreceu a integração das ferramentas, a colaboração entre as equipes e o alinhamento dos objetivos em torno do produto.

Entretanto, permaneceram limitações relacionadas à autonomia das equipes, à gestão integrada do ciclo de vida do produto e à automação das atividades de desenvolvimento e operação.

[![Instanciação da taxonomia DevOps no cenário modernizado](./instantiation/modernization/taxonomy_instantiation_modernization_revised.png)](./instantiation/modernization/taxonomy_instantiation_modernization_revised.pdf)

*Figura 2 – Instanciação da taxonomia harmonizada DevOps no cenário modernizado.*

| Formato | Acesso |
|---------|--------|
| PDF | [Consultar diagrama](./instantiation/modernization/taxonomy_instantiation_modernization_revised.pdf) |
| PNG | [Consultar imagem](./instantiation/modernization/taxonomy_instantiation_modernization_revised.png) |

### Formatos de disponibilização

| Formato | Finalidade |
|---------|------------|
| PDF | Inspeção detalhada dos elementos, relacionamentos e valores atribuídos. |
| PNG | Visualização direta dos diagramas no repositório e consulta à sua estrutura geral. |

Recomenda-se a utilização dos arquivos PDF para a inspeção detalhada dos diagramas.

A descrição dos cenários, as convenções de representação, a rastreabilidade das classificações e as limitações associadas à interpretação dos diagramas estão disponíveis no seguinte documento:

**[Instanciação da Taxonomia DevOps](./instantiation/README.md)**

[↑ Voltar ao sumário](#sumário)

---

## Comparação entre os cenários

A aplicação da mesma taxonomia aos dois cenários permite realizar uma comparação estruturada das práticas DevOps identificadas antes e durante as ações de modernização.

```mermaid
flowchart TD
    A["Cenário legado"]
    B["Instanciação da taxonomia no cenário legado"]
    C["Ações de modernização"]
    D["Cenário modernizado"]
    E["Instanciação da taxonomia no cenário modernizado"]

    A --> B
    A --> C --> D --> E

    B --> F["Comparação entre as instanciações"]
    E --> F

    F --> G["Mudanças identificadas"]
    F --> H["Permanências identificadas"]
    F --> I["Lacunas nas práticas DevOps"]
```

### Aspectos considerados na comparação

| Aspecto | Finalidade |
|---------|------------|
| Mudanças | Identificar diferenças entre as classificações atribuídas aos dois cenários. |
| Permanências | Identificar elementos cujas classificações permaneceram inalteradas. |
| Lacunas | Identificar práticas ausentes, incipientes ou parcialmente incorporadas. |
| Contexto organizacional | Interpretar as classificações considerando as condições de trabalho e organização das equipes. |
| Contexto tecnológico | Interpretar as classificações considerando as ferramentas, a arquitetura e os mecanismos de automação disponíveis. |

A comparação possui caráter descritivo e analítico.

A presença de determinada prática no cenário modernizado não implica, isoladamente, que a modernização tenha causado sua adoção.

A classificação de uma prática como ausente requer evidências suficientes de sua não adoção no escopo analisado. A insuficiência de evidências, isoladamente, não fundamenta essa classificação.

> [!IMPORTANT]
> A quantidade de classificações alteradas entre os cenários não constitui um índice de maturidade DevOps, considerando que os elementos da taxonomia possuem naturezas e critérios de classificação distintos.

[↑ Voltar ao sumário](#sumário)

---

## Práticas de automação do ciclo de vida da aplicação

A perspectiva Technology contempla práticas relacionadas à automação do ciclo de vida da aplicação, representadas na classe ALM e na interface `ALM_Interface`.

Entre as classificações atribuídas aos cenários, destacam-se as práticas relacionadas à entrega, à implantação e à recuperação da aplicação.

### Automação nas perspectivas Team e Technology

#### Classificações vigentes após a reavaliação

A tabela apresenta os valores consolidados das práticas da equipe (Team) e das capacidades tecnológicas (Technology) nos dois cenários.

| Elemento | Legado | Modernização | Justificativas |
|---|---|---|---|
| T_38 | ad hoc | partial | L_28 / M_33 |
| T_39 | absent | partial | L_29 / M_34 |
| TC_05 | partial | present | L_47 / M_52 |
| TC_06 | partial | partial | L_48 / M_53 |
| TC_08 | partial | partial | L_50 / M_55 |

#### Registro histórico anterior à reavaliação

Os valores da tabela histórica abaixo foram substituídos na reavaliação e não representam as classificações vigentes.

| Prática | Cenário legado | Cenário modernizado | Justificativas |
|---------|:--------------:|:-------------------:|----------------|
| Continuous Delivery | `absent` | `partial` | `L_47` / `M_52` |
| Continuous Deployment | `absent` | `partial` | `L_48` / `M_53` |
| Recovery Automation | `absent` | `partial` | `L_50` / `M_55` |

### Capacidades e limitações identificadas

| Prática | Capacidades identificadas | Limitações identificadas |
|---------|--------------------------|--------------------------|
| Continuous Delivery | Versionamento por tags, conteinerização, automação da construção e fluxo corporativo padronizado. | Ausência de evidências de construção única e promoção do mesmo artefato entre ambientes. |
| Continuous Deployment | Execução automatizada da implantação por meio da plataforma corporativa. | Acionamento manual da publicação e ausência de promoção automática entre ambientes. |
| Recovery Automation | Implantação automatizada de uma versão anterior por meio da plataforma corporativa. | Identificação manual da falha e acionamento manual do rollback. |

Na perspectiva Technology, a preparação automatizada de versões pela plataforma corporativa sustenta a classificação `present` para a entrega contínua (TC_05) na modernização. A implantação (TC_06) e a recuperação (TC_08) são automatizadas na execução, mas dependem de acionamento humano e permanecem classificadas como `partial`.

### Distinção entre Team e Technology

A tabela apresenta as classificações vigentes após a reavaliação. A disponibilidade de mecanismos tecnológicos de automação não implica, isoladamente, a adoção da prática correspondente pela equipe.

| Prática | Team — legado | Team — modernizado | Technology — legado | Technology — modernizado |
|---------|:-------------:|:------------------:|:-------------------:|:------------------------:|
| Continuous Delivery | `ad hoc` | `partial` | `partial` | `present` |
| Continuous Deployment | `absent` | `partial` | `partial` | `partial` |
| Recovery Automation | — | — | `partial` | `partial` |

O travessão indica que a comparação não inclui uma prática correspondente de Team para TC_08.

A construção única e a promoção do mesmo artefato entre ambientes são oportunidades de aprimoramento. A promoção automática não é requisito para atribuir `present` a TC_05.

Na perspectiva Team, a classificação considera a incorporação dos mecanismos de automação ao fluxo de trabalho da equipe. No cenário modernizado, identificamos a adoção parcial das práticas de entrega e implantação contínuas, embora permaneçam limitações relacionadas à integração das atividades e à necessidade de intervenções humanas.

> [!IMPORTANT]
> A coincidência dos valores de T_39 e TC_06 na modernização decorre de julgamentos distintos sobre a prática da equipe e a capacidade tecnológica.

As justificativas completas podem ser consultadas nos seguintes artefatos:

| Artefato | Acesso |
|----------|--------|
| Instanciação revisada | [XLSX](./classification/devops_classification_revised.xlsx) |
| Matriz de reavaliação | [XLSX](./classification/devops_classification_reassessment_matrix.xlsx) |
| Instanciação original | [XLSX](./classification/devops_classification.xlsx) |
| Documentação da instanciação | [README](./instantiation/README.md) |
| Diagrama do cenário modernizado | [PDF](./instantiation/modernization/taxonomy_instantiation_modernization_revised.pdf) |

[↑ Voltar ao sumário](#sumário)

---

## Relação com a análise longitudinal do pipeline

A análise longitudinal dos pipelines V1–V4 complementa a instanciação da taxonomia DevOps por meio da extração e da classificação automatizada das evidências observáveis nos artefatos técnicos.

Entretanto, a classificação da automação do pipeline e a classificação das práticas na instanciação da taxonomia possuem escopos distintos.

### Comparação entre os procedimentos analíticos

| Aspecto | Análise longitudinal do pipeline | Instanciação da taxonomia |
|---------|----------------------------------|---------------------------|
| Instrumento | Rubrica determinística específica do estudo. | Taxonomia harmonizada DevOps. |
| Escopo | Automação observável nos artefatos técnicos V1–V4. | Práticas DevOps identificadas no contexto do estudo de caso. |
| Evidências | Arquivos técnicos das versões analisadas. | Evidências técnicas, organizacionais e mecanismos da plataforma corporativa. |
| Procedimento | Extração automática de evidências e classificação determinística. | Classificação fundamentada nas evidências consideradas pelo pesquisador. |
| Resultado | Nível de automação do pipeline por versão. | Classificações das práticas nas perspectivas Team, Management e Technology. |

### Integração das evidências

```mermaid
flowchart TD
    A["Artefatos técnicos V1–V4"]
    B["Extração automática de evidências"]
    C["Rubrica determinística"]
    D["Classificação da automação do pipeline"]

    E["Evidências organizacionais"]
    F["Processos de trabalho"]
    G["Mecanismos da plataforma corporativa"]
    H["Taxonomia harmonizada DevOps"]

    I["Classificação sociotécnica"]
    J["Matriz de classificação"]
    K["Diagramas de instanciação"]

    A --> B --> C --> D

    B --> I
    E --> I
    F --> I
    G --> I
    H --> I

    I --> J --> K
```

A ausência de evidências de deploy, promoção ou rollback automatizados nos artefatos técnicos dos pipelines não comprova a inexistência dessas capacidades em mecanismos externos ao pipeline.

Essa distinção permite compreender as classificações atribuídas às práticas de entrega, implantação e recuperação na perspectiva Technology, sem modificar os resultados determinísticos da análise longitudinal dos pipelines.

### Síntese da classificação da automação do pipeline

| Versão | Nível | Classificação |
|--------|:-----:|---------------|
| V1 | 2 | Inicial / Ad hoc |
| V2 | 3 | Parcial / Emergente |
| V3 | 3 | Parcial / Emergente |
| V4 | 3 | Parcial / Emergente |

Esses níveis representam a maturidade das práticas de automação do pipeline segundo a rubrica específica implementada no notebook.

Não representam uma classificação global da maturidade DevOps da equipe, do projeto ou da organização.

> [!NOTE]
> As evidências extraídas pelo notebook complementam a instanciação da taxonomia, mas não substituem a análise das evidências organizacionais e tecnológicas realizada pelo pesquisador.

### Artefatos relacionados

| Artefato | Acesso |
|----------|--------|
| Documentação da análise longitudinal | [README](../pipeline/README.md) |
| Notebook de análise técnica | [IPYNB](../pipeline/notebooks/pipeline_technical_analysis_colab.ipynb) |
| Notebook de geração do relatório | [IPYNB](../pipeline/notebooks/generate-analysis-html.ipynb) |
| Relatório da análise técnica | [HTML](../pipeline/reports/pipeline-technical-analysis.html) |

[↑ Voltar ao sumário](#sumário)

---

## Ciclo de avaliação e evolução da maturidade DevOps

O diretório [evolution-cycle/](./evolution-cycle/) apresenta uma proposta de utilização da taxonomia DevOps como instrumento de diagnóstico e de orientação da evolução incremental das práticas.

A proposta considera a identificação das lacunas, o planejamento das melhorias, a evolução das práticas e a reinstanciação periódica da taxonomia, associada à validação independente das classificações.

### Representação do ciclo proposto

[![Ciclo proposto de avaliação e evolução da maturidade DevOps](./evolution-cycle/devops-maturity-evolution-cycle.svg)](./evolution-cycle/devops-maturity-evolution-cycle.svg)

*Figura 3 – Ciclo proposto de avaliação e evolução da maturidade DevOps.*

### Etapas do ciclo

| Etapa | Finalidade | Situação no estudo |
|-------|------------|-------------------|
| Instanciação da taxonomia | Caracterizar as práticas DevOps identificadas no contexto analisado. | Realizada. |
| Identificação das lacunas | Identificar oportunidades de evolução a partir das classificações atribuídas. | Realizada. |
| Planejamento das melhorias | Priorizar as oportunidades de melhoria considerando o contexto organizacional e tecnológico. | Proposta de continuidade. |
| Evolução das práticas DevOps | Incorporar incrementalmente as melhorias planejadas. | Proposta de continuidade. |

```mermaid
flowchart TD
    A["Instanciação da taxonomia"]
    B["Identificação das lacunas"]
    C["Planejamento das melhorias"]
    D["Evolução das práticas DevOps"]

    A --> B --> C --> D
    D -->|Reinstanciação periódica| A
```

A reinstanciação periódica permite propor o acompanhamento das mudanças nas práticas DevOps ao longo do tempo.

A validação independente das classificações constitui uma oportunidade de continuidade da pesquisa, contribuindo para avaliar a consistência das classificações atribuídas.

### Exemplos de oportunidades de investigação

| Prática | Oportunidade de melhoria a investigar |
|---------|---------------------------------------|
| Continuous Delivery | Construção única e promoção do mesmo artefato entre ambientes. |
| Continuous Deployment | Integração entre validação do código e acionamento automatizado da implantação. |
| Continuous Testing | Incorporação de testes automatizados ao fluxo de integração. |
| Continuous Monitoring | Integração das ferramentas de monitoramento e sistematização do feedback. |
| Recovery Automation | Integração entre a detecção de falhas e os mecanismos de recuperação. |

As oportunidades apresentadas possuem caráter ilustrativo e não constituem um plano de melhorias aprovado ou implementado.

> [!IMPORTANT]
> O ciclo constitui uma proposta de continuidade da pesquisa e ainda não foi integralmente executado ou validado empiricamente no estudo de caso.

### Documentação complementar

**[Ciclo Proposto de Avaliação e Evolução da Maturidade DevOps](./evolution-cycle/README.md)**

[↑ Voltar ao sumário](#sumário)

---

## Rastreabilidade

A classificação utiliza identificadores `L_XX` e `M_XX` para relacionar as justificativas dos cenários de legado e modernização, respectivamente, às evidências consideradas na análise.

Esses identificadores permitem estabelecer correspondência entre os elementos da taxonomia, os valores atribuídos, as justificativas registradas e os resultados apresentados no artigo.

### Identificadores utilizados na pesquisa

| Identificador | Finalidade | Localização |
|---------------|------------|-------------|
| `L_XX` | Justificativas associadas às classificações do cenário legado. | Aba `Motivo Legado`. |
| `M_XX` | Justificativas associadas às classificações do cenário modernizado. | Aba `Motivo Modernização`. |
| `Q_XX` | Indicadores quantitativos utilizados na caracterização empírica do estudo. | Relatórios de evidências quantitativas. |

Os códigos `L_XX` e `M_XX` possuem finalidade distinta dos identificadores `Q_XX`.

Essa separação permite distinguir as justificativas das classificações sociotécnicas dos indicadores quantitativos descritivos e observacionais.

### Cadeia de rastreabilidade das classificações

```mermaid
flowchart TD
    A["Evidências técnicas e organizacionais"]
    B["Justificativas L_XX e M_XX"]
    C["Classificação dos elementos da taxonomia"]
    D["Matriz de classificação"]
    E["Instanciação do cenário legado"]
    F["Instanciação do cenário modernizado"]
    G["Comparação entre os cenários"]
    H["Resultados discutidos no artigo"]

    A --> B --> C --> D

    D --> E
    D --> F

    E --> G
    F --> G

    G --> H
```

### Rastreabilidade integrada

```mermaid
flowchart TD
    A["Evidências empíricas"]
    B["Artefatos técnicos V1–V4"]
    C["Evidências organizacionais e tecnológicas"]

    A --> D["Indicadores quantitativos Q_XX"]

    B --> E["Notebook reproduzível"]
    E --> F["Evidências técnicas extraídas"]
    F --> G["Classificação determinística do pipeline"]

    A --> H["Justificativas L_XX e M_XX"]
    F --> H
    C --> H

    H --> I["Matriz de classificação"]
    I --> J["Diagramas de instanciação"]

    D --> K["Análise integrada dos resultados"]
    G --> K
    J --> K
```

A representação apresenta as relações entre os diferentes procedimentos analíticos e os artefatos utilizados na pesquisa.

Não constitui um fluxo integralmente automatizado de classificação das práticas DevOps.

> [!NOTE]
> Não se pressupõe uma correspondência direta ou individual entre cada indicador quantitativo `Q_XX` e cada justificativa `L_XX` ou `M_XX`.

[↑ Voltar ao sumário](#sumário)

---

## Consistência interna dos artefatos

A correspondência entre os valores registrados na matriz de classificação e os valores representados nos diagramas constitui um critério de consistência interna dos artefatos.

### Funções complementares

| Artefato | Função |
|----------|--------|
| Evidências empíricas | Fundamentar a caracterização quantitativa e temporal do estudo. |
| Artefatos técnicos V1–V4 | Fundamentar a análise longitudinal das práticas de automação do pipeline. |
| Justificativas L_XX e M_XX | Fundamentar as classificações atribuídas aos elementos da taxonomia. |
| Matriz de classificação | Registrar os valores atribuídos e suas justificativas. |
| Diagramas de instanciação | Representar os elementos da taxonomia, seus relacionamentos e os valores atribuídos. |
| Ciclo de evolução | Representar a proposta de utilização da taxonomia no acompanhamento da evolução das práticas DevOps. |

### Critérios de consistência

| Critério | Finalidade |
|----------|------------|
| Evidências e justificativas | Verificar a fundamentação das classificações atribuídas. |
| Justificativas e matriz | Verificar a correspondência entre as classificações e suas justificativas. |
| Matriz e diagramas | Verificar a correspondência entre os valores registrados e representados. |
| Enumerações e classificações | Verificar a utilização dos valores previstos na estrutura conceitual da taxonomia. |
| Documentação e artefatos | Preservar a coerência entre os procedimentos descritos e os materiais disponibilizados. |

A verificação dessa correspondência favorece a identificação de inconsistências entre os artefatos.

Entretanto, não substitui a validação independente das classificações atribuídas durante o estudo de caso.

[↑ Voltar ao sumário](#sumário)

---

## Relação com os demais artefatos

Os artefatos deste diretório devem ser interpretados em conjunto com as demais evidências disponibilizadas no repositório.

### Conjuntos de artefatos da pesquisa

| Diretório | Finalidade | Documentação |
|-----------|------------|--------------|
| [`evidence/`](../evidence/) | Caracterização quantitativa, descritiva e temporal do estudo. | [README](../evidence/README.md) |
| [`pipeline/`](../pipeline/) | Análise longitudinal das práticas de automação observáveis nos artefatos técnicos V1–V4. | [README](../pipeline/README.md) |
| [`taxonomy/`](./) | Classificação sociotécnica, instanciação e proposta de evolução das práticas DevOps. | Este documento. |

### Integração metodológica

```mermaid
flowchart TD
    A["Material suplementar da pesquisa"]

    A --> B["evidence/"]
    A --> C["pipeline/"]
    A --> D["taxonomy/"]

    B --> E["Caracterização quantitativa e temporal"]
    C --> F["Análise longitudinal da automação"]
    D --> G["Caracterização sociotécnica"]

    E --> H["Análise integrada dos resultados"]
    F --> H
    G --> H

    H --> I["Identificação das lacunas"]
    I --> J["Proposta de evolução da maturidade DevOps"]
```

A utilização complementar desses conjuntos permite caracterizar diferentes aspectos das práticas DevOps identificadas no estudo de caso.

Os indicadores quantitativos complementam a análise qualitativa, enquanto as evidências técnicas extraídas dos artefatos dos pipelines contribuem para fundamentar as classificações relacionadas à automação.

A instanciação da taxonomia integra essas evidências às características organizacionais e tecnológicas consideradas no estudo.

[↑ Voltar ao sumário](#sumário)

---

## Sanitização e anonimização

Os artefatos destinados à disponibilização pública devem ser submetidos a procedimentos de sanitização destinados a reduzir a exposição de informações capazes de identificar a instituição e os participantes do estudo.

### Informações consideradas na sanitização

| Categoria | Informações consideradas |
|-----------|--------------------------|
| Identificação pessoal | Nomes, identificadores e endereços de e-mail. |
| Identificação institucional | Nomes, marcas e identificadores institucionais. |
| Sistemas internos | Informações capazes de identificar sistemas e serviços internos. |
| Infraestrutura | Endereços de rede, URLs internas e informações sensíveis dos ambientes. |
| Configurações | Credenciais, tokens e outros valores sensíveis. |

Informações capazes de identificar direta ou indiretamente a organização, seus participantes, sistemas internos ou infraestrutura devem ser removidas ou substituídas por valores neutros, quando necessário.

A sanitização deve preservar as classificações, justificativas e evidências técnicas necessárias à compreensão dos resultados.

Os artefatos originais não sanitizados devem permanecer fora do repositório público.

A sanitização reduz os riscos de identificação, mas não constitui garantia de anonimização integral.

> [!IMPORTANT]
> A disponibilização dos artefatos sanitizados não implica a disponibilização das fontes originais, das regras privadas de substituição ou do acesso aos ambientes internos da instituição.

[↑ Voltar ao sumário](#sumário)

---

## Escopo de interpretação e limitações

A instanciação representa as práticas DevOps identificadas a partir das evidências disponíveis no contexto e no recorte temporal do estudo de caso.

### Limitações metodológicas

| Limitação | Descrição |
|-----------|-----------|
| Contexto do estudo | As classificações representam as condições organizacionais e tecnológicas analisadas. |
| Recorte temporal | Os resultados consideram as evidências disponíveis no período analisado. |
| Abrangência das evidências | A ausência de evidências não comprova necessariamente a inexistência de uma prática fora do escopo considerado. |
| Causalidade | A comparação entre os cenários não estabelece, isoladamente, relações de causalidade. |
| Maturidade DevOps | A quantidade de classificações alteradas não constitui um índice global de maturidade. |
| Consistência interna | A correspondência entre matriz e diagramas não substitui a validação independente das classificações. |
| Análise automatizada | A rubrica do pipeline não representa a maturidade DevOps global da equipe, do projeto ou da organização. |
| Sanitização | A proteção das informações institucionais limita a reprodução integral da coleta das evidências originais. |
| Generalização | Os resultados não devem ser generalizados para contextos não abrangidos pelo estudo. |
| Ciclo de evolução | A proposta ainda não foi integralmente executada ou validada empiricamente. |

### Continuidade da pesquisa

| Oportunidade | Finalidade |
|--------------|------------|
| Validação independente das classificações | Avaliar a consistência das classificações atribuídas. |
| Reinstanciação periódica da taxonomia | Acompanhar as mudanças nas práticas DevOps ao longo do tempo. |
| Ampliação das evidências quantitativas | Complementar a caracterização das práticas e dos resultados observados. |
| Aplicação do ciclo proposto | Investigar sua contribuição para a evolução incremental das práticas DevOps. |
| Avaliação em outros contextos | Investigar a aplicabilidade e as limitações dos instrumentos utilizados. |
| Avaliação do rejuvenescimento | Investigar a contribuição da evolução das práticas DevOps para a evolução sustentável dos sistemas legados. |

Os resultados devem ser interpretados considerando as características do contexto organizacional e tecnológico estudado.

> [!WARNING]
> A instanciação da taxonomia não representa uma avaliação geral da maturidade DevOps da instituição e não deve ser generalizada para sistemas, equipes ou períodos não abrangidos pelas evidências analisadas.

[↑ Voltar ao sumário](#sumário)

---

## Referência conceitual

Díaz et al. (2024). Harmonizing DevOps taxonomies — A grounded theory study. Journal of Systems and Software.

A estrutura conceitual, os nomes dos elementos e os valores das enumerações utilizados na instanciação tomam como referência o material disponibilizado pelos autores da taxonomia.

### Material suplementar da taxonomia original

| Recurso | Descrição | Acesso |
|---------|-----------|--------|
| Repositório dos autores | Material suplementar da taxonomia harmonizada DevOps — versão V1.0.0. | [GitHub](https://github.com/jdiazfernandez/devops_taxonomies.github.io/tree/V1.0.0) |
| Material de replicação | Artefatos disponibilizados pelos autores da taxonomia. | [Zenodo](https://doi.org/10.5281/zenodo.6948397) |

### Distinção entre os instrumentos

| Instrumento | Origem |
|-------------|--------|
| Taxonomia harmonizada DevOps | Díaz et al. (2024). |
| Matriz de classificação dos cenários | Elaborada no contexto deste estudo. |
| Diagramas de instanciação | Elaborados no contexto deste estudo, tomando como referência a taxonomia harmonizada. |
| Rubrica determinística da automação do pipeline | Desenvolvida no contexto deste estudo. |
| Ciclo de avaliação e evolução da maturidade DevOps | Proposta desenvolvida no contexto deste estudo. |

Essa distinção permite identificar os instrumentos utilizados como referência conceitual e os artefatos desenvolvidos durante a pesquisa.

[↑ Voltar ao sumário](#sumário)

---

## Navegação

| Destino | Acesso |
|---------|--------|
| README principal do repositório | [Voltar ao repositório](../README.md) |
| Sumário deste documento | [Voltar ao sumário](#sumário) |
| Instanciação revisada | [XLSX](./classification/devops_classification_revised.xlsx) |
| Matriz de reavaliação | [XLSX](./classification/devops_classification_reassessment_matrix.xlsx) |
| Instanciação original | [XLSX](./classification/devops_classification.xlsx) |
| Documentação da instanciação | [Consultar README](./instantiation/README.md) |
| Instanciação do cenário legado | [Consultar PDF](./instantiation/legacy/taxonomy_instantiation_legacy_revised.pdf) |
| Instanciação do cenário modernizado | [Consultar PDF](./instantiation/modernization/taxonomy_instantiation_modernization_revised.pdf) |
| Ciclo de evolução da maturidade DevOps | [Consultar README](./evolution-cycle/README.md) |
| Representação do ciclo proposto | [Consultar SVG](./evolution-cycle/devops-maturity-evolution-cycle.svg) |
| Evidências empíricas e quantitativas | [Consultar README](../evidence/README.md) |
| Análise longitudinal do pipeline | [Consultar README](../pipeline/README.md) |
| Notebook de análise técnica | [Consultar IPYNB](../pipeline/notebooks/pipeline_technical_analysis_colab.ipynb) |
| Relatório da análise técnica | [Consultar HTML](../pipeline/reports/pipeline-technical-analysis.html) |

---

*Material complementar ao estudo de caso sobre a adoção de práticas DevOps na modernização de sistemas legados.*
