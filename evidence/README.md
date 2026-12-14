
# Evidências Empíricas

![Indicadores](https://img.shields.io/badge/Indicadores_quantitativos-14-blue)
![Commits](https://img.shields.io/badge/Commits-367-blue)
![Relatórios](https://img.shields.io/badge/Relatórios_quantitativos-2-blue)
![Fontes](https://img.shields.io/badge/Fontes_empíricas-6-blue)
![Sanitização](https://img.shields.io/badge/Dados-Sanitizados-lightgrey)
![Natureza](https://img.shields.io/badge/Análise-Descritiva_e_observacional-lightgrey)

> Material complementar ao estudo de caso sobre a adoção de práticas DevOps na modernização de sistemas legados.

## Visão geral

Este diretório reúne as evidências empíricas utilizadas para apoiar a caracterização quantitativa e temporal do estudo de caso longitudinal.

Os relatórios quantitativos estão disponíveis neste diretório. As seis fontes empíricas sanitizadas têm acesso restrito e sua divulgação depende de autorização específica. Os nomes dos arquivos identificam as fontes utilizadas no estudo.

Essas evidências complementam a instanciação da taxonomia harmonizada de DevOps e a análise longitudinal das práticas de automação do pipeline das versões V1, V2, V3 e V4 do sistema estudado.

### Indicadores do conjunto de evidências

| Indicador | Quantidade |
|-----------|-----------:|
| Indicadores quantitativos de uso do Portal | 5 |
| Indicadores quantitativos do pipeline | 9 |
| Total de indicadores quantitativos | 14 |
| Registros no histórico sanitizado de commits (acesso restrito) | 367 |
| Relatórios de evidências quantitativas | 2 |
| Arquivos de fontes empíricas sanitizadas (acesso restrito) | 6 |

> [!IMPORTANT]
> Os indicadores disponibilizados possuem natureza quantitativa, descritiva e observacional. Sua utilização não estabelece, isoladamente, relações de causalidade entre a adoção das práticas DevOps e os resultados observados no estudo de caso.

---

## Sumário

- [Visão geral](#visão-geral)
- [Acesso rápido](#acesso-rápido)
- [Estrutura do diretório](#estrutura-do-diretório)
- [Organização das evidências](#organização-das-evidências)
- [Evidências quantitativas](#evidências-quantitativas)
  - [Evidências de uso do Portal](#evidências-de-uso-do-portal)
  - [Evidências do pipeline de integração](#evidências-do-pipeline-de-integração)
- [Evidências complementares do repositório](#evidências-complementares-do-repositório)
- [Evidências da evolução temporal](#evidências-da-evolução-temporal)
- [Rastreabilidade](#rastreabilidade)
- [Relação com a instanciação da taxonomia](#relação-com-a-instanciação-da-taxonomia)
- [Relação com a análise longitudinal do pipeline](#relação-com-a-análise-longitudinal-do-pipeline)
- [Interpretação das evidências](#interpretação-das-evidências)
- [Sanitização e anonimização](#sanitização-e-anonimização)
- [Escopo de reprodutibilidade](#escopo-de-reprodutibilidade)
- [Escopo e limitações](#escopo-e-limitações)
- [Material complementar](#material-complementar)
- [Navegação](#navegação)

---

## Acesso rápido

### Relatórios de evidências quantitativas

| Relatório | Indicadores | Acesso |
|-----------|-------------|--------|
| Evidências de uso do Portal | Q_01–Q_05 | [PDF](./quantitative/portal-usage-evidence.pdf) |
| Evidências do pipeline de integração | Q_06–Q_14 | [PDF](./quantitative/gitlab-pipeline-evidence.pdf) |

### Fontes empíricas do Portal

| Fonte | Formato | Acesso |
|-------|:-------:|--------|
| Dashboard administrativo | PNG | Acesso restrito |
| Log de Auditoria | PNG | Acesso restrito |

### Fontes empíricas do GitLab

| Fonte | Formato | Acesso |
|-------|:-------:|--------|
| Histórico de pipelines | PDF | Acesso restrito |
| Repository Graph | PDF | Acesso restrito |
| Issue Board | PDF | Acesso restrito |
| Histórico de commits | TXT | Acesso restrito |

> [!TIP]
> Consulte os relatórios quantitativos para examinar os indicadores. A conferência direta dos seis arquivos auxiliares depende de acesso autorizado.

[↑ Voltar ao sumário](#sumário)

---

## Estrutura do diretório

```text
evidence/
├── README.md
└── quantitative/
    ├── portal-usage-evidence.pdf
    └── gitlab-pipeline-evidence.pdf
```

### Organização dos diretórios

| Diretório | Conteúdo |
|-----------|----------|
| [`quantitative/`](./quantitative/) | Relatórios produzidos a partir das fontes empíricas. |

As descrições a seguir relacionam os relatórios às fontes restritas utilizadas na análise.

[↑ Voltar ao sumário](#sumário)

---

## Organização das evidências

As evidências empíricas descritas neste diretório possuem funções complementares na caracterização do estudo de caso.

| Conjunto de evidências | Finalidade |
|-----------------------|------------|
| Uso operacional do Portal | Caracterizar quantitativamente a utilização do sistema modernizado. |
| Histórico de pipelines | Caracterizar quantitativamente as execuções observadas no ambiente de integração contínua. |
| Repository Graph | Complementar a caracterização da evolução e da integração do código. |
| Issue Board | Complementar a caracterização da organização e do acompanhamento das atividades. |
| Histórico de commits | Complementar a caracterização temporal da evolução funcional e tecnológica do sistema. |

### Visão integrada das fontes empíricas

```mermaid
flowchart TD
    A["Evidências empíricas"]

    A --> B["Portal modernizado"]
    A --> C["GitLab"]

    B --> D["Dashboard administrativo"]
    B --> E["Log de Auditoria"]

    C --> F["Histórico de pipelines"]
    C --> G["Repository Graph"]
    C --> H["Issue Board"]
    C --> I["Histórico de commits"]

    D --> J["Indicadores Q_01–Q_04"]
    E --> K["Indicador Q_05"]
    F --> L["Indicadores Q_06–Q_14"]

    J --> M["Relatório de uso do Portal"]
    K --> M
    L --> N["Relatório do pipeline"]

    G --> O["Evidências complementares"]
    H --> O
    I --> O

    M --> P["Caracterização empírica do estudo"]
    N --> P
    O --> P
```

A utilização dessas fontes permite complementar a caracterização das práticas DevOps com observações quantitativas e temporais relacionadas ao sistema estudado.

[↑ Voltar ao sumário](#sumário)

---

## Evidências quantitativas

As evidências quantitativas estão organizadas em dois conjuntos principais: uso operacional do Portal modernizado e histórico do pipeline de integração.

### Distribuição dos indicadores

| Conjunto | Identificadores | Quantidade |
|----------|-----------------|-----------:|
| Uso operacional do Portal | Q_01–Q_05 | 5 |
| Pipeline de integração | Q_06–Q_14 | 9 |
| **Total** | **Q_01–Q_14** | **14** |

### Evidências de uso do Portal

As fontes de acesso restrito do Portal são capturas sanitizadas das interfaces administrativas do sistema modernizado.

Essas fontes sustentam indicadores relacionados aos usuários cadastrados, à utilização do sistema e aos registros apresentados pelas interfaces administrativas.

#### Indicadores quantitativos

| ID | Indicador | Fonte |
|----|-----------|-------|
| `Q_01` | Usuários cadastrados | Dashboard administrativo |
| `Q_02` | Usuários ativos nos últimos 30 dias | Dashboard administrativo |
| `Q_03` | Usuários ativos nos últimos 7 dias | Dashboard administrativo |
| `Q_04` | Total de logs apresentado pelo dashboard | Dashboard administrativo |
| `Q_05` | Registros disponibilizados no Log de Auditoria | Log de Auditoria |

#### Dashboard administrativo

**Fonte:** `portal_dashboard_sanitized.png` (acesso restrito).

#### Log de Auditoria

**Fonte:** `audit_log_sanitized.png` (acesso restrito).

#### Relatório de evidências

A análise correspondente está documentada em:

**[portal-usage-evidence.pdf](./quantitative/portal-usage-evidence.pdf)**

> [!NOTE]
> Os indicadores representam as observações disponibilizadas pelas interfaces administrativas no contexto da coleta. Sua interpretação deve considerar o recorte temporal e as definições apresentadas no relatório de evidências.

[↑ Voltar ao sumário](#sumário)

### Evidências do pipeline de integração

As fontes de acesso restrito do GitLab incluem registros sanitizados do repositório de software e do ambiente de integração contínua.

A análise quantitativa do pipeline utiliza um recorte temporal encerrado no pipeline `#7435`.

#### Indicadores quantitativos

| ID | Indicador |
|----|-----------|
| `Q_06` | Pipelines incluídos no período analisado |
| `Q_07` | Pipelines apresentados com status Warning |
| `Q_08` | Pipelines apresentados com status Passed |
| `Q_09` | Execuções agendadas do Renovate |
| `Q_10` | Pipelines de merge associados ao Renovate |
| `Q_11` | Duração mediana dos pipelines |
| `Q_12` | Duração média dos pipelines |
| `Q_13` | Menor duração observada |
| `Q_14` | Maior duração observada |

#### Ressalva sobre Q_07 e Q_08

Para as mesmas 148 execuções, o relatório quantitativo registra 106 com status Warning e 42 com status Passed. A extração interpretada registra 105 com status Warning e 43 com status Passed. A divergência permanece sem reconciliação. Nenhuma das distribuições foi validada em caráter definitivo. Os indicadores Q_07 e Q_08 foram omitidos desta versão do artigo. Qualquer uso futuro desses indicadores depende da reconciliação dos valores.

#### Organização dos indicadores

| Categoria | Indicadores | Finalidade |
|-----------|-------------|------------|
| Execuções observadas | Q_06 | Caracterizar a quantidade de pipelines incluídos no recorte. |
| Status das execuções | Q_07 e Q_08 | Caracterizar os status apresentados pelas execuções observadas. |
| Gerenciamento de dependências | Q_09 e Q_10 | Identificar execuções relacionadas ao Renovate. |
| Duração das execuções | Q_11–Q_14 | Caracterizar descritivamente a duração dos pipelines. |

#### Fonte empírica

**`pipelines-sanitized.pdf` (acesso restrito)**

O arquivo de acesso restrito contém os registros sanitizados utilizados como fonte da análise quantitativa do pipeline.

#### Relatório de evidências

A análise correspondente está documentada em:

**[gitlab-pipeline-evidence.pdf](./quantitative/gitlab-pipeline-evidence.pdf)**

### Delimitação do recorte quantitativo

| Aspecto | Delimitação |
|---------|-------------|
| Fonte | Histórico sanitizado de pipelines do GitLab. |
| Último pipeline considerado | `#7435` |
| Natureza da análise | Quantitativa, descritiva e observacional. |
| Indicadores | Q_06–Q_14 |
| Relatório | `gitlab-pipeline-evidence.pdf` |

O recorte quantitativo deve ser interpretado considerando os critérios de inclusão e as observações documentadas no relatório correspondente.

> [!IMPORTANT]
> A execução de um pipeline não implica, necessariamente, a implantação de uma versão da aplicação em produção. Os indicadores apresentados não devem ser interpretados como medidas diretas da frequência de implantação.

[↑ Voltar ao sumário](#sumário)

---

## Evidências complementares do repositório

O Repository Graph, o Issue Board e o histórico sanitizado de commits são mantidos como evidências complementares da evolução e da rastreabilidade do repositório.

### Repository Graph

**Arquivo:** `repository-graph-complete-sanitized.pdf` (acesso restrito)

O Repository Graph complementa a caracterização da evolução do repositório, permitindo consultar registros relacionados à organização e à integração do código.

Sua interpretação deve considerar o contexto das atividades de desenvolvimento e o fluxo de trabalho utilizado pela equipe.

### Issue Board

**Arquivo:** `issue_boards_sanitized.pdf` (acesso restrito)

O Issue Board complementa as evidências relacionadas à organização, ao acompanhamento e à rastreabilidade das atividades de desenvolvimento.

A utilização dessa ferramenta contribui para a caracterização dos mecanismos de gestão e compartilhamento das informações relacionadas ao trabalho da equipe.

Entretanto, sua existência não implica, isoladamente, a adoção consolidada de práticas ágeis ou DevOps.

### Histórico de commits

**Arquivo:** `commits-sanitized.txt` (acesso restrito)

O histórico de commits complementa a caracterização temporal da evolução funcional e tecnológica do sistema estudado.

O procedimento de extração e as características desse conjunto de registros são apresentados na seção [Evidências da evolução temporal](#evidências-da-evolução-temporal).

### Síntese das fontes complementares

| Fonte | Contribuição para o estudo |
|-------|---------------------------|
| Repository Graph | Caracterização da evolução e integração do código. |
| Issue Board | Caracterização da organização e acompanhamento das atividades. |
| Histórico de commits | Caracterização temporal das atividades registradas no repositório. |

Essas fontes não são utilizadas, isoladamente, para inferir frequência de implantação, lead time, taxa de falha de mudanças ou tempo de recuperação.

[↑ Voltar ao sumário](#sumário)

---

## Evidências da evolução temporal

### Histórico de commits

O arquivo `commits-sanitized.txt` (acesso restrito) contém 367 registros de commits extraídos do histórico da branch principal do repositório de software.

A extração considerou o período de 01/09/2025 a 09/09/2026, com registros compreendidos entre 03/09/2025 e 09/09/2026.

### Características do conjunto de registros

| Característica | Informação |
|----------------|------------|
| Quantidade de registros | 367 |
| Branch de referência | `origin/main` |
| Início do período de extração | 01/09/2025 |
| Término do período de extração | 09/09/2026 |
| Data do primeiro registro | 03/09/2025 |
| Data do último registro | 09/09/2026 |
| Formato do arquivo | TXT |
| Codificação | UTF-8 |
| Formato das datas | ISO 8601 |
| Separador de campos | `\|` |

### Procedimento de extração

O histórico foi extraído por meio do comando `git log` e posteriormente submetido a um procedimento de sanitização utilizando PowerShell.

A extração foi realizada com o seguinte comando:

```powershell
git -c i18n.logOutputEncoding=UTF-8 log origin/main --since="2025-09-01T00:00:00-03:00" --until="2026-09-09T23:59:59-03:00" --pretty=format:"%H|%aI|%cI|%s"
```

O resultado foi armazenado em um arquivo de acesso restrito, posteriormente utilizado como entrada para o procedimento de sanitização.

### Fluxo de obtenção do histórico

```mermaid
flowchart TD
    A["Repositório original"]
    B["Extração por git log"]
    C["Arquivo original de acesso restrito"]
    D["Sanitização utilizando PowerShell"]
    E["commits-sanitized.txt"]
    F["Caracterização temporal do estudo"]

    A --> B --> C --> D --> E --> F
```

### Estrutura dos registros

Cada registro contém quatro campos separados pelo caractere `|`:

| Campo | Identificador Git | Descrição |
|-------|-------------------|-----------|
| Commit hash | `%H` | Identificador do commit. |
| Author date | `%aI` | Data de autoria do commit. |
| Committer date | `%cI` | Data registrada pelo responsável pelo commit. |
| Subject | `%s` | Descrição resumida do commit. |

As datas foram preservadas no formato ISO 8601, incluindo as informações de fuso horário.

O arquivo foi armazenado com codificação UTF-8 e permanece sob acesso restrito.

### Consolidação do histórico

O histórico consolidado substitui os seis arquivos anteriormente disponibilizados no formato Atom.

A utilização de um arquivo consolidado favorece a consulta aos registros, preservando sua organização temporal e os campos utilizados na caracterização do estudo.

### Relação com as versões V1–V4

Essa evidência complementa a caracterização temporal das entregas V1–V4, permitindo identificar registros associados à incorporação de funcionalidades, integração de código, gerenciamento de dependências e evolução das práticas DevOps.

| Aspecto | Contribuição do histórico |
|---------|--------------------------|
| Evolução funcional | Identificação de registros associados à incorporação de funcionalidades. |
| Integração de código | Identificação de atividades registradas no repositório. |
| Gerenciamento de dependências | Identificação de registros relacionados à atualização de dependências. |
| Evolução tecnológica | Identificação de mudanças registradas durante o período analisado. |
| Rastreabilidade temporal | Associação entre registros e períodos da evolução do sistema. |

> [!IMPORTANT]
> As datas dos commits representam atividades registradas no repositório de software e não necessariamente as datas de disponibilização das funcionalidades em produção.

[↑ Voltar ao sumário](#sumário)

---

## Rastreabilidade

Os indicadores quantitativos utilizam identificadores `Q_XX` para estabelecer a rastreabilidade entre as fontes empíricas, os relatórios de evidência e os resultados apresentados no artigo.

### Cadeia de rastreabilidade quantitativa

```mermaid
flowchart TD
    A["Fonte empírica sanitizada"]
    B["Indicador quantitativo Q_XX"]
    C["Relatório de evidências"]
    D["Resultado reportado no artigo"]

    A --> B --> C --> D
```

A cadeia de rastreabilidade permite identificar as fontes utilizadas para fundamentar os indicadores quantitativos apresentados no estudo.

### Correspondência entre fontes e indicadores

| Fonte empírica | Indicadores | Relatório |
|----------------|-------------|-----------|
| Dashboard administrativo | Q_01–Q_04 | [portal-usage-evidence.pdf](./quantitative/portal-usage-evidence.pdf) |
| Log de Auditoria | Q_05 | [portal-usage-evidence.pdf](./quantitative/portal-usage-evidence.pdf) |
| Histórico de pipelines | Q_06–Q_14 | [gitlab-pipeline-evidence.pdf](./quantitative/gitlab-pipeline-evidence.pdf) |

### Identificadores utilizados na pesquisa

Os identificadores `Q_XX` possuem finalidade distinta dos códigos `L_XX` e `M_XX` utilizados na instanciação da taxonomia DevOps.

| Identificador | Finalidade | Localização |
|---------------|------------|-------------|
| `Q_XX` | Identificar indicadores quantitativos utilizados na caracterização empírica do estudo. | Relatórios de evidências quantitativas. |
| `L_XX` | Identificar justificativas associadas às classificações do cenário legado. | Aba `Motivo Legado` da matriz de classificação. |
| `M_XX` | Identificar justificativas associadas às classificações do cenário modernizado. | Aba `Motivo Modernização` da matriz de classificação. |

Os códigos `L_XX` e `M_XX` identificam justificativas relacionadas à classificação sociotécnica dos cenários de legado e modernização, respectivamente, enquanto os códigos `Q_XX` identificam indicadores quantitativos utilizados na caracterização empírica do estudo.

### Rastreabilidade integrada

```mermaid
flowchart TD
    A["Evidências empíricas"]

    A --> B["Caracterização quantitativa"]
    A --> C["Caracterização sociotécnica"]

    B --> D["Indicadores Q_XX"]
    D --> E["Relatórios quantitativos"]

    C --> F["Justificativas L_XX e M_XX"]
    F --> G["Matriz de classificação"]
    G --> H["Diagramas de instanciação"]

    E --> I["Resultados do estudo de caso"]
    H --> I
```

As fontes empíricas podem contribuir para diferentes procedimentos analíticos, considerando a finalidade e o escopo de cada procedimento.

O histórico de commits complementa essa rastreabilidade ao permitir a identificação de registros associados à evolução funcional e tecnológica do sistema durante o período analisado.

> [!NOTE]
> Não se pressupõe uma correspondência direta ou individual entre cada indicador quantitativo `Q_XX` e cada justificativa `L_XX` ou `M_XX`.

[↑ Voltar ao sumário](#sumário)

---

## Relação com a instanciação da taxonomia

A instanciação da taxonomia harmonizada de DevOps considera as evidências técnicas e organizacionais disponíveis no contexto do estudo de caso.

As evidências empíricas disponibilizadas neste diretório complementam a caracterização das práticas identificadas nos cenários legado e modernizado.

### Contribuição das evidências

| Fonte | Possível contribuição para a instanciação |
|-------|-------------------------------------------|
| Dashboard administrativo | Contextualização da utilização operacional do sistema modernizado. |
| Log de Auditoria | Contextualização dos registros operacionais disponibilizados pelo sistema. |
| Histórico de pipelines | Caracterização das atividades observadas no ambiente de integração contínua. |
| Repository Graph | Caracterização da evolução e integração do código. |
| Issue Board | Caracterização dos mecanismos de organização e acompanhamento das atividades. |
| Histórico de commits | Caracterização temporal da evolução funcional e tecnológica do sistema. |

A utilização dessas fontes na instanciação deve considerar as características dos elementos da taxonomia, os critérios de classificação e as respectivas justificativas.

### Relação entre evidências e classificações

```mermaid
flowchart TD
    A["Evidências empíricas sanitizadas"]
    B["Evidências técnicas dos pipelines V1–V4"]
    C["Evidências organizacionais"]
    D["Mecanismos da plataforma corporativa"]

    E["Análise das evidências disponíveis"]
    F["Justificativas das classificações"]
    G["Matriz de classificação"]
    H["Diagramas de instanciação"]

    A --> E
    B --> E
    C --> E
    D --> E

    E --> F --> G --> H
```

A representação apresenta os conjuntos de evidências considerados no contexto mais amplo da pesquisa, sem pressupor que todos estejam integralmente disponibilizados neste diretório.

### Delimitação das evidências relacionadas à automação

A existência de registros de pipelines, commits, merges ou tags não comprova, isoladamente, a adoção das práticas de entrega contínua, implantação contínua ou recuperação automatizada.

A classificação dessas práticas na perspectiva Technology considera também as evidências relacionadas aos mecanismos de automação disponibilizados pela plataforma corporativa e às condições de sua utilização pela equipe.

| Prática | Limitação das fontes disponibilizadas neste diretório |
|---------|-------------------------------------------------------|
| Continuous Delivery | Os registros de pipelines e commits não comprovam, isoladamente, a construção única e a promoção do mesmo artefato entre ambientes. |
| Continuous Deployment | Os registros de pipelines, merges e tags não comprovam, isoladamente, a implantação automática em produção. |
| Recovery Automation | Os registros disponibilizados não comprovam, isoladamente, a integração entre a detecção de falhas e o acionamento automático da recuperação. |

As classificações e suas respectivas justificativas podem ser consultadas na matriz de classificação e nos diagramas de instanciação.

### Artefatos relacionados

| Artefato | Acesso |
|----------|--------|
| Instanciação revisada | [XLSX](../taxonomy/classification/devops_classification_revised.xlsx) |
| Matriz de reavaliação | [XLSX](../taxonomy/classification/devops_classification_reassessment_matrix.xlsx) |
| Instanciação original | [XLSX](../taxonomy/classification/devops_classification.xlsx) |
| Documentação da instanciação | [README](../taxonomy/instantiation/README.md) |
| Cenário legado revisado | [PDF](../taxonomy/instantiation/legacy/taxonomy_instantiation_legacy_revised.pdf) |
| Cenário modernizado revisado | [PDF](../taxonomy/instantiation/modernization/taxonomy_instantiation_modernization_revised.pdf) |

[↑ Voltar ao sumário](#sumário)

---

## Relação com a análise longitudinal do pipeline

A análise quantitativa do histórico de pipelines e a análise longitudinal dos artefatos técnicos das versões V1–V4 constituem procedimentos distintos e complementares.

A primeira considera os registros históricos disponibilizados pelo ambiente de integração contínua.

A segunda considera as evidências técnicas extraídas dos artefatos associados às quatro versões do sistema estudado.

### Comparação entre os procedimentos

| Aspecto | Análise quantitativa do histórico | Análise longitudinal dos artefatos |
|---------|-----------------------------------|------------------------------------|
| Diretório | `evidence/` | `pipeline/` |
| Fonte principal | Histórico sanitizado de pipelines. | Artefatos técnicos das versões V1–V4. |
| Unidade de análise | Registros de execução incluídos no recorte. | Versões do sistema estudado. |
| Procedimento | Caracterização quantitativa e descritiva. | Extração automática de evidências e classificação determinística. |
| Resultado | Indicadores Q_06–Q_14. | Classificação da automação do pipeline por versão. |
| Relatório | `gitlab-pipeline-evidence.pdf` | `pipeline-technical-analysis.html` |

### Integração dos procedimentos

```mermaid
flowchart TD
    A["Histórico sanitizado de pipelines"]
    B["Artefatos técnicos V1–V4"]

    A --> C["Análise quantitativa descritiva"]
    B --> D["Extração automática de evidências"]

    C --> E["Indicadores Q_06–Q_14"]
    D --> F["Classificação determinística da automação"]

    E --> G["Relatório quantitativo PDF"]
    F --> H["Relatório técnico HTML"]

    G --> I["Análise integrada do estudo de caso"]
    H --> I
```

A existência de uma configuração técnica nos artefatos do pipeline não implica, isoladamente, sua execução efetiva.

Da mesma forma, a existência de registros históricos de execução não permite identificar automaticamente todas as capacidades configuradas ou utilizadas em determinada versão do sistema.

A utilização complementar dos dois procedimentos permite caracterizar diferentes aspectos da automação do pipeline.

### Artefatos da análise longitudinal

| Artefato | Acesso |
|----------|--------|
| Documentação da análise | [README do pipeline](../pipeline/README.md) |
| Notebook de análise | [pipeline_technical_analysis_colab.ipynb](../pipeline/notebooks/pipeline_technical_analysis_colab.ipynb) |
| Notebook de geração do relatório | [generate-analysis-html.ipynb](../pipeline/notebooks/generate-analysis-html.ipynb) |
| Relatório técnico HTML | [pipeline-technical-analysis.html](../pipeline/reports/pipeline-technical-analysis.html) |

> [!IMPORTANT]
> A classificação determinística da automação do pipeline considera as evidências observáveis nos artefatos técnicos analisados. Ela não representa, isoladamente, a maturidade DevOps global da equipe, do projeto ou da organização.

[↑ Voltar ao sumário](#sumário)

---

## Interpretação das evidências

Os indicadores disponibilizados neste diretório possuem natureza quantitativa, descritiva e observacional.

Eles complementam as evidências técnicas e organizacionais utilizadas no estudo, mas não devem ser interpretados isoladamente como demonstração de causalidade ou melhoria de desempenho decorrente da adoção de práticas DevOps.

### Distinção entre atividades registradas e resultados operacionais

| Evidência | O que permite caracterizar | O que não permite concluir isoladamente |
|-----------|---------------------------|-----------------------------------------|
| Commit | Atividade registrada no repositório. | Disponibilização da funcionalidade em produção. |
| Merge | Integração de código. | Implantação em produção. |
| Tag | Identificação de uma versão. | Publicação efetiva da versão. |
| Pipeline | Execução registrada no ambiente de integração. | Implantação automática em produção. |
| Status Passed | Status apresentado pela execução. | Ausência de defeitos na aplicação. |
| Status Warning | Status apresentado pela execução. | Ocorrência de falha em produção. |
| Duração do pipeline | Tempo de execução observado. | Lead time completo de uma mudança. |
| Registro de auditoria | Evento registrado pelo sistema. | Ocorrência de incidente operacional. |

Em particular, execuções de pipelines, commits, merges e tags não são considerados equivalentes a implantações em produção.

### Relação com as métricas DORA

Os indicadores disponibilizados neste diretório não constituem, por si só, as métricas DORA de frequência de implantação, lead time for changes, change failure rate ou tempo de recuperação.

| Métrica | Limitação das evidências disponibilizadas |
|---------|-------------------------------------------|
| Deployment Frequency | A quantidade de pipelines, commits ou tags não corresponde necessariamente à quantidade de implantações em produção. |
| Lead Time for Changes | A duração dos pipelines não representa o intervalo completo entre a mudança de código e sua disponibilização em produção. |
| Change Failure Rate | Os status dos pipelines não identificam, isoladamente, as mudanças implantadas que provocaram falhas em produção. |
| Tempo de recuperação | Os registros disponibilizados não estabelecem, isoladamente, os intervalos entre a ocorrência de falhas e a recuperação do serviço. |

> [!WARNING]
> Os indicadores quantitativos apresentados não devem ser interpretados como métricas DORA sem a coleta e a análise das evidências necessárias à operacionalização de cada métrica.

[↑ Voltar ao sumário](#sumário)

---

## Sanitização e anonimização

Os artefatos disponibilizados publicamente neste diretório foram submetidos a procedimentos de sanitização antes da publicação.

Esses procedimentos buscaram reduzir a exposição de informações identificáveis e sensíveis, preservando as informações necessárias à análise e à rastreabilidade das evidências.

### Informações consideradas na sanitização

| Categoria | Informações consideradas |
|-----------|--------------------------|
| Identificação pessoal | Nomes e identificadores de pessoas. |
| Comunicação | Endereços de e-mail. |
| Identificação visual | Fotografias e avatares. |
| Identificação institucional | Nomes, marcas e identificadores institucionais. |
| Endereçamento interno | URLs internas. |
| Infraestrutura | Endereços de rede e informações sensíveis de infraestrutura. |
| Repositório | Nomes de branches capazes de identificar participantes. |
| Informações sensíveis | Credenciais, tokens e outras informações sensíveis. |

Essas informações foram removidas ou substituídas por valores neutros, quando identificadas durante os procedimentos de sanitização.

### Pseudonimização dos participantes

No histórico de commits, os nomes identificados dos participantes foram substituídos por identificadores pseudonimizados, como:

```text
[DEV_01]
[DEV_02]
[DEV_03]
...
```

Os identificadores pseudonimizados devem ser interpretados no contexto de cada fonte de evidência.

A semelhança entre identificadores utilizados em diferentes artefatos não implica, necessariamente, a correspondência entre os participantes representados.

### Preservação das informações necessárias à análise

Os hashes, as datas e as informações técnicas necessárias à análise foram preservados para favorecer a rastreabilidade das evidências.

### Fluxo geral de sanitização

```mermaid
flowchart TD
    A["Artefatos originais de acesso restrito"]
    B["Identificação de informações sensíveis"]
    C["Remoção ou substituição"]
    D["Preservação das informações necessárias à análise"]
    E["Artefatos sanitizados"]
    F["Disponibilização no pacote de replicação"]

    A --> B --> C --> D --> E --> F
```

### Limitações da sanitização

A sanitização reduz a exposição de informações identificáveis, mas não constitui garantia de anonimização integral.

A preservação de informações técnicas necessárias à rastreabilidade também deve ser considerada na avaliação dos riscos residuais de identificação.

Os artefatos originais não sanitizados permanecem sob acesso restrito e não integram o conjunto público de evidências.

> [!IMPORTANT]
> A disponibilização das evidências sanitizadas não implica a disponibilização das fontes originais, das regras privadas de substituição ou do acesso aos ambientes internos da organização.

[↑ Voltar ao sumário](#sumário)

---

## Escopo de reprodutibilidade

Os artefatos disponibilizados neste diretório permitem verificar as observações quantitativas e temporais utilizadas no estudo dentro dos limites impostos pela sanitização e pela proteção das informações institucionais.

### Possibilidades de verificação

| Atividade | Disponibilidade |
|-----------|-----------------|
| Consulta às fontes empíricas sanitizadas | Restrita. |
| Consulta aos relatórios quantitativos | Disponível. |
| Consulta aos indicadores Q_01–Q_14 | Disponível nos relatórios quantitativos, observada a ressalva sobre Q_07 e Q_08. |
| Consulta ao histórico sanitizado de commits | Restrita. |
| Verificação da estrutura dos registros de commits | Descrição disponível. A conferência do arquivo requer acesso autorizado. |
| Conferência direta dos indicadores com as fontes empíricas | Depende de acesso autorizado às fontes restritas. |
| Consulta aos artefatos originais não sanitizados | Restrita. |
| Reprodução integral da extração das fontes originais | Dependente de acesso autorizado. |
| Reprodução integral do procedimento de sanitização | Dependente das regras privadas de substituição. |
| Acesso aos ambientes internos da organização | Não disponibilizado. |

### Delimitação da reprodutibilidade

```mermaid
flowchart TD
    subgraph S1["Ambiente de acesso restrito"]
        A["Fontes empíricas originais"]
        B["Extração"]
        C["Sanitização"]

        A --> B --> C
    end

    subgraph S2["Pacote público de replicação"]
        D["Fontes empíricas sanitizadas"]
        E["Indicadores quantitativos"]
        F["Relatórios de evidências"]
        G["Verificação das observações"]

        D --> E --> F
        D --> G
        F --> G
    end

    C --> D
```

A reprodução integral do procedimento de extração e sanitização depende do acesso autorizado ao repositório original e às regras privadas de substituição.

O conjunto público não fornece acesso direto ao ambiente de produção ou aos sistemas internos da organização.

> [!NOTE]
> Os relatórios permitem consultar os indicadores. A verificação direta das fontes sanitizadas requer acesso autorizado.

[↑ Voltar ao sumário](#sumário)

---

## Escopo e limitações

As evidências disponibilizadas neste diretório representam observações realizadas no contexto e nos recortes temporais considerados no estudo de caso.

### Limitações metodológicas

| Limitação | Descrição |
|-----------|-----------|
| Natureza observacional | Os indicadores caracterizam as observações realizadas, sem estabelecer relações de causalidade. |
| Recorte temporal | Os resultados devem ser interpretados considerando os períodos de coleta e os critérios de inclusão. |
| Abrangência das fontes | As fontes representam os registros disponibilizados e considerados na análise. |
| Implantação em produção | Registros de pipelines, commits, merges e tags não constituem evidência direta de implantação em produção. |
| Métricas DORA | Os indicadores disponibilizados não correspondem diretamente às métricas DORA. |
| Sanitização | A proteção das informações institucionais limita a reprodução integral da coleta. |
| Generalização | Os resultados não devem ser generalizados para sistemas, equipes ou períodos não abrangidos pelo estudo. |
| Validação independente | A disponibilização das fontes e dos relatórios favorece a verificação, mas não constitui validação científica independente. |

### Delimitação em relação à maturidade DevOps

A quantidade de pipelines, commits, usuários ou registros operacionais não constitui, isoladamente, um indicador de maturidade DevOps.

A caracterização das práticas DevOps considera a análise integrada das evidências técnicas e organizacionais, utilizando a taxonomia harmonizada como instrumento analítico.

Os indicadores quantitativos complementam essa caracterização, mas não substituem os critérios e as justificativas utilizados na instanciação da taxonomia.

> [!WARNING]
> Os resultados apresentados não representam uma avaliação geral do desempenho operacional ou da maturidade DevOps da instituição.

[↑ Voltar ao sumário](#sumário)

---

## Material complementar

| Artefato | Finalidade | Acesso |
|----------|------------|--------|
| Instanciação revisada | Classificações vigentes e justificativas dos dois cenários. | [XLSX](../taxonomy/classification/devops_classification_revised.xlsx) |
| Matriz de reavaliação | Rastreabilidade das evidências, dos ajustes e das decisões classificatórias. | [XLSX](../taxonomy/classification/devops_classification_reassessment_matrix.xlsx) |
| Instanciação original | Registro histórico das classificações anteriores aos ajustes e à reavaliação. | [XLSX](../taxonomy/classification/devops_classification.xlsx) |
| Instanciação da taxonomia | Consulta aos diagramas revisados dos dois cenários. | [Documentação](../taxonomy/instantiation/README.md) |
| Análise longitudinal do pipeline | Consulta aos procedimentos e resultados da análise técnica V1–V4. | [Documentação](../pipeline/README.md) |
| Ciclo de evolução da maturidade DevOps | Consulta à proposta de avaliação e evolução incremental das práticas DevOps. | [Documentação](../taxonomy/evolution-cycle/README.md) |
| Documentação da taxonomia | Consulta à organização dos artefatos relacionados à taxonomia. | [Documentação](../taxonomy/README.md) |

[↑ Voltar ao sumário](#sumário)

---

## Navegação

| Destino | Acesso |
|---------|--------|
| README principal do repositório | [Voltar ao repositório](../README.md) |
| Sumário deste documento | [Voltar ao sumário](#sumário) |
| Relatórios quantitativos | [Acesso rápido](#acesso-rápido) |
| Fontes empíricas | Acesso restrito. Consulte as descrições neste documento. |
| Evidências quantitativas | [Consultar indicadores](#evidências-quantitativas) |
| Histórico de commits | Acesso restrito |
| Instanciação revisada | [XLSX](../taxonomy/classification/devops_classification_revised.xlsx) |
| Matriz de reavaliação | [XLSX](../taxonomy/classification/devops_classification_reassessment_matrix.xlsx) |
| Instanciação original | [XLSX](../taxonomy/classification/devops_classification.xlsx) |
| Instanciação da taxonomia | [Consultar instanciações](../taxonomy/instantiation/README.md) |
| Análise longitudinal do pipeline | [Consultar análise](../pipeline/README.md) |
| Ciclo de evolução da maturidade DevOps | [Consultar proposta](../taxonomy/evolution-cycle/README.md) |

---

*Material complementar ao estudo de caso sobre a adoção de práticas DevOps na modernização de sistemas legados.*
