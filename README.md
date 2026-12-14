
# Material Suplementar — Adoção de Práticas DevOps na Modernização de Sistemas Legados

![Estudo](https://img.shields.io/badge/Pesquisa-Estudo_de_caso_longitudinal-blue)
![Cenários](https://img.shields.io/badge/Cenários-2-blue)
![Perspectivas](https://img.shields.io/badge/Perspectivas-3-blue)
![Classificações](https://img.shields.io/badge/Classificações-120-blue)
![Snapshots](https://img.shields.io/badge/Snapshots-4-blue)
![Evidências técnicas](https://img.shields.io/badge/Evidências_técnicas-38-blue)
![Indicadores](https://img.shields.io/badge/Indicadores_quantitativos-14-blue)
![Commits](https://img.shields.io/badge/Commits-367-blue)

![Verificações](https://img.shields.io/badge/Verificações_complementares-53%2F53-brightgreen)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)

![UML](https://img.shields.io/badge/Modelagem-UML-8A2BE2)

> Material suplementar e pacote de replicação do estudo de caso sobre a adoção de práticas DevOps na modernização de sistemas legados em uma instituição pública brasileira.


## Instrumentos da reavaliação

Consulte a [instanciação original](./taxonomy/classification/devops_classification.xlsx), a [revisada](./taxonomy/classification/devops_classification_revised.xlsx) e a [matriz de reavaliação](./taxonomy/classification/devops_classification_reassessment_matrix.xlsx). O [guia de leitura](./taxonomy/classification/README.md) explica os três ajustes preliminares, as 56 reclassificações e as 59 diferenças acumuladas, além dos limites de acesso às evidências.

- Legado revisado · [PDF](./taxonomy/instantiation/legacy/taxonomy_instantiation_legacy_revised.pdf) e [PNG](./taxonomy/instantiation/legacy/taxonomy_instantiation_legacy_revised.png)
- Modernização revisado · [PDF](./taxonomy/instantiation/modernization/taxonomy_instantiation_modernization_revised.pdf) e [PNG](./taxonomy/instantiation/modernization/taxonomy_instantiation_modernization_revised.png)

Os diagramas revisados representam os valores vigentes. Os originais são registros históricos anteriores à reavaliação.

- Legado original · [PDF](./taxonomy/instantiation/legacy/taxonomy_instantiation_legacy.pdf) · [PNG](./taxonomy/instantiation/legacy/taxonomy_instantiation_legacy.png)
- Modernização original · [PDF](./taxonomy/instantiation/modernization/taxonomy_instantiation_modernization.pdf) · [PNG](./taxonomy/instantiation/modernization/taxonomy_instantiation_modernization.png)

As imagens sem o sufixo `_revised` documentam a etapa anterior. Para as justificativas vigentes, consulte a instanciação revisada.

## Visão geral

Este repositório reúne os artefatos utilizados no estudo de caso sobre a adoção de práticas DevOps na modernização de sistemas legados em uma instituição pública brasileira.

O estudo utiliza a taxonomia harmonizada de DevOps proposta por Díaz et al. (2024) como instrumento analítico para caracterizar as práticas identificadas nos cenários de legado e modernização, considerando aspectos organizacionais, gerenciais e tecnológicos.

O cenário modernizado está associado à consolidação incremental das funcionalidades dos sistemas legados no portal corporativo de informações históricas de RH, mediante a adoção de uma arquitetura e de uma plataforma corporativas de desenvolvimento e operação.

A disponibilização dos artefatos tem como finalidade favorecer a transparência metodológica, a rastreabilidade das evidências, a reprodução das análises automatizadas e a reutilização dos instrumentos empregados na pesquisa.

### Características do estudo

| Aspecto | Descrição |
|---------|-----------|
| Abordagem | Estudo de caso longitudinal. |
| Contexto | Modernização de sistemas legados em uma instituição pública brasileira. |
| Sistema estudado | portal corporativo de informações históricas de RH. |
| Instrumento analítico | Taxonomia harmonizada de DevOps — Díaz et al. (2024). |
| Cenários analisados | Legado e modernizado. |
| Perspectivas da taxonomia | Team, Management e Technology. |
| Análise complementar | Análise longitudinal das práticas de automação dos pipelines V1–V4. |
| Evidências quantitativas | Indicadores descritivos e observacionais. |
| Análise computacional | Extração automática de evidências, classificação determinística e interpretação assistida por IA. |
| Continuidade da pesquisa | Proposta de avaliação e evolução incremental da maturidade DevOps. |

### Indicadores do material suplementar

| Indicador | Quantidade |
|-----------|-----------:|
| Cenários analisados | 2 |
| Perspectivas da taxonomia | 3 |
| Classificações por cenário | 60 |
| Classificações nos dois cenários | 120 |
| Versões analisadas | 4 |
| Evidências técnicas consideradas na análise automatizada | 38 |
| Indicadores quantitativos | 14 |
| Registros no histórico sanitizado de commits (acesso restrito) | 367 |
| Fontes empíricas sanitizadas (acesso restrito) | 6 |
| Relatórios quantitativos | 2 |
| Notebooks reproduzíveis | 2 |
| Relatório técnico HTML | 1 |
| Testes do instrumento de análise registrados | 38 |
| Testes do gerador aprovados na primeira integração | 20 |
| Verificações complementares | 53 |
| Diagramas de instanciação | 2 revisados e 2 originais históricos |
| Proposta de ciclo de evolução | 1 |

> [!IMPORTANT]
> Os quantitativos apresentados caracterizam a abrangência dos artefatos e dos procedimentos empregados na pesquisa. Não constituem, isoladamente, indicadores de maturidade DevOps ou evidências de melhoria de desempenho decorrente da adoção dessas práticas.

---

## Sumário

- [Visão geral](#visão-geral)
- [Acesso rápido](#acesso-rápido)
- [Visão integrada da pesquisa](#visão-integrada-da-pesquisa)
- [1. Estrutura do repositório](#1-estrutura-do-repositório)
- [2. Evidências empíricas e quantitativas](#2-evidências-empíricas-e-quantitativas)
- [3. Evolução dos pipelines e práticas de automação](#3-evolução-dos-pipelines-e-práticas-de-automação)
- [4. Artefatos de configuração](#4-artefatos-de-configuração)
- [5. Notebook reproduzível e análise automatizada](#5-notebook-reproduzível-e-análise-automatizada)
- [6. Classificação e instanciação da taxonomia DevOps](#6-classificação-e-instanciação-da-taxonomia-devops)
- [7. Ciclo proposto de avaliação e evolução da maturidade DevOps](#7-ciclo-proposto-de-avaliação-e-evolução-da-maturidade-devops)
- [8. Rastreabilidade das evidências](#8-rastreabilidade-das-evidências)
- [9. Sanitização e anonimização](#9-sanitização-e-anonimização)
- [10. Escopo e limitações](#10-escopo-e-limitações)
- [11. Referência conceitual](#11-referência-conceitual)
- [12. Navegação pelo material suplementar](#12-navegação-pelo-material-suplementar)

---

## Acesso rápido

### Documentação

| Documento | Finalidade | Acesso |
|-----------|------------|--------|
| Evidências empíricas | Relatórios quantitativos e descrição das fontes restritas. | [Consultar](./evidence/README.md) |
| Análise longitudinal do pipeline | Procedimentos, evidências técnicas e resultados das versões V1–V4. | [Consultar](./pipeline/README.md) |
| Taxonomia DevOps | Organização dos artefatos relacionados à taxonomia harmonizada. | [Consultar](./taxonomy/README.md) |
| Instanciação da taxonomia | Representações dos cenários legado e modernizado. | [Consultar](./taxonomy/instantiation/README.md) |
| Ciclo de evolução da maturidade DevOps | Proposta de continuidade da pesquisa. | [Consultar](./taxonomy/evolution-cycle/README.md) |

### Principais artefatos

| Artefato | Formato | Acesso |
|----------|:-------:|--------|
| Matriz de classificação | XLSX | [Consultar](./taxonomy/classification/devops_classification_revised.xlsx) |
| Instanciação do cenário legado | PDF | [Consultar](./taxonomy/instantiation/legacy/taxonomy_instantiation_legacy_revised.pdf) |
| Instanciação do cenário modernizado | PDF | [Consultar](./taxonomy/instantiation/modernization/taxonomy_instantiation_modernization_revised.pdf) |
| Evidências quantitativas do Portal | PDF | [Consultar](./evidence/quantitative/portal-usage-evidence.pdf) |
| Evidências quantitativas dos pipelines | PDF | [Consultar](./evidence/quantitative/gitlab-pipeline-evidence.pdf) |
| Histórico sanitizado de commits | TXT | Acesso restrito |
| Notebook de análise técnica | IPYNB | [Consultar](./pipeline/notebooks/pipeline_technical_analysis_colab.ipynb) |
| Notebook de geração do relatório | IPYNB | [Consultar](./pipeline/notebooks/generate-analysis-html.ipynb) |
| Relatório da análise técnica | HTML | [Consultar](./pipeline/reports/pipeline-technical-analysis.html) |
| Ciclo de evolução da maturidade DevOps | SVG | [Consultar](./taxonomy/evolution-cycle/devops-maturity-evolution-cycle.svg) |

### Roteiros de consulta

| Interesse | Documentos recomendados |
|-----------|-------------------------|
| Compreender o estudo de caso | README principal e documentação das evidências. |
| Consultar os resultados quantitativos | Relatórios PDF do diretório `evidence/`. |
| Reproduzir a análise técnica | README do pipeline e notebook de análise. |
| Consultar os resultados computacionais sem reexecução | Relatório HTML. |
| Verificar as classificações DevOps | Matriz de classificação e diagramas de instanciação. |
| Investigar oportunidades de continuidade | Documentação do ciclo de evolução. |

[↑ Voltar ao sumário](#sumário)

---

## Visão integrada da pesquisa

Os artefatos estão organizados em três conjuntos principais, considerando suas diferentes funções na caracterização e na análise do estudo de caso.

| Conjunto | Finalidade | Diretório |
|----------|------------|-----------|
| Evidências empíricas | Caracterização quantitativa, descritiva e temporal. | [`evidence/`](./evidence/) |
| Análise longitudinal do pipeline | Caracterização da evolução das práticas de automação observáveis nos artefatos técnicos. | [`pipeline/`](./pipeline/) |
| Taxonomia DevOps | Caracterização sociotécnica e comparação entre os cenários. | [`taxonomy/`](./taxonomy/) |

### Integração dos conjuntos de artefatos

```mermaid
flowchart TD
    A["Estudo de caso longitudinal"]

    A --> B["Evidências empíricas"]
    A --> C["Artefatos técnicos V1–V4"]
    A --> D["Evidências organizacionais e tecnológicas"]

    B --> E["Indicadores quantitativos Q_XX"]
    C --> F["Notebook reproduzível"]
    F --> G["Evidências técnicas extraídas"]
    G --> H["Classificação determinística da automação"]

    B --> I["Instanciação da taxonomia DevOps"]
    G --> I
    D --> I

    I --> J["Matriz de classificação"]
    J --> K["Cenário legado"]
    J --> L["Cenário modernizado"]

    K --> M["Comparação entre os cenários"]
    L --> M

    E --> N["Análise integrada dos resultados"]
    H --> N
    M --> N

    N --> O["Identificação das lacunas"]
    O --> P["Proposta de evolução da maturidade DevOps"]
```

A integração desses conjuntos permite caracterizar as práticas DevOps considerando aspectos organizacionais, gerenciais e tecnológicos, complementados por evidências quantitativas e pela análise automatizada dos artefatos técnicos.

> [!NOTE]
> A representação descreve as relações entre os procedimentos e os artefatos da pesquisa. Não constitui um fluxo integralmente automatizado de classificação das práticas DevOps.

[↑ Voltar ao sumário](#sumário)

---

## 1. Estrutura do repositório

```text
./
├── README.md
├── evidence/
│   ├── README.md
│   └── quantitative/
│       ├── gitlab-pipeline-evidence.pdf
│       └── portal-usage-evidence.pdf
│
├── pipeline/
│   ├── README.md
│   ├── V1 - MVP/
│   ├── V2/
│   ├── V3/
│   ├── V4/
│   ├── notebooks/
│   │   ├── generate-analysis-html.ipynb
│   │   └── pipeline_technical_analysis_colab.ipynb
│   └── reports/
│       └── pipeline-technical-analysis.html
│
└── taxonomy/
    ├── README.md
    ├── classification/
    │   ├── README.md
    │   ├── devops_classification.xlsx
    │   ├── devops_classification_revised.xlsx
    │   └── devops_classification_reassessment_matrix.xlsx
    ├── instantiation/
    │   ├── README.md
    │   ├── legacy/
    │   │   ├── taxonomy_instantiation_legacy_revised.pdf
    │   │   ├── taxonomy_instantiation_legacy_revised.png
    │   │   ├── taxonomy_instantiation_legacy.pdf
    │   │   └── taxonomy_instantiation_legacy.png
    │   └── modernization/
    │       ├── taxonomy_instantiation_modernization_revised.pdf
    │       ├── taxonomy_instantiation_modernization_revised.png
    │       ├── taxonomy_instantiation_modernization.pdf
    │       └── taxonomy_instantiation_modernization.png
    └── evolution-cycle/
        ├── README.md
        └── devops-maturity-evolution-cycle.svg
```

A estrutura apresentada destaca os principais artefatos da pesquisa.

Os diretórios correspondentes às versões V1–V4 contêm arquivos adicionais de configuração e implementação utilizados na análise técnica.

### Documentação dos artefatos

| Diretório | Finalidade | Documentação |
|-----------|------------|--------------|
| `evidence/` | Evidências empíricas e indicadores quantitativos. | [Evidências do estudo](./evidence/README.md) |
| `pipeline/` | Evolução das configurações técnicas, pipelines e análises automatizadas. | [Análise técnica dos pipelines](./pipeline/README.md) |
| `taxonomy/` | Classificação, instanciação e proposta de evolução das práticas DevOps. | [Taxonomia DevOps](./taxonomy/README.md) |

[↑ Voltar ao sumário](#sumário)

---

## 2. Evidências empíricas e quantitativas

O diretório [evidence/](./evidence/) reúne os relatórios quantitativos e descreve as fontes empíricas utilizadas na caracterização do estudo de caso.

As evidências foram organizadas considerando sua origem e sua finalidade na análise das práticas DevOps.

### 2.1. Fontes empíricas

As seis fontes sanitizadas do GitLab e do portal corporativo de informações históricas de RH têm acesso restrito. Sua divulgação depende de autorização específica. O pacote preserva as referências documentais sem incluir esses arquivos.

| Fonte | Artefato | Finalidade |
|-------|----------|------------|
| GitLab | Histórico de commits (acesso restrito) | Caracterização da evolução do código-fonte. |
| GitLab | Quadros de issues (acesso restrito) | Caracterização do registro e acompanhamento das demandas. |
| GitLab | Histórico de pipelines (acesso restrito) | Evidências das execuções dos pipelines. |
| GitLab | Grafo do repositório (acesso restrito) | Caracterização do histórico de alterações e da integração do código. |
| portal corporativo de informações históricas de RH | Registros de auditoria (acesso restrito) | Caracterização dos registros disponibilizados pelo sistema. |
| portal corporativo de informações históricas de RH | Painel de acompanhamento (acesso restrito) | Caracterização da utilização do produto. |

### 2.2. Evidências quantitativas

Os relatórios de evidências quantitativas apresentam indicadores descritivos utilizados para complementar a análise qualitativa das práticas DevOps identificadas no cenário modernizado.

| Relatório | Indicadores | Conteúdo |
|-----------|-------------|----------|
| [Evidências quantitativas do portal corporativo de informações históricas de RH](./evidence/quantitative/portal-usage-evidence.pdf) | Q_01–Q_05 | Utilização do produto e registros de auditoria. |
| [Evidências quantitativas dos pipelines](./evidence/quantitative/gitlab-pipeline-evidence.pdf) | Q_06–Q_14 | Execuções dos pipelines, status, atividades relacionadas ao Renovate e duração das execuções. |

#### Distribuição dos indicadores

| Conjunto | Quantidade |
|----------|-----------:|
| Uso operacional do Portal | 5 |
| Pipeline de integração | 9 |
| **Total** | **14** |

Dos 14 indicadores documentados, Q_07 e Q_08 foram omitidos desta versão do artigo porque as distribuições dos estados das execuções permanecem sem reconciliação. Consulte a [ressalva sobre Q_07 e Q_08](./evidence/README.md#ressalva-sobre-q_07-e-q_08).

Os indicadores quantitativos são utilizados para caracterizar as condições observadas no recorte temporal da pesquisa.

Esses indicadores não constituem, isoladamente, medidas de maturidade DevOps ou evidências de relações de causalidade entre as ações de modernização e os resultados observados.

### 2.3. Histórico de commits

O histórico sanitizado de commits contém 367 registros extraídos da branch principal do repositório de software.

| Característica | Informação |
|----------------|------------|
| Branch de referência | `origin/main` |
| Período de extração | 01/09/2025 a 09/09/2026 |
| Primeiro registro | 03/09/2025 |
| Último registro | 09/09/2026 |
| Quantidade de registros | 367 |
| Codificação | UTF-8 |
| Formato das datas | ISO 8601 |

O histórico complementa a caracterização temporal da evolução funcional e tecnológica do sistema estudado.

**Arquivo:** `commits-sanitized.txt` (acesso restrito).

> [!IMPORTANT]
> Execuções de pipelines, commits, merges e tags não são considerados equivalentes a implantações em produção. Os indicadores disponibilizados não constituem, por si só, as métricas DORA.

### Documentação complementar

**[Evidências empíricas e quantitativas](./evidence/README.md)**

[↑ Voltar ao sumário](#sumário)

---

## 3. Evolução dos pipelines e práticas de automação

O diretório [pipeline/](./pipeline/) contém os artefatos técnicos utilizados na análise longitudinal das configurações associadas às versões V1–V4 do portal corporativo de informações históricas de RH.

A organização dos artefatos por versão permite identificar mudanças e permanências nos mecanismos de automação das atividades de desenvolvimento e operação.

### 3.1. Versões analisadas

| Versão | Identificação | Diretório | Configuração do pipeline |
|--------|---------------|-----------|--------------------------|
| V1 — MVP | V1 | [V1 - MVP](./pipeline/V1%20-%20MVP/) | [gitlab-ci.yml](./pipeline/V1%20-%20MVP/gitlab-ci.yml) |
| V2 | V2 | [V2](./pipeline/V2/) | [gitlab-ci.yml](./pipeline/V2/gitlab-ci.yml) |
| V3 | V3 | [V3](./pipeline/V3/) | [gitlab-ci.yml](./pipeline/V3/gitlab-ci.yml) |
| V4 | V4 | [V4](./pipeline/V4/) | [gitlab-ci.yml](./pipeline/V4/gitlab-ci.yml) |

### 3.2. Contextualização das versões

| Versão | Funcionalidades associadas | Ambiente de referência |
|--------|---------------------------|------------------------|
| V1 | Contracheque de empregados e Cédula C. | Produção |
| V2 | L1 — Cadastro e Pós-Graduação. | Produção |
| V3 | L1 — Ficha Financeira e Contracheque de Pensionistas. | Produção |
| V4 | L1 — Acadêmico. | Homologação |

A versão V4 corresponde a um snapshot associado ao ambiente de homologação, não devendo ser interpretada como uma entrega em produção.

### 3.3. Síntese da evolução da automação

A análise considera os mecanismos relacionados à integração do código, à análise estática, à compilação, ao gerenciamento de dependências e às demais atividades do ciclo de vida das aplicações.

A classificação determinística utiliza uma rubrica específica para caracterizar a maturidade das práticas de automação do pipeline observáveis nos artefatos técnicos.

| Versão | Nível | Classificação |
|--------|:-----:|---------------|
| V1 | 2 | Inicial / Ad hoc |
| V2 | 3 | Parcial / Emergente |
| V3 | 3 | Parcial / Emergente |
| V4 | 3 | Parcial / Emergente |

```mermaid
flowchart LR
    V1["V1 — MVP<br/>Nível 2"]
    V2["V2<br/>Nível 3"]
    V3["V3<br/>Nível 3"]
    V4["V4 — Homologação<br/>Nível 3"]

    V1 --> V2 --> V3 --> V4
```

A evolução identificada entre V1 e V2 está associada à incorporação de mecanismos de restauração de dependências e compilação ao pipeline, complementando os mecanismos de análise estática e controle de qualidade já identificados.

A permanência das versões V2, V3 e V4 no mesmo nível não implica a inexistência de mudanças técnicas entre essas versões.

### 3.4. Síntese das evidências de automação

| Capacidade observada nos artefatos | V1 | V2 | V3 | V4 |
|-----------------------------------|:--:|:--:|:--:|:--:|
| Análise estática com SonarQube | Sim | Sim | Sim | Sim |
| Espera pelo Quality Gate | Sim | Sim | Sim | Sim |
| Restauração de dependências no pipeline | Não | Sim | Sim | Sim |
| Compilação no pipeline | Não | Sim | Sim | Sim |
| Testes automatizados no pipeline | Não | Não | Não | Não |
| Quality Gate bloqueante | Não | Não | Não | Não |
| Deploy automatizado no pipeline | Não | Não | Não | Não |
| Promoção automática entre ambientes | Não | Não | Não | Não |
| Rollback automatizado no pipeline | Não | Não | Não | Não |

A tabela apresenta um recorte das evidências consideradas na análise automatizada.

Os valores `Sim` e `Não` indicam, respectivamente, capacidades identificadas ou não identificadas nos artefatos técnicos considerados, dentro dos critérios de extração empregados.

A documentação completa contempla também situações em que a identificação de determinada capacidade permanece indeterminada.

### 3.5. Configuração, orquestração e execução

A identificação de mecanismos de automação nos arquivos de configuração não implica, necessariamente, sua execução sistemática ou a automação integral das atividades correspondentes.

| Aspecto | Descrição |
|---------|-----------|
| Configuração | Existência de definições ou parâmetros associados à capacidade técnica. |
| Orquestração | Integração da capacidade ao fluxo de execução do pipeline. |
| Execução efetiva | Existência de evidências de que a capacidade foi efetivamente executada. |

Por essa razão, as configurações técnicas devem ser interpretadas considerando as evidências de execução disponíveis e o contexto organizacional do estudo.

> [!IMPORTANT]
> A ausência de evidências de deploy, promoção ou rollback automatizados nos pipelines analisados não comprova a inexistência dessas capacidades em mecanismos externos ao pipeline.

### Documentação complementar

**[Pipeline Technical Analysis — V1–V4](./pipeline/README.md)**

[↑ Voltar ao sumário](#sumário)

---

## 4. Artefatos de configuração

Os arquivos de configuração estão organizados nos diretórios correspondentes às versões V1–V4, preservando sua relação com a evolução técnica do portal corporativo de informações históricas de RH.

Esses artefatos complementam a análise dos pipelines e permitem caracterizar aspectos relacionados à arquitetura, à infraestrutura, ao gerenciamento de dependências e à configuração das aplicações.

| Artefato | Finalidade na análise |
|----------|-----------------------|
| `gitlab-ci.yml` | Configuração dos mecanismos de integração e automação dos pipelines. |
| `Dockerfile` | Configuração da construção da imagem da aplicação. |
| `Dockerfile.postgres` | Configuração da imagem associada ao banco de dados PostgreSQL. |
| `docker-compose.yaml` | Configuração dos serviços e dos ambientes conteinerizados. |
| `renovate.json` | Configuração da automação do gerenciamento de dependências. |
| `RENOVATE_SETUP.md` | Documentação complementar da configuração do Renovate. |
| `appsettings.json` | Configurações da aplicação. |
| `Program.cs` | Configuração e inicialização dos componentes da aplicação. |
| `CorporateBoilerplate.csproj` | Configuração do projeto e de suas dependências. |
| `.env.example` e arquivos equivalentes | Exemplos de parametrização dos ambientes. |
| `init.sql` e `seed.sql` | Scripts relacionados à inicialização e preparação do banco de dados. |
| `start-db.ps1` | Script de apoio à inicialização do banco de dados. |
| `.editorconfig` | Configuração de convenções de edição do código-fonte. |

### Organização por finalidade

| Categoria | Aspectos analisados |
|-----------|---------------------|
| Integração contínua | Configuração dos jobs e mecanismos de análise e construção. |
| Conteinerização | Construção de imagens e configuração dos serviços. |
| Infraestrutura | Parametrização e configuração dos ambientes. |
| Dependências | Configuração dos mecanismos de gerenciamento de dependências. |
| Aplicação | Configuração e inicialização dos componentes. |
| Banco de dados | Configuração e inicialização dos serviços de persistência. |

A disponibilidade desses arquivos varia entre as versões analisadas.

A tabela descreve a finalidade dos artefatos, não devendo ser interpretada como evidência de que todas as configurações estavam presentes ou eram executadas em todas as versões.

[↑ Voltar ao sumário](#sumário)

---

## 5. Notebook reproduzível e análise automatizada

A análise longitudinal dos pipelines é complementada por notebooks reproduzíveis, disponibilizados no diretório [pipeline/notebooks/](./pipeline/notebooks/).

O notebook de análise técnica realiza a leitura dos arquivos de configuração dos pipelines das versões V1–V4 disponibilizados neste repositório, permitindo a extração e a validação automatizada das evidências técnicas consideradas na análise.

A análise automatizada combina a extração de evidências técnicas, a classificação determinística da maturidade da automação dos pipelines e a interpretação assistida por Inteligência Artificial (IA).

A interpretação assistida por IA utiliza as evidências extraídas e as classificações determinadas pelo notebook, sem modificar os resultados da classificação determinística.

### 5.1. Notebooks disponíveis

| Notebook | Finalidade | Acesso |
|----------|------------|--------|
| `pipeline_technical_analysis_colab.ipynb` | Extração, classificação, análise e validação automatizada das evidências técnicas. | [Consultar](./pipeline/notebooks/pipeline_technical_analysis_colab.ipynb) |
| `generate-analysis-html.ipynb` | Geração e verificação do relatório HTML da análise técnica. | [Consultar](./pipeline/notebooks/generate-analysis-html.ipynb) |

A configuração padrão utiliza os snapshots em uma cópia local do repositório. O upload manual no Google Colab é uma alternativa prevista no código. A validação experimental da análise determinística foi local. Os arquivos são disponibilizados pelo pesquisador, sem consulta direta à API do GitLab.

### 5.2. Fluxo da análise automatizada

```mermaid
flowchart TD
    A["Artefatos técnicos V1–V4"]
    B["Leitura e validação dos arquivos"]
    C["Extração automática das evidências"]
    D["Classificação determinística"]
    E["Interpretação assistida por IA (opcional)"]
    F["Análise longitudinal"]
    G["Notebook com resultados armazenados"]
    H["Notebook de geração do relatório"]
    I["Relatório HTML"]

    A --> B --> C --> D
    C --> E
    D --> E
    D --> F
    E --> F
    F --> G --> H --> I
```

A classificação determinística é realizada pelo notebook a partir das regras implementadas, independentemente da interpretação assistida por IA.

A IA atua como mecanismo complementar de interpretação dos resultados, sem substituir as evidências extraídas, os critérios determinísticos ou a análise científica realizada pelo pesquisador.

### 5.3. Relatório da análise técnica

O relatório resultante da análise está disponível em:

**[Relatório da análise técnica dos pipelines](./pipeline/reports/pipeline-technical-analysis.html)**

O relatório reúne as saídas armazenadas da análise. A inspeção visual em navegador e a navegação efetiva permanecem pendentes.

O relatório HTML é gerado a partir do notebook de análise técnica, preservando o código-fonte e os resultados armazenados em suas células, sem reexecutar a análise ou realizar novas chamadas à API de Inteligência Artificial.

### 5.4. Testes automatizados e verificações complementares

O notebook de análise preserva 38 resultados de testes do instrumento. A primeira integração do gerador aprovou 20 testes próprios e 53 verificações complementares.

#### Testes automatizados

| Conjunto | Testes |
|----------|-------:|
| Classificação determinística | 16 |
| Validação dos prompts | 12 |
| Análise longitudinal | 10 |
| Integração e regressão do relatório HTML | 20 |

#### Verificações complementares

| Conjunto | Verificações |
|----------|-------------:|
| Verificação estrutural do notebook | 13 |
| Verificação dos resultados armazenados | 16 |
| Verificação da integridade do relatório HTML | 24 |
| **Total** | **53** |

Os resultados da análise estão armazenados no notebook correspondente. O notebook gerador é disponibilizado sem saídas de execução.

Esses procedimentos contribuem para verificar a consistência computacional dos resultados e a integridade dos artefatos disponibilizados.

> [!IMPORTANT]
> A aprovação dos testes automatizados e das verificações complementares não constitui uma validação científica independente das classificações sociotécnicas atribuídas durante o estudo de caso.

### 5.5. Consulta e reprodução da análise

#### Consulta sem reexecução

1. Acessar o notebook de análise disponibilizado no repositório.
2. Consultar o código-fonte e os resultados armazenados nas células.
3. Consultar a referência ao HTML gerado na documentação do pipeline. A inspeção visual permanece pendente.

Essa modalidade permite consultar os resultados registrados durante o estudo sem realizar novas chamadas à API de Inteligência Artificial.

#### Reprodução da análise computacional

1. Consultar a documentação do pipeline.
2. Obter o notebook de análise técnica.
3. Abrir o notebook em um ambiente Jupyter local. O Colab é uma alternativa para upload manual, conforme a documentação do pipeline.
4. Configurar a entrada dos snapshots V1–V4.
5. Preparar as dependências e selecionar o modo de análise conforme a [documentação do pipeline](./pipeline/README.md).
6. Executar os procedimentos de extração, classificação e análise.
7. Consultar os resultados e as verificações realizadas.

A execução das etapas de interpretação assistida por IA depende adicionalmente das condições de acesso à API e da disponibilidade do modelo utilizado.

A reprodução das interpretações não implica a obtenção de respostas textualmente idênticas às registradas na execução original.

A análise determinística foi validada de ponta a ponta localmente, sem chamadas à API de IA. A validação experimental não incluiu execução real no Colab ou no modo assistido.

#### Reprodução do relatório HTML

1. Obter o notebook de análise com seus resultados armazenados.
2. Obter o notebook de geração do relatório HTML.
3. Configurar os arquivos de entrada e saída.
4. Executar os procedimentos de geração e verificação.
5. Conferir as verificações estáticas do relatório resultante.

A geração do relatório HTML não requer a reexecução da análise técnica nem novas chamadas à API de IA.

### 5.6. Escopo da reprodução

| Procedimento | Possibilidade de reprodução ou verificação |
|--------------|-------------------------------------------|
| Consulta aos artefatos técnicos V1–V4 | Disponível. |
| Consulta aos resultados armazenados | Disponível. |
| Extração automática das evidências | Reproduzível mediante os requisitos documentados. |
| Classificação determinística | Reproduzível a partir dos artefatos e das regras implementadas. |
| Interpretação assistida por IA | Dependente do modelo e das condições de acesso à API. |
| Geração do relatório HTML | Reproduzível a partir do notebook com resultados armazenados. |
| Reexecução dos pipelines nos ambientes originais | Não disponibilizada. |
| Reprodução integral da coleta empírica | Dependente de acesso autorizado às fontes originais. |
| Validação independente das classificações sociotécnicas | Constitui oportunidade de continuidade da pesquisa. |

A reprodução da análise automatizada permite verificar as evidências extraídas dos arquivos de configuração disponibilizados.

Essa reprodução não equivale à reexecução dos pipelines nos ambientes originais da instituição nem à validação independente das classificações sociotécnicas atribuídas durante o estudo de caso.

### Documentação complementar

**[Análise técnica dos pipelines](./pipeline/README.md)**

[↑ Voltar ao sumário](#sumário)

---

## 6. Classificação e instanciação da taxonomia DevOps

O diretório [taxonomy/](./taxonomy/) reúne os artefatos utilizados na aplicação da taxonomia harmonizada de DevOps aos cenários de legado e modernização.

A utilização da mesma estrutura conceitual nos dois cenários permite realizar uma comparação estruturada das práticas identificadas durante o estudo.

### 6.1. Matriz de classificação

O arquivo [devops_classification_revised.xlsx](./taxonomy/classification/devops_classification_revised.xlsx) contém a matriz utilizada para registrar as classificações dos elementos da taxonomia e suas respectivas justificativas.

A matriz está organizada segundo três perspectivas.

| Perspectiva | Aspectos considerados |
|-------------|----------------------|
| Team | Equipes, autonomia, comunicação, colaboração e compartilhamento de conhecimentos, responsabilidades e ferramentas. |
| Management | Gestão de produtos, projetos, métricas, riscos e mecanismos de feedback. |
| Technology | Automação, infraestrutura, plataforma e ciclo de vida das aplicações. |

#### Distribuição das classificações

| Perspectiva | Cenário legado | Cenário modernizado | Total |
|-------------|---------------:|--------------------:|------:|
| Team | 42 | 42 | 84 |
| Management | 10 | 10 | 20 |
| Technology | 8 | 8 | 16 |
| **Total** | **60** | **60** | **120** |

Para cada elemento analisado, a matriz registra os valores atribuídos aos cenários e os identificadores das justificativas associadas às evidências consideradas na classificação.

#### Organização da matriz

| Aba | Finalidade |
|-----|------------|
| `Instanciação de Team` | Classificações da perspectiva Team. |
| `Instanciação de Management` | Classificações da perspectiva Management. |
| `Instanciação Tecnologia` | Classificações da perspectiva Technology. |
| `Enumerations` | Valores das enumerações utilizados na instanciação. |
| `Motivo Legado` | Justificativas das classificações do cenário legado. |
| `Motivo Modernização` | Justificativas das classificações do cenário modernizado. |

As justificativas utilizam os identificadores `L_XX` e `M_XX`, permitindo estabelecer rastreabilidade entre as evidências consideradas, as decisões de classificação e os elementos representados nos diagramas.

**Artefato:** [Matriz de classificação das práticas DevOps](./taxonomy/classification/devops_classification_revised.xlsx).

### 6.2. Instanciação do cenário legado

A instanciação do cenário legado representa as condições organizacionais e tecnológicas identificadas antes das ações de modernização analisadas no estudo.

Nesse cenário, predominavam a especialização funcional das equipes, a heterogeneidade tecnológica, o compartilhamento limitado de conhecimentos e responsabilidades e a realização predominantemente manual das atividades de desenvolvimento e operação.

[![Instanciação da taxonomia DevOps no cenário legado](./taxonomy/instantiation/legacy/taxonomy_instantiation_legacy_revised.png)](./taxonomy/instantiation/legacy/taxonomy_instantiation_legacy_revised.pdf)

*Figura 1 – Instanciação da taxonomia harmonizada DevOps no cenário legado.*

| Formato | Acesso |
|---------|--------|
| PDF | [Consultar diagrama](./taxonomy/instantiation/legacy/taxonomy_instantiation_legacy_revised.pdf) |
| PNG | [Consultar imagem](./taxonomy/instantiation/legacy/taxonomy_instantiation_legacy_revised.png) |

### 6.3. Instanciação do cenário modernizado

A instanciação do cenário modernizado representa as condições identificadas durante a modernização dos sistemas legados e a consolidação incremental de suas funcionalidades no portal corporativo de informações históricas de RH.

A adoção de uma arquitetura e de uma plataforma corporativas favoreceu a integração das ferramentas, a colaboração entre as equipes e o alinhamento dos objetivos em torno do produto.

Entretanto, permaneceram limitações relacionadas à autonomia das equipes, à gestão integrada do ciclo de vida do produto e à automação das atividades de desenvolvimento e operação.

A utilização dos mecanismos de automação disponibilizados pela plataforma corporativa favoreceu a padronização das atividades relacionadas à entrega, à implantação e à recuperação da aplicação.

Embora esses mecanismos automatizem parte das atividades, sua integração ao fluxo de desenvolvimento e operação ainda apresenta limitações e dependências de intervenções humanas.

[![Instanciação da taxonomia DevOps no cenário modernizado](./taxonomy/instantiation/modernization/taxonomy_instantiation_modernization_revised.png)](./taxonomy/instantiation/modernization/taxonomy_instantiation_modernization_revised.pdf)

*Figura 2 – Instanciação da taxonomia harmonizada DevOps no cenário modernizado.*

| Formato | Acesso |
|---------|--------|
| PDF | [Consultar diagrama](./taxonomy/instantiation/modernization/taxonomy_instantiation_modernization_revised.pdf) |
| PNG | [Consultar imagem](./taxonomy/instantiation/modernization/taxonomy_instantiation_modernization_revised.png) |

### 6.4. Interpretação dos diagramas

Os diagramas utilizam a notação UML e complementam a matriz de classificação, permitindo visualizar os elementos da taxonomia, seus relacionamentos e os valores atribuídos durante a instanciação.

Os arquivos PDF são recomendados para a inspeção detalhada dos diagramas, enquanto os arquivos PNG permitem sua visualização direta no repositório.

A presença de um elemento no diagrama não implica, isoladamente, a existência da estrutura organizacional correspondente ou a adoção da prática DevOps representada.

Sua interpretação deve considerar os valores atribuídos e as respectivas justificativas registradas na matriz de classificação.

### 6.5. Práticas de automação do ciclo de vida da aplicação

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

A instanciação da perspectiva Technology contempla práticas relacionadas à automação do ciclo de vida da aplicação, representadas na classe ALM e na interface `ALM_Interface`.

A tabela a seguir preserva o registro histórico dessas três operações.

| Prática | Cenário legado | Cenário modernizado | Justificativa da modernização |
|---------|:--------------:|:-------------------:|:-----------------------------:|
| Continuous Delivery | `absent` | `partial` | `M_52` |
| Continuous Deployment | `absent` | `partial` | `M_53` |
| Recovery Automation | `absent` | `partial` | `M_55` |

#### Capacidades e limitações identificadas

| Prática | Capacidades identificadas | Limitações identificadas |
|---------|--------------------------|--------------------------|
| Continuous Delivery | Versionamento por tags, conteinerização, automação da construção e fluxo corporativo padronizado. | Ausência de evidências de construção única e promoção do mesmo artefato entre ambientes. |
| Continuous Deployment | Execução automatizada da implantação por meio da plataforma corporativa. | Acionamento manual da publicação e ausência de promoção automática entre ambientes. |
| Recovery Automation | Implantação automatizada de uma versão anterior por meio da plataforma corporativa. | Identificação manual da falha e acionamento manual do rollback. |

Na perspectiva Technology, a preparação automatizada de versões pela plataforma corporativa sustenta a classificação `present` para a entrega contínua (TC_05) na modernização. A implantação (TC_06) e a recuperação (TC_08) são automatizadas na execução, mas dependem de acionamento humano e permanecem classificadas como `partial`.

As justificativas completas estão disponíveis na matriz de classificação e na documentação da instanciação.

### 6.6. Distinção entre Team e Technology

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

### 6.7. Relação com a análise longitudinal do pipeline

A classificação da automação do pipeline e a classificação das práticas na instanciação da taxonomia possuem escopos distintos e complementares.

| Aspecto | Análise longitudinal do pipeline | Instanciação da taxonomia |
|---------|----------------------------------|---------------------------|
| Instrumento | Rubrica determinística específica do estudo. | Taxonomia harmonizada DevOps. |
| Escopo | Automação observável nos artefatos técnicos V1–V4. | Práticas DevOps identificadas no contexto do estudo de caso. |
| Evidências | Artefatos técnicos das versões analisadas. | Evidências técnicas, organizacionais e mecanismos da plataforma corporativa. |
| Procedimento | Extração automática e classificação determinística. | Classificação dos elementos da taxonomia fundamentada nas evidências disponíveis. |
| Resultado | Nível de automação do pipeline por versão. | Classificações das práticas nas perspectivas Team, Management e Technology. |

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

    I["Instanciação da taxonomia"]
    J["Classificações sociotécnicas"]

    A --> B --> C --> D

    B --> I
    E --> I
    F --> I
    G --> I
    H --> I

    I --> J
```

A ausência de evidências de deploy, promoção ou rollback automatizados nos pipelines analisados não comprova a inexistência dessas capacidades em mecanismos externos ao pipeline.

Essa distinção permite compreender as classificações atribuídas às práticas de entrega, implantação e recuperação na perspectiva Technology, considerando os mecanismos disponibilizados pela plataforma corporativa, sem alterar os resultados determinísticos da análise longitudinal dos pipelines.

> [!NOTE]
> A classificação da automação do pipeline não representa, isoladamente, a maturidade DevOps global da equipe, do projeto ou da organização.

### Documentação complementar

- [Taxonomia DevOps](./taxonomy/README.md).
- [Instanciação da Taxonomia DevOps](./taxonomy/instantiation/README.md).
- [Matriz de classificação](./taxonomy/classification/devops_classification_revised.xlsx).

[↑ Voltar ao sumário](#sumário)

---

## 7. Ciclo proposto de avaliação e evolução da maturidade DevOps

A aplicação da taxonomia aos cenários de legado e modernização possibilita identificar mudanças, permanências e lacunas nas práticas DevOps.

A partir dessa utilização, propõe-se um ciclo de avaliação e evolução incremental da maturidade DevOps, considerando a integração das dimensões organizacionais, gerenciais e tecnológicas.

[![Ciclo proposto de avaliação e evolução da maturidade DevOps](./taxonomy/evolution-cycle/devops-maturity-evolution-cycle.svg)](./taxonomy/evolution-cycle/devops-maturity-evolution-cycle.svg)

*Figura 3 – Ciclo proposto de avaliação e evolução da maturidade DevOps.*

### Etapas do ciclo

| Etapa | Finalidade | Situação |
|-------|------------|----------|
| Instanciação da taxonomia | Caracterizar as práticas DevOps com base nas evidências disponíveis. | Realizada no estudo de caso. |
| Identificação das lacunas | Identificar práticas ausentes, incipientes ou parcialmente incorporadas. | Realizada no estudo de caso. |
| Planejamento das melhorias | Priorizar oportunidades de melhoria. | Proposta de continuidade. |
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

A continuidade do ciclo considera a reinstanciação periódica da taxonomia e a validação independente das classificações.

A instanciação dos cenários e a identificação das lacunas estão relacionadas às atividades realizadas no estudo de caso.

O planejamento sistematizado das melhorias, a evolução das práticas orientada pelo ciclo e sua validação constituem propostas de continuidade da pesquisa.

### Exemplos de oportunidades de investigação

| Prática | Oportunidade de melhoria a investigar |
|---------|---------------------------------------|
| Continuous Delivery | Construção única e promoção do mesmo artefato entre ambientes. |
| Continuous Deployment | Integração entre validação do código e acionamento automatizado da implantação. |
| Recovery Automation | Integração entre detecção de falhas e mecanismos de recuperação. |

Essas oportunidades possuem caráter ilustrativo e não constituem um plano de melhorias aprovado ou implementado.

> [!IMPORTANT]
> O ciclo completo não foi integralmente executado ou validado empiricamente no estudo de caso. Sua aplicação e avaliação constituem oportunidades de continuidade da pesquisa.

### Documentação complementar

**[Ciclo Proposto de Avaliação e Evolução da Maturidade DevOps](./taxonomy/evolution-cycle/README.md)**

[↑ Voltar ao sumário](#sumário)

---

## 8. Rastreabilidade das evidências

Os artefatos foram organizados de modo a permitir a rastreabilidade entre as fontes empíricas, as evidências técnicas, as decisões de classificação e as instanciações da taxonomia DevOps.

A organização considera tanto as evidências obtidas por meio da análise dos artefatos técnicos quanto aquelas utilizadas na caracterização empírica do estudo.

### 8.1. Identificadores de rastreabilidade

| Identificador | Finalidade | Localização |
|---------------|------------|-------------|
| `L_XX` | Justificativas associadas às classificações do cenário legado. | Aba `Motivo Legado`. |
| `M_XX` | Justificativas associadas às classificações do cenário modernizado. | Aba `Motivo Modernização`. |
| `Q_XX` | Indicadores quantitativos utilizados na caracterização empírica do estudo. | Relatórios quantitativos. |

Os identificadores permitem distinguir as justificativas das classificações sociotécnicas dos indicadores quantitativos descritivos e observacionais.

### 8.2. Rastreabilidade quantitativa

```mermaid
flowchart LR
    A["Fonte empírica sanitizada"]
    B["Indicador Q_XX"]
    C["Relatório quantitativo"]
    D["Resultado apresentado no artigo"]

    A --> B --> C --> D
```

### 8.3. Rastreabilidade das evidências técnicas

```mermaid
flowchart LR
    A["Artefatos V1–V4"]
    B["Notebook reproduzível"]
    C["Evidências técnicas"]
    D["Classificação determinística"]
    E["Relatório HTML"]

    A --> B --> C --> D --> E
```

### 8.4. Rastreabilidade das classificações sociotécnicas

```mermaid
flowchart TD
    A["Evidências empíricas"]
    B["Evidências técnicas"]
    C["Evidências organizacionais"]
    D["Mecanismos da plataforma corporativa"]

    E["Justificativas L_XX e M_XX"]
    F["Matriz de classificação"]
    G["Instanciação do cenário legado"]
    H["Instanciação do cenário modernizado"]
    I["Comparação entre os cenários"]

    A --> E
    B --> E
    C --> E
    D --> E

    E --> F
    F --> G
    F --> H
    G --> I
    H --> I
```

### 8.5. Integração dos resultados

```mermaid
flowchart TD
    A["Indicadores quantitativos Q_XX"]
    B["Resultados da análise longitudinal"]
    C["Comparação das instanciações"]

    A --> D["Análise integrada dos resultados"]
    B --> D
    C --> D

    D --> E["Identificação das lacunas"]
    E --> F["Proposta de evolução da maturidade DevOps"]
```

As representações apresentam as relações entre os principais artefatos disponibilizados no repositório, não constituindo um fluxo integralmente automatizado de classificação.

As evidências extraídas pelos notebooks complementam a análise realizada pelo pesquisador, sem substituir a interpretação das evidências qualitativas.

### 8.6. Consistência interna dos artefatos

A correspondência entre os valores registrados na matriz e os valores representados nos diagramas constitui um critério de consistência interna dos artefatos.

| Critério | Finalidade |
|----------|------------|
| Evidências e justificativas | Verificar a fundamentação das classificações atribuídas. |
| Justificativas e matriz | Verificar a correspondência entre os valores e suas justificativas. |
| Matriz e diagramas | Verificar a correspondência entre as classificações registradas e representadas. |
| Notebook e relatório HTML | Verificar a preservação dos resultados computacionais. |
| Documentação e artefatos | Preservar a coerência entre os procedimentos descritos e os materiais disponibilizados. |

Essa correspondência não substitui a validação independente das classificações atribuídas.

[↑ Voltar ao sumário](#sumário)

---

## 9. Sanitização e anonimização

Os artefatos disponibilizados neste repositório foram selecionados e submetidos a procedimentos de sanitização destinados a reduzir a exposição de informações capazes de identificar a instituição e os participantes do estudo.

Esses procedimentos consideram informações relacionadas à identificação institucional, aos usuários, aos ambientes, à infraestrutura e às configurações internas.

### Informações consideradas na sanitização

| Categoria | Informações consideradas |
|-----------|--------------------------|
| Identificação pessoal | Nomes, identificadores e endereços de e-mail. |
| Identificação visual | Fotografias e avatares. |
| Identificação institucional | Nomes, marcas e identificadores institucionais. |
| Infraestrutura | Endereços de rede, URLs internas e informações sensíveis dos ambientes. |
| Configurações | Credenciais, tokens e outros valores sensíveis. |
| Repositório | Informações capazes de identificar participantes ou ambientes internos. |

A sanitização busca preservar as informações técnicas e metodológicas necessárias à compreensão dos resultados e à reprodução das análises disponibilizadas.

### Fluxo geral de sanitização

```mermaid
flowchart TD
    A["Artefatos originais de acesso restrito"]
    B["Identificação de informações sensíveis"]
    C["Remoção ou substituição"]
    D["Preservação das informações necessárias à análise"]
    E["Artefatos sanitizados"]
    F["Material suplementar público"]

    A --> B --> C --> D --> E --> F
```

Os artefatos originais que contenham informações restritas não integram o conjunto público de evidências.

A sanitização reduz os riscos de identificação, mas não constitui garantia absoluta de anonimização, considerando a possibilidade de associação indireta entre informações presentes em diferentes fontes.

> [!IMPORTANT]
> A disponibilização dos artefatos sanitizados não implica a disponibilização das fontes originais, das regras privadas de substituição ou do acesso aos ambientes internos da instituição.

[↑ Voltar ao sumário](#sumário)

---

## 10. Escopo e limitações

Os artefatos representam as condições identificadas no contexto e no recorte temporal do estudo de caso.

A análise considera a modernização dos sistemas legados associados ao portal corporativo de informações históricas de RH, não constituindo uma avaliação geral da maturidade DevOps da instituição.

### 10.1. Limitações metodológicas

| Limitação | Descrição |
|-----------|-----------|
| Contexto do estudo | Os resultados representam o contexto organizacional e tecnológico analisado. |
| Recorte temporal | As classificações e os indicadores consideram as evidências disponíveis nos períodos analisados. |
| Natureza observacional | Os indicadores quantitativos possuem natureza descritiva e observacional. |
| Causalidade | A comparação entre os cenários não estabelece, isoladamente, relações de causalidade. |
| Abrangência das evidências | A ausência de evidências não comprova necessariamente a inexistência de uma prática fora do escopo analisado. |
| Maturidade DevOps | A quantidade de classificações alteradas não constitui um índice global de maturidade. |
| Métricas DORA | Os indicadores quantitativos não correspondem diretamente às métricas DORA. |
| Generalização | Os resultados não devem ser generalizados para contextos não abrangidos pelo estudo. |

### 10.2. Limitações da análise automatizada

| Limitação | Descrição |
|-----------|-----------|
| Escopo técnico | A análise considera as capacidades observáveis nos artefatos V1–V4. |
| Configuração e execução | A presença de uma configuração não comprova sua execução efetiva. |
| Mecanismos externos | Capacidades disponibilizadas pela plataforma corporativa podem não estar representadas nos arquivos dos pipelines. |
| Classificação determinística | A rubrica caracteriza especificamente a automação do pipeline. |
| Interpretação assistida por IA | A interpretação não substitui a análise científica nem constitui validação independente. |
| Reprodução | A reprodução da análise automatizada não equivale à reprodução integral do estudo de caso. |

### 10.3. Limitações da instanciação

A classificação de uma prática como ausente requer evidências suficientes de sua não adoção no escopo analisado. A insuficiência de evidências, isoladamente, não fundamenta essa classificação.

A quantidade de classificações alteradas entre os cenários não constitui um índice de maturidade DevOps, considerando que os elementos da taxonomia possuem naturezas e critérios de classificação distintos.

A comparação entre os cenários possui caráter descritivo e analítico.

As mudanças observadas não estabelecem, isoladamente, relações de causalidade entre as ações de modernização e a adoção das práticas DevOps.

### 10.4. Limitações da reprodutibilidade

A reprodução da análise automatizada dos pipelines não implica a reprodução integral do estudo de caso, uma vez que parte das classificações depende da interpretação das evidências organizacionais e tecnológicas.

A reprodução integral da coleta e da sanitização das fontes empíricas depende do acesso autorizado aos artefatos originais e às regras privadas de substituição.

### 10.5. Continuidade da pesquisa

A validação independente das classificações, a ampliação das evidências quantitativas e a aplicação periódica da taxonomia constituem oportunidades de continuidade da pesquisa.

| Oportunidade | Finalidade |
|--------------|------------|
| Validação independente das classificações | Avaliar a consistência das classificações atribuídas. |
| Ampliação das evidências quantitativas | Complementar a caracterização das práticas e dos resultados observados. |
| Reinstanciação periódica da taxonomia | Acompanhar a evolução das práticas DevOps. |
| Aplicação do ciclo proposto | Investigar sua contribuição para a evolução incremental das práticas. |
| Avaliação em outros contextos | Investigar a aplicabilidade e as limitações dos instrumentos utilizados. |
| Avaliação do rejuvenescimento | Investigar a contribuição da evolução das práticas DevOps para a evolução sustentável dos sistemas legados. |

> [!WARNING]
> Os resultados não representam uma avaliação geral da maturidade DevOps da instituição e não devem ser generalizados para sistemas, equipes, instituições ou períodos não abrangidos pelas evidências analisadas.

[↑ Voltar ao sumário](#sumário)

---

## 11. Referência conceitual

Díaz et al. (2024). Harmonizing DevOps taxonomies — A grounded theory study. Journal of Systems and Software.

### Material suplementar da taxonomia original

| Recurso | Descrição | Acesso |
|---------|-----------|--------|
| Repositório dos autores | Material suplementar da taxonomia harmonizada DevOps — versão V1.0.0. | [GitHub](https://github.com/jdiazfernandez/devops_taxonomies.github.io/tree/V1.0.0) |
| Material de replicação | Artefatos disponibilizados pelos autores da taxonomia. | [Zenodo](https://doi.org/10.5281/zenodo.6948397) |

A estrutura conceitual, os nomes dos elementos e os valores das enumerações utilizados na instanciação tomam como referência o material disponibilizado pelos autores.

A rubrica determinística de classificação da automação do pipeline e o ciclo proposto de avaliação e evolução da maturidade DevOps constituem instrumentos desenvolvidos no contexto deste estudo.

[↑ Voltar ao sumário](#sumário)

---

## 12. Navegação pelo material suplementar

### Evidências empíricas

| Artefato | Acesso |
|----------|--------|
| Documentação das evidências | [README](./evidence/README.md) |
| Fontes empíricas sanitizadas | Acesso restrito. Consulte as descrições na seção 2.1. |
| Evidências quantitativas do Portal | [PDF](./evidence/quantitative/portal-usage-evidence.pdf) |
| Evidências quantitativas dos pipelines | [PDF](./evidence/quantitative/gitlab-pipeline-evidence.pdf) |
| Histórico de commits | Acesso restrito |

### Análise longitudinal do pipeline

| Artefato | Acesso |
|----------|--------|
| Documentação da análise | [README](./pipeline/README.md) |
| Artefatos da versão V1 | [Diretório](./pipeline/V1%20-%20MVP/) |
| Artefatos da versão V2 | [Diretório](./pipeline/V2/) |
| Artefatos da versão V3 | [Diretório](./pipeline/V3/) |
| Artefatos da versão V4 | [Diretório](./pipeline/V4/) |
| Notebook de análise técnica | [IPYNB](./pipeline/notebooks/pipeline_technical_analysis_colab.ipynb) |
| Notebook de geração do relatório | [IPYNB](./pipeline/notebooks/generate-analysis-html.ipynb) |
| Relatório da análise automatizada | [HTML](./pipeline/reports/pipeline-technical-analysis.html) |

### Taxonomia DevOps

| Artefato | Acesso |
|----------|--------|
| Documentação da taxonomia | [README](./taxonomy/README.md) |
| Matriz de classificação | [XLSX](./taxonomy/classification/devops_classification_revised.xlsx) |
| Documentação da instanciação | [README](./taxonomy/instantiation/README.md) |
| Instanciação do cenário legado | [PDF](./taxonomy/instantiation/legacy/taxonomy_instantiation_legacy_revised.pdf) |
| Instanciação do cenário modernizado | [PDF](./taxonomy/instantiation/modernization/taxonomy_instantiation_modernization_revised.pdf) |
| Ciclo de evolução da maturidade DevOps | [README](./taxonomy/evolution-cycle/README.md) |
| Representação do ciclo proposto | [SVG](./taxonomy/evolution-cycle/devops-maturity-evolution-cycle.svg) |

---

[↑ Voltar ao sumário](#sumário)

*Material suplementar ao estudo de caso sobre a adoção de práticas DevOps na modernização de sistemas legados em uma instituição pública brasileira.*
