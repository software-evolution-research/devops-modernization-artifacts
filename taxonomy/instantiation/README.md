
# Instanciação da Taxonomia DevOps

![Cenários](https://img.shields.io/badge/Cenários-2-blue)
![Perspectivas](https://img.shields.io/badge/Perspectivas-3-blue)
![Classificações por cenário](https://img.shields.io/badge/Classificações_por_cenário-60-blue)
![UML](https://img.shields.io/badge/Modelagem-UML-8A2BE2)
![Formatos](https://img.shields.io/badge/Formatos-PDF%20%7C%20PNG-lightgrey)

> Material complementar ao estudo de caso sobre a adoção de práticas DevOps na modernização de sistemas legados.


## Instrumentos da reavaliação

Consulte a [instanciação original](../classification/devops_classification.xlsx), a [revisada](../classification/devops_classification_revised.xlsx) e a [matriz de reavaliação](../classification/devops_classification_reassessment_matrix.xlsx). O [guia de leitura](../classification/README.md) explica os três ajustes preliminares, as 56 reclassificações e as 59 diferenças acumuladas, além dos limites de acesso às evidências.

- Legado revisado · [PDF](../instantiation/legacy/taxonomy_instantiation_legacy_revised.pdf) e [PNG](../instantiation/legacy/taxonomy_instantiation_legacy_revised.png)
- Modernização revisado · [PDF](../instantiation/modernization/taxonomy_instantiation_modernization_revised.pdf) e [PNG](../instantiation/modernization/taxonomy_instantiation_modernization_revised.png)

Os diagramas revisados representam os valores vigentes. Os originais são registros históricos anteriores à reavaliação.

- Legado original · [PDF](./legacy/taxonomy_instantiation_legacy.pdf) · [PNG](./legacy/taxonomy_instantiation_legacy.png)
- Modernização original · [PDF](./modernization/taxonomy_instantiation_modernization.pdf) · [PNG](./modernization/taxonomy_instantiation_modernization.png)

As imagens sem o sufixo `_revised` documentam a etapa anterior. Para as justificativas vigentes, consulte a instanciação revisada.

## Visão geral

Este diretório contém as representações da instanciação da taxonomia harmonizada de DevOps proposta por Díaz et al. (2024), utilizada como instrumento analítico no estudo de caso sobre a modernização de sistemas legados em uma instituição pública brasileira.

A instanciação foi realizada considerando dois cenários: o cenário legado e o cenário modernizado. A utilização da mesma taxonomia permite comparar as práticas DevOps identificadas nos dois cenários, considerando as perspectivas Team, Management e Technology.

### Indicadores da instanciação

| Indicador | Quantidade |
|-----------|-----------:|
| Cenários analisados | 2 |
| Perspectivas da taxonomia | 3 |
| Classificações por cenário | 60 |
| Classificações nos dois cenários | 120 |
| Diagramas originais (históricos) | 2 |
| Diagramas revisados (vigentes) | 2 |
| Formatos de disponibilização | 2 |
| Arquivos de diagramas | 8 |
| Instrumentos de classificação e reavaliação | 3 |

> [!IMPORTANT]
> A quantidade de classificações representa a abrangência da instanciação realizada no estudo de caso e não constitui um índice de maturidade DevOps.

---

## Sumário

- [Visão geral](#visão-geral)
- [Acesso rápido](#acesso-rápido)
- [Estrutura do diretório](#estrutura-do-diretório)
- [Cenário legado](#cenário-legado)
- [Cenário modernizado](#cenário-modernizado)
- [Convenções de representação](#convenções-de-representação)
- [Correspondência com a matriz de classificação](#correspondência-com-a-matriz-de-classificação)
- [Práticas de automação do ciclo de vida da aplicação](#práticas-de-automação-do-ciclo-de-vida-da-aplicação)
- [Relação com a análise longitudinal do pipeline](#relação-com-a-análise-longitudinal-do-pipeline)
- [Rastreabilidade das classificações](#rastreabilidade-das-classificações)
- [Consistência interna dos artefatos](#consistência-interna-dos-artefatos)
- [Formatos de disponibilização](#formatos-de-disponibilização)
- [Escopo e limitações](#escopo-e-limitações)
- [Relação com o ciclo de evolução da maturidade DevOps](#relação-com-o-ciclo-de-evolução-da-maturidade-devops)
- [Referência conceitual](#referência-conceitual)
- [Navegação](#navegação)

---

## Acesso rápido

### Diagramas de instanciação

| Cenário | PDF | PNG | Descrição |
|---------|:---:|:---:|-----------|
| Legado | [PDF](./legacy/taxonomy_instantiation_legacy_revised.pdf) | [PNG](./legacy/taxonomy_instantiation_legacy_revised.png) | Condições identificadas antes das ações de modernização. |
| Modernizado | [PDF](./modernization/taxonomy_instantiation_modernization_revised.pdf) | [PNG](./modernization/taxonomy_instantiation_modernization_revised.png) | Condições identificadas durante a modernização dos sistemas legados. |

### Artefatos complementares

| Artefato | Finalidade | Acesso |
|----------|------------|--------|
| Instanciação revisada | Classificações vigentes e justificativas dos dois cenários. | [XLSX](../classification/devops_classification_revised.xlsx) |
| Matriz de reavaliação | Rastreabilidade das evidências, dos ajustes e das decisões classificatórias. | [XLSX](../classification/devops_classification_reassessment_matrix.xlsx) |
| Instanciação original | Registro histórico das classificações anteriores aos ajustes e à reavaliação. | [XLSX](../classification/devops_classification.xlsx) |
| Evidências empíricas | Consulta aos relatórios de evidências e à documentação da rastreabilidade das fontes empíricas, observadas as restrições de acesso e divulgação. | [Documentação](../../evidence/README.md) |
| Análise longitudinal do pipeline | Consulta às evidências técnicas das versões V1–V4 | [Diretório pipeline](../../pipeline/) |
| Ciclo de evolução da maturidade DevOps | Consulta à proposta de avaliação e evolução incremental | [Documento](../evolution-cycle/README.md) |
| Documentação da taxonomia | Consulta à organização dos artefatos relacionados à taxonomia | [README](../README.md) |

> [!TIP]
> Para a inspeção detalhada dos atributos, operações, relacionamentos e valores atribuídos durante a instanciação, recomenda-se a utilização dos arquivos PDF.

[↑ Voltar ao sumário](#sumário)

---

## Estrutura do diretório

```text
instantiation/
├── README.md
├── legacy/
│   ├── taxonomy_instantiation_legacy_revised.pdf
│   ├── taxonomy_instantiation_legacy_revised.png
│   ├── taxonomy_instantiation_legacy.pdf
│   └── taxonomy_instantiation_legacy.png
└── modernization/
    ├── taxonomy_instantiation_modernization_revised.pdf
    ├── taxonomy_instantiation_modernization_revised.png
    ├── taxonomy_instantiation_modernization.pdf
    └── taxonomy_instantiation_modernization.png
```

| Diretório | Conteúdo |
|-----------|----------|
| [`legacy/`](./legacy/) | Representações da instanciação da taxonomia no cenário legado. |
| [`modernization/`](./modernization/) | Representações da instanciação da taxonomia no cenário modernizado. |

Os dois diretórios utilizam a mesma estrutura de disponibilização, permitindo consultar e comparar os diagramas nos formatos PDF e PNG.

[↑ Voltar ao sumário](#sumário)

---

## Cenário legado

A instanciação do cenário legado representa as condições organizacionais e tecnológicas identificadas antes das ações de modernização dos sistemas analisados.

Nesse cenário, observa-se a predominância da especialização funcional das equipes, a utilização de tecnologias heterogêneas, o compartilhamento limitado de conhecimentos, responsabilidades e ferramentas, além da realização predominantemente manual das atividades de desenvolvimento e operação.

### Diagrama de instanciação

[![Instanciação da taxonomia DevOps no cenário legado](./legacy/taxonomy_instantiation_legacy_revised.png)](./legacy/taxonomy_instantiation_legacy_revised.pdf)

*Instanciação da taxonomia harmonizada DevOps no cenário legado.*

### Arquivos disponíveis

| Arquivo | Formato | Acesso |
|---------|:-------:|--------|
| `taxonomy_instantiation_legacy_revised.pdf` | PDF | [Consultar diagrama](./legacy/taxonomy_instantiation_legacy_revised.pdf) |
| `taxonomy_instantiation_legacy_revised.png` | PNG | [Consultar imagem](./legacy/taxonomy_instantiation_legacy_revised.png) |

As classificações atribuídas aos elementos da taxonomia e suas respectivas justificativas podem ser consultadas na [matriz de classificação](../classification/devops_classification_revised.xlsx).

[↑ Voltar ao sumário](#sumário)

---

## Cenário modernizado

A instanciação do cenário modernizado representa as condições identificadas durante a modernização dos sistemas legados e a consolidação de suas funcionalidades no portal corporativo de informações históricas de RH.

A adoção de uma arquitetura e de uma plataforma corporativas favoreceu a integração das ferramentas utilizadas nas atividades de desenvolvimento e operação, o compartilhamento de conhecimentos e responsabilidades e o alinhamento dos objetivos das equipes em torno do produto.

Entretanto, permaneceram limitações relacionadas à autonomia das equipes, à gestão integrada do ciclo de vida do produto e à automação das atividades de desenvolvimento e operação.

A utilização dos mecanismos de automação disponibilizados pela plataforma corporativa favoreceu a padronização das atividades relacionadas à entrega, à implantação e à recuperação da aplicação.

Embora esses mecanismos automatizem parte das atividades, a integração do código entre branches, o versionamento por tags, o acionamento da implantação, a identificação de falhas e o acionamento do rollback ainda dependem de intervenções humanas.

Dessa forma, a existência de mecanismos de automação não implica, isoladamente, a adoção consolidada das práticas de entrega contínua, implantação contínua e recuperação automatizada.

### Diagrama de instanciação

[![Instanciação da taxonomia DevOps no cenário modernizado](./modernization/taxonomy_instantiation_modernization_revised.png)](./modernization/taxonomy_instantiation_modernization_revised.pdf)

*Instanciação da taxonomia harmonizada DevOps no cenário modernizado.*

### Arquivos disponíveis

| Arquivo | Formato | Acesso |
|---------|:-------:|--------|
| `taxonomy_instantiation_modernization_revised.pdf` | PDF | [Consultar diagrama](./modernization/taxonomy_instantiation_modernization_revised.pdf) |
| `taxonomy_instantiation_modernization_revised.png` | PNG | [Consultar imagem](./modernization/taxonomy_instantiation_modernization_revised.png) |

As classificações atribuídas aos elementos da taxonomia e suas respectivas justificativas podem ser consultadas na [matriz de classificação](../classification/devops_classification_revised.xlsx).

[↑ Voltar ao sumário](#sumário)

---

## Convenções de representação

Os diagramas utilizam a notação UML, tomando como referência a estrutura conceitual da taxonomia harmonizada de DevOps.

### Elementos representados

| Elemento UML | Finalidade na representação |
|--------------|-----------------------------|
| Classes e classes abstratas | Representar os conceitos da taxonomia. |
| Atributos | Representar características dos elementos classificados. |
| Operações | Representar práticas e capacidades associadas aos elementos da taxonomia. |
| Interfaces | Representar conjuntos de operações relacionadas. |
| Associações | Representar os relacionamentos entre os elementos. |
| Multiplicidades | Representar as restrições de cardinalidade dos relacionamentos. |
| Generalizações | Representar relações de especialização entre os elementos. |
| Classes de associação | Representar características associadas aos relacionamentos. |
| Enumerações | Representar os valores possíveis para a classificação. |
| Notas explicativas | Apresentar informações complementares sobre o contexto analisado. |

Os nomes dos elementos da taxonomia são mantidos em inglês, de modo a favorecer sua correspondência com o modelo conceitual utilizado como referência.

Os valores atribuídos aos atributos e às operações representam as classificações realizadas a partir das evidências disponíveis em cada cenário.

As notas explicativas apresentam informações complementares sobre as características organizacionais e tecnológicas identificadas no estudo de caso.

Essas notas não constituem novas classes ou relacionamentos da taxonomia original.

> [!NOTE]
> A presença de uma classe, interface ou relacionamento no diagrama não implica, isoladamente, a existência da estrutura organizacional correspondente ou a adoção da prática DevOps representada.

[↑ Voltar ao sumário](#sumário)

---

## Correspondência com a matriz de classificação

Os valores apresentados nos diagramas possuem como referência a matriz de classificação disponibilizada no seguinte arquivo:

**[devops_classification_revised.xlsx](../classification/devops_classification_revised.xlsx)**

A matriz contempla 60 classificações em cada cenário, distribuídas entre as três perspectivas da taxonomia.

### Distribuição das classificações

| Perspectiva | Cenário legado | Cenário modernizado | Total |
|-------------|---------------:|--------------------:|------:|
| Team | 42 | 42 | 84 |
| Management | 10 | 10 | 20 |
| Technology | 8 | 8 | 16 |
| **Total** | **60** | **60** | **120** |

### Organização da matriz

| Aba | Finalidade |
|-----|------------|
| `Instanciação de Team` | Classificações da perspectiva Team. |
| `Instanciação de Management` | Classificações da perspectiva Management. |
| `Instanciação Tecnologia` | Classificações da perspectiva Technology. |
| `Enumerations` | Valores das enumerações utilizados na instanciação. |
| `Motivo Legado` | Justificativas das classificações do cenário legado. |
| `Motivo Modernização` | Justificativas das classificações do cenário modernizado. |

Os valores das enumerações utilizados na instanciação estão organizados na aba `Enumerations` da matriz de classificação.

A utilização da mesma estrutura conceitual e dos mesmos critérios de classificação nos dois cenários permite identificar as mudanças e permanências nas práticas DevOps durante o processo de modernização.

### Estrutura da classificação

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

    H --> I["Cenário legado"]
    H --> J["Cenário modernizado"]

    I --> K["60 classificações"]
    J --> L["60 classificações"]
```

> [!IMPORTANT]
> As classificações representam elementos distintos da taxonomia. A quantidade de classificações não deve ser interpretada como uma medida agregada de maturidade DevOps.

[↑ Voltar ao sumário](#sumário)

---

## Práticas de automação do ciclo de vida da aplicação

A perspectiva Technology contempla práticas relacionadas à automação do ciclo de vida da aplicação, representadas na classe ALM e na interface `ALM_Interface`.

A análise das evidências técnicas e dos mecanismos de automação disponibilizados pela plataforma corporativa permite identificar capacidades relacionadas à entrega, à implantação e à recuperação da aplicação.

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

| Operação | Cenário legado | Cenário modernizado | Justificativas |
|----------|:--------------:|:-------------------:|----------------|
| `continuous_delivery_CD()` | `absent` | `partial` | `L_47` / `M_52` |
| `continuous_deployment_CD()` | `absent` | `partial` | `L_48` / `M_53` |
| `recovery_automation()` | `absent` | `partial` | `L_50` / `M_55` |

### Continuous Delivery — M_52 (avaliação vigente)

O processo de entrega utiliza o versionamento por tags, a conteinerização e a automação da construção da aplicação.

Esse processo segue um fluxo corporativo estabelecido e utilizado regularmente pela equipe.

Entretanto, os artefatos analisados apresentam parametrizações específicas de versão e ambiente durante o build, não sendo evidenciada a construção única e a promoção do mesmo artefato entre os ambientes de desenvolvimento, homologação e produção.

A publicação depende de ações manuais para o versionamento e o acionamento do processo de implantação.

### Continuous Deployment — M_53 (avaliação vigente)

O cenário modernizado dispõe de mecanismos de automação da implantação por meio da plataforma corporativa.

Entretanto, o processo depende da integração do código entre branches, da criação de tags no GitLab e do acionamento manual da publicação na interface da plataforma.

Esses mecanismos são utilizados de maneira padronizada e recorrente, sendo a implantação em cada ambiente acionada separadamente pelo desenvolvedor, sem promoção automática entre os ambientes.

Embora a execução da implantação seja automatizada, não foram evidenciados mecanismos que integrem a validação do código ao acionamento automático da implantação em produção.

### Recovery Automation — M_55 (avaliação vigente)

O cenário modernizado dispõe de um mecanismo de rollback por meio da plataforma corporativa, que permite à equipe selecionar uma versão anterior da aplicação e realizar sua implantação automaticamente.

Esse mecanismo é padronizado e está disponível nos ambientes de desenvolvimento, homologação e produção.

Embora esse mecanismo reduza a necessidade de intervenções manuais durante a recuperação, a identificação da falha e o acionamento do rollback ainda dependem da intervenção humana.

Não foram evidenciados mecanismos que integrem a detecção de falhas ao acionamento automático da recuperação.

### Síntese das capacidades e limitações

| Prática | Capacidades identificadas | Limitações identificadas |
|---------|--------------------------|--------------------------|
| Continuous Delivery | Versionamento por tags, conteinerização, automação da construção e fluxo corporativo padronizado. | Ausência de evidências de construção única e promoção do mesmo artefato entre ambientes. |
| Continuous Deployment | Execução automatizada da implantação por meio da plataforma corporativa. | Acionamento manual e ausência de promoção automática entre ambientes. |
| Recovery Automation | Implantação automatizada de uma versão anterior da aplicação. | Identificação da falha e acionamento do rollback dependentes de intervenção humana. |

Na perspectiva Technology, a preparação automatizada de versões pela plataforma corporativa sustenta a classificação `present` para a entrega contínua (TC_05) na modernização. A implantação (TC_06) e a recuperação (TC_08) são automatizadas na execução, mas dependem de acionamento humano e permanecem classificadas como `partial`.

### Distinção entre as perspectivas Team e Technology

A tabela apresenta as classificações vigentes após a reavaliação. A disponibilidade de mecanismos tecnológicos de automação não implica, isoladamente, a adoção da prática correspondente pela equipe.

| Prática | Perspectiva | Legado | Modernizado |
|---------|-------------|:------:|:-----------:|
| Continuous Delivery | Team | `ad hoc` | `partial` |
| Continuous Delivery | Technology | `partial` | `present` |
| Continuous Deployment | Team | `absent` | `partial` |
| Continuous Deployment | Technology | `partial` | `partial` |
| Recovery Automation | Technology | `partial` | `partial` |

A construção única e a promoção do mesmo artefato entre ambientes são oportunidades de aprimoramento. A promoção automática não é requisito para atribuir `present` a TC_05.

Na perspectiva Team, a classificação considera a incorporação dos mecanismos de automação ao fluxo de trabalho da equipe. No cenário modernizado, identificamos a adoção parcial das práticas de entrega e implantação contínuas, embora permaneçam limitações relacionadas à integração das atividades e à necessidade de intervenções humanas.

### Justificativas relacionadas

| Identificador | Perspectiva | Prática |
|---------------|-------------|---------|
| `M_33` | Team | Continuous Delivery |
| `M_34` | Team | Continuous Deployment |
| `M_52` | Technology | Continuous Delivery |
| `M_53` | Technology | Continuous Deployment |
| `M_55` | Technology | Recovery Automation |

> [!IMPORTANT]
> A coincidência dos valores de T_39 e TC_06 na modernização decorre de julgamentos distintos sobre a prática da equipe e a capacidade tecnológica.

As justificativas completas estão disponíveis na [matriz de classificação](../classification/devops_classification_revised.xlsx).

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
| Resultado | Nível de automação do pipeline por versão. | Classificações nas perspectivas Team, Management e Technology. |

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

### Correspondência entre as evidências

| Capacidade | Evidências nos pipelines V1–V4 | Evidências complementares |
|------------|--------------------------------|---------------------------|
| Construção automatizada | Identificada nas versões V2–V4. | Fluxo corporativo de construção e publicação. |
| Promoção do mesmo artefato | Não identificada. | Publicações acionadas separadamente por ambiente. |
| Implantação automatizada | Não identificada nos pipelines analisados. | Mecanismos de implantação disponibilizados pela plataforma corporativa. |
| Rollback automatizado | Não identificado nos pipelines analisados. | Mecanismo de implantação de uma versão anterior pela plataforma corporativa. |

> [!NOTE]
> As evidências extraídas pelo notebook complementam a instanciação da taxonomia, mas não substituem a análise das evidências organizacionais e tecnológicas realizada pelo pesquisador.

### Artefatos relacionados

| Artefato | Acesso |
|----------|--------|
| Documentação da análise longitudinal | [README](../../pipeline/README.md) |
| Notebook de análise técnica | [pipeline_technical_analysis_colab.ipynb](../../pipeline/notebooks/pipeline_technical_analysis_colab.ipynb) |
| Notebook de geração do HTML | [generate-analysis-html.ipynb](../../pipeline/notebooks/generate-analysis-html.ipynb) |
| Relatório HTML | [pipeline-technical-analysis.html](../../pipeline/reports/pipeline-technical-analysis.html) |

[↑ Voltar ao sumário](#sumário)

---

## Rastreabilidade das classificações

As classificações apresentadas nos diagramas estão associadas às justificativas registradas na matriz de classificação.

Essas justificativas utilizam identificadores específicos para cada cenário:

| Identificador | Descrição | Localização na matriz |
|---------------|-----------|----------------------|
| `L_XX` | Justificativas associadas ao cenário legado. | Aba `Motivo Legado` |
| `M_XX` | Justificativas associadas ao cenário modernizado. | Aba `Motivo Modernização` |

A matriz estabelece a correspondência entre os elementos da taxonomia, os valores atribuídos e as justificativas associadas às evidências observadas no estudo.

### Fluxo de rastreabilidade

```mermaid
flowchart TD
    A["Evidências empíricas"]
    B["Justificativas L_XX e M_XX"]
    C["Matriz de classificação"]
    D["Instanciação do cenário legado"]
    E["Instanciação do cenário modernizado"]
    F["Comparação entre os cenários"]
    G["Identificação das lacunas nas práticas DevOps"]

    A --> B --> C
    C --> D
    C --> E
    D --> F
    E --> F
    F --> G
```

### Fontes complementares de evidências

Os diretórios a seguir documentam as evidências e indicam as condições de acesso.

| Diretório | Conteúdo | Acesso |
|-----------|----------|--------|
| `evidence/` | Consulta aos relatórios de evidências e à documentação da rastreabilidade das fontes empíricas, observadas as restrições de acesso e divulgação. | [Consultar documentação](../../evidence/README.md) |
| `pipeline/` | Artefatos técnicos utilizados na análise longitudinal das versões V1–V4. | [Consultar artefatos](../../pipeline/) |
| `classification/` | Matriz de classificação e justificativas associadas aos dois cenários. | [Consultar matriz](../classification/devops_classification_revised.xlsx) |

A organização desses artefatos permite estabelecer a correspondência entre as evidências consideradas na análise, as justificativas registradas na matriz e as classificações apresentadas nos diagramas.

[↑ Voltar ao sumário](#sumário)

---

## Consistência interna dos artefatos

A correspondência entre os valores registrados na matriz de classificação e os valores apresentados nos diagramas constitui um critério de consistência interna dos artefatos.

A matriz e os diagramas possuem funções complementares.

| Artefato | Função |
|----------|--------|
| Evidências empíricas | Fundamentar a análise realizada no estudo de caso. |
| Justificativas | Explicitar as razões associadas aos valores atribuídos aos elementos da taxonomia. |
| Matriz de classificação | Registrar as classificações e suas justificativas. |
| Diagramas de instanciação | Representar os elementos da taxonomia, seus relacionamentos e os valores atribuídos. |
| Notebook de análise | Extrair, classificar e apoiar a interpretação das evidências técnicas dos pipelines. |
| Relatório HTML | Disponibilizar os procedimentos e resultados computacionais da análise longitudinal. |

### Critérios de consistência

A verificação da consistência interna considera:

- a correspondência entre os valores registrados na matriz e os valores apresentados nos diagramas;
- a correspondência entre os elementos classificados e suas respectivas justificativas;
- a utilização dos mesmos critérios de classificação nos dois cenários;
- a correspondência entre as justificativas e as evidências consideradas;
- a distinção entre a classificação das práticas DevOps e a classificação da automação do pipeline;
- a preservação dos escopos de análise dos diferentes artefatos.

```mermaid
flowchart LR
    A["Evidências empíricas"]
    B["Justificativas"]
    C["Matriz de classificação"]
    D["Diagramas de instanciação"]

    A --> B --> C --> D
```

> [!IMPORTANT]
> A verificação da correspondência entre esses artefatos não substitui a validação independente das classificações atribuídas.

[↑ Voltar ao sumário](#sumário)

---

## Formatos de disponibilização

Os diagramas são disponibilizados nos formatos PDF e PNG.

| Formato | Finalidade | Característica de consulta |
|---------|------------|---------------------------|
| PDF | Inspeção detalhada dos elementos, relacionamentos e valores atribuídos durante a instanciação. | Recomendado para análise detalhada dos diagramas. |
| PNG | Visualização direta dos diagramas no repositório e consulta à sua estrutura geral. | Recomendado para visualização inicial e comparação geral. |

Recomenda-se a utilização dos arquivos PDF para a análise detalhada dos diagramas, considerando a quantidade de elementos representados.

Os arquivos PNG possuem fundo branco para favorecer a visualização dos diagramas independentemente do tema utilizado na interface do GitHub.

### Arquivos disponibilizados

| Cenário | PDF | PNG |
|---------|:---:|:---:|
| Legado | [Consultar](./legacy/taxonomy_instantiation_legacy_revised.pdf) | [Consultar](./legacy/taxonomy_instantiation_legacy_revised.png) |
| Modernizado | [Consultar](./modernization/taxonomy_instantiation_modernization_revised.pdf) | [Consultar](./modernization/taxonomy_instantiation_modernization_revised.png) |

[↑ Voltar ao sumário](#sumário)

---

## Escopo e limitações

A instanciação representa as práticas DevOps identificadas a partir das evidências disponíveis no contexto e no recorte temporal do estudo de caso.

### Limitações das evidências

A classificação de uma prática como ausente requer evidências suficientes de sua não adoção no escopo analisado. A insuficiência de evidências, isoladamente, não fundamenta essa classificação.

A disponibilidade e a abrangência das evidências delimitam as classificações atribuídas aos elementos da taxonomia.

A existência de mecanismos tecnológicos de automação não implica, isoladamente, sua utilização consolidada pela equipe ou sua integração às demais práticas de desenvolvimento e operação.

### Limitações da comparação entre os cenários

As mudanças observadas entre os cenários não estabelecem, isoladamente, relações de causalidade entre as ações de modernização e a adoção das práticas DevOps.

A utilização da mesma estrutura conceitual e dos mesmos critérios de classificação favorece a comparação, mas não elimina as limitações decorrentes da natureza das evidências e do contexto organizacional estudado.

### Limitações relacionadas à maturidade DevOps

A quantidade de classificações alteradas não constitui um índice de maturidade DevOps, uma vez que os elementos da taxonomia possuem naturezas e critérios de classificação distintos.

Da mesma forma, a classificação determinística da automação do pipeline não representa, isoladamente, a maturidade DevOps global da equipe, do projeto ou da organização.

> [!WARNING]
> Os resultados não representam uma avaliação geral da maturidade DevOps da instituição e não devem ser generalizados para sistemas, equipes ou períodos não abrangidos pelo estudo.

### Limitações da validação

A correspondência entre as evidências, as justificativas, a matriz de classificação e os diagramas contribui para a consistência interna, a transparência e a rastreabilidade dos resultados.

Entretanto, essa correspondência não constitui uma validação científica independente das classificações atribuídas.

A validação independente das classificações e a reinstanciação periódica da taxonomia constituem oportunidades de continuidade da pesquisa.

[↑ Voltar ao sumário](#sumário)

---

## Relação com o ciclo de evolução da maturidade DevOps

A comparação entre as instanciações permite identificar lacunas nas práticas DevOps e subsidiar o planejamento de melhorias nas dimensões organizacionais e tecnológicas.

Essa utilização da taxonomia está relacionada à proposta de avaliação e evolução incremental da maturidade DevOps, apresentada no seguinte documento:

**[Ciclo Proposto de Avaliação e Evolução da Maturidade DevOps](../evolution-cycle/README.md)**

A instanciação da taxonomia constitui um instrumento de caracterização das práticas DevOps identificadas no contexto analisado.

A comparação entre os cenários permite identificar mudanças, permanências e lacunas que podem subsidiar a continuidade do processo de avaliação e o planejamento de melhorias.

> [!NOTE]
> O ciclo constitui uma proposta de continuidade da pesquisa e ainda não foi validado empiricamente em sua totalidade.

[↑ Voltar ao sumário](#sumário)

---

## Referência conceitual

Díaz et al. (2024). Harmonizing DevOps taxonomies — A grounded theory study. Journal of Systems and Software.

### Material suplementar da taxonomia original

| Recurso | Descrição | Acesso |
|---------|-----------|--------|
| Repositório dos autores | Material suplementar da taxonomia harmonizada DevOps — versão V1.0.0. | [GitHub](https://github.com/jdiazfernandez/devops_taxonomies.github.io/tree/V1.0.0) |
| Material de replicação | Artefatos disponibilizados pelos autores da taxonomia. | [Zenodo](https://doi.org/10.5281/zenodo.6948397) |

Os nomes dos elementos, a estrutura conceitual e os valores das enumerações utilizados na instanciação tomam como referência o material disponibilizado pelos autores.

[↑ Voltar ao sumário](#sumário)

---

## Navegação

| Destino | Acesso |
|---------|--------|
| README principal do repositório | [Voltar ao repositório](../../README.md) |
| Documentação da taxonomia DevOps | [Voltar à taxonomia](../README.md) |
| Sumário deste documento | [Voltar ao sumário](#sumário) |
| Diagramas de instanciação | [Acesso rápido](#acesso-rápido) |
| Matriz de classificação | [Consultar matriz](../classification/devops_classification_revised.xlsx) |
| Relatórios e rastreabilidade das fontes de acesso restrito | [Consultar documentação](../../evidence/README.md) |
| Análise longitudinal do pipeline | [Consultar análise](../../pipeline/README.md) |
| Ciclo de evolução da maturidade DevOps | [Consultar proposta](../evolution-cycle/README.md) |

---

*Material complementar ao estudo de caso sobre a adoção de práticas DevOps na modernização de sistemas legados.*
