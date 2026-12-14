# Pipeline Technical Analysis — V1–V4

Esta pasta reúne as evidências técnicas da análise longitudinal da automação observável no pipeline de quatro versões do sistema estudado. Os snapshots servem como entradas analíticas. A avaliação da implantação ou da operação em produção requer evidências adicionais.

## Sumário

- [Estrutura da pasta](#estrutura-da-pasta)
- [Síntese dos resultados](#síntese-dos-resultados)
- [Classificação das evidências](#classificação-das-evidências)
- [Extração e caracterização tecnológica](#extração-e-caracterização-tecnológica)
- [Objetivos de reprodução](#objetivos-de-reprodução)
- [Notebook de análise](#notebook-de-análise)
- [Notebook de geração do HTML](#notebook-de-geração-do-html)
- [Testes automatizados](#testes-automatizados)
- [Rastreabilidade](#rastreabilidade)
- [Limitações da validação](#limitações-da-validação)

## Estrutura da pasta

| Entrada ou artefato | Finalidade | Arquivos |
|---|---|---:|
| [V1 - MVP](./V1%20-%20MVP/) | Snapshot V1 | 12 |
| [V2](./V2/) | Snapshot V2 | 15 |
| [V3](./V3/) | Snapshot V3 | 15 |
| [V4](./V4/) | Snapshot V4 | 15 |
| [Notebook de análise](./notebooks/pipeline_technical_analysis_colab.ipynb) | Extração, classificação e validação, com saídas científicas armazenadas | 1 |
| [Notebook gerador](./notebooks/generate-analysis-html.ipynb) | Conversão e verificação, disponibilizado sem saídas de execução | 1 |
| [Relatório HTML](./reports/pipeline-technical-analysis.html) | Representação do notebook de análise com suas saídas armazenadas | 1 |

Os snapshots totalizam **57 arquivos**. Incluem, quando presentes, definições do pipeline, arquivos de build, configuração de contêineres, configuração de banco de dados e gerenciamento de dependências. Preserve os nomes, inclusive os iniciados por ponto, os bytes e a organização por versão. A entrada local espera arquivos regulares diretamente em cada diretório de snapshot.

## Síntese dos resultados

| Versão | Nível | Classificação |
|---|---:|---|
| V1 | 2 | Inicial/Ad hoc |
| V2 | 3 | Parcial/Emergente |
| V3 | 3 | Parcial/Emergente |
| V4 | 3 | Parcial/Emergente |

| Capacidade observável | V1 | V2 | V3 | V4 |
|---|:---:|:---:|:---:|:---:|
| Restore automatizado | — | ✓ | ✓ | ✓ |
| Build automatizado | — | ✓ | ✓ | ✓ |
| Análise SonarQube | ✓ | ✓ | ✓ | ✓ |
| Espera pelo Quality Gate | ✓ | ✓ | ✓ | ✓ |
| Testes automatizados da aplicação no pipeline | — | — | — | — |
| Quality Gate bloqueante | — | — | — | — |
| Deploy automatizado integrado ao pipeline | — | — | — | — |
| Promoção automática entre ambientes pelo pipeline | — | — | — | — |
| Rollback automatizado integrado ao pipeline | — | — | — | — |

A passagem do nível 2 ao 3 acompanha a identificação de restore e build automatizados a partir de V2. Versões no mesmo nível podem apresentar características técnicas distintas. A ausência de uma capacidade identificada nos snapshots delimita o resultado ao material analisado. A ocorrência da prática na plataforma ou na organização só pode ser avaliada com evidência adicional. A matriz longitudinal completa apresenta 38 evidências por versão.

## Classificação das evidências

A representação de três estados distingue **✓** (`true`, evidência positiva), **—** (`false`, capacidade não identificada no escopo avaliado) e **?** (`null`, evidência indeterminada). A espera pelo Quality Gate e seu caráter bloqueante são avaliados separadamente. Um arquivo pode demonstrar configuração, um job pode demonstrar orquestração e a comprovação de execução efetiva exige evidência operacional adicional.

Para avaliar a evolução longitudinal da automação do pipeline, foi utilizada uma rubrica operacional que estabelece critérios de classificação a partir das evidências técnicas identificadas nos snapshots. Essa rubrica complementa a instanciação da taxonomia harmonizada de DevOps, sem substituir a avaliação das demais práticas e dimensões consideradas no estudo.

| Nível | Classificação | Critérios da rubrica |
|---:|---|---|
| 1 | Ausente/Tradicional | Pipeline versionado, sem confirmação de automações suficientes para níveis superiores. |
| 2 | Inicial/Ad hoc | Pipeline versionado e evidência positiva de restore, build, análise SonarQube ou espera pelo Quality Gate. |
| 3 | Parcial/Emergente | Pipeline versionado com restore, build e controle automatizado de qualidade, evidenciado por SonarQube ou pela espera pelo Quality Gate. |
| 4 | Avançado/Consolidado | Critérios do nível 3, mais testes automatizados, Quality Gate bloqueante, deploy, promoção e rollback automatizados. |

A rubrica atribui o maior nível confirmado. Se a existência de pipeline versionado não puder ser confirmada, o resultado é indeterminado. A classificação mede a automação observável no pipeline. A [instanciação da taxonomia DevOps](../taxonomy/instantiation/README.md) também considera evidências organizacionais e de processos.

A classificação registra `nivel`, `classificacao`, `motivo`, `lacunas`, `indeterminacoes` e `capacidades_adicionais`. As listas de lacunas e indeterminações descrevem os critérios de entrega avaliados. Gerenciamento de dependências, cache, regras do pipeline, contêineres e configuração do PostgreSQL são capacidades complementares.

## Extração e caracterização tecnológica

A análise lê as definições do GitLab CI e examina, conforme a versão, os comandos, jobs, estágios e regras do pipeline. Arquivos de projeto, Dockerfiles e configuração de serviços fornecem evidências complementares. Por exemplo, o projeto .NET fornece o framework de destino, enquanto a definição de build ajuda a identificar o SDK configurado. A imagem ou configuração do PostgreSQL indica uma versão declarada. Confirmar qual versão foi executada em produção exige evidência operacional.

O arquivo de configuração do Renovate permite identificar sua configuração. Um job explícito pode evidenciar orquestração pelo pipeline. A confirmação da execução efetiva depende de registros adicionais, como logs ou histórico de jobs. Na comparação longitudinal, uma primeira evidência positiva após um resultado indeterminado não demonstra quando a capacidade foi introduzida.

## Objetivos de reprodução

| Objetivo | Procedimento e critério de comparação |
|---|---|
| Resultados científicos | Executar novamente a análise determinística com os mesmos snapshots e regras. Comparar evidências tipadas, classificações e tabelas. Uma nova execução pode alterar contadores e metadados sem alterar os resultados científicos. |
| Relatório HTML | Usar o notebook disponibilizado com as saídas armazenadas como entrada do gerador. O notebook disponibilizado é uma derivação documental auditada da execução com snapshots anonimizados. |
| Comparação binária | Em condições controladas, comparar os bytes ou os SHA-256 dos artefatos completos. A igualdade observada entre as duas gerações do HTML não garante identidade em outros ambientes ou quando muda o documento de entrada. |

## Notebook de análise

Em um ambiente Jupyter local, a análise usa um kernel Python com `pandas` e `PyYAML`. Na validação local foram usados CPython 3.10.11 de 64 bits, pandas 2.3.3, PyYAML 6.0.4 e ipykernel 7.3.0. A automação experimental usou nbclient 0.11.0. Essas são versões observadas, sem definição de versões mínimas ou de uma matriz de compatibilidade. Prepare o ambiente antes de abrir o notebook e selecione o kernel correspondente.

### Entrada local

1. Obtenha uma cópia dos arquivos do repositório antes da análise. A obtenção e a disponibilização dos arquivos são etapas do pesquisador.
2. Na célula de configuração, mantenha `MECANISMO_ENTRADA = "local"`. Defina `PIPELINE_REPO_ROOT` no ambiente do kernel ou preencha `RAIZ_REPOSITORIO` na célula com o caminho absoluto da raiz da cópia que contém `pipeline/`.
3. Em um kernel novo, execute as células em ordem. A leitura percorre os quatro diretórios previstos e interrompe diante de raiz inválida, tipo de arquivo incompatível ou contagem local incorreta. Confira os manifestos por versão e preserve as saídas se for exportar o resultado.

### Entrada alternativa por upload manual no Colab

Na configuração do notebook de análise, selecione `MECANISMO_ENTRADA = "colab"`. Mantenha `pandas` e `PyYAML` disponíveis no ambiente. Ao chegar à leitura de cada versão, use o seletor de upload do Colab para fornecer exatamente os arquivos daquele snapshot, inclusive os iniciados por ponto. Confira nomes e contagens exibidos antes de seguir. O notebook lê os arquivos fornecidos pelo usuário, sem download automático do GitHub ou extração pela API do GitLab.

### Modo determinístico

Mantenha `MODO_ANALISE = "deterministico"`, o padrão. O notebook extrai as evidências, aplica a rubrica, executa os testes do instrumento e verifica a consistência longitudinal. Esse modo não faz chamadas à API de IA e registra explicitamente a não execução da interpretação nas quatro versões e no bloco longitudinal.

### Modo assistido por IA

A opção `MODO_ANALISE = "assistido_ia"` acrescenta interpretação qualitativa às evidências e à classificação determinística. Requer o SDK `openai` com suporte à API Responses e acesso autorizado ao serviço. Forneça `OPENAI_API_KEY` pelo ambiente do kernel ou, com a entrada Colab, pelos Secrets do Colab. Mantenha a credencial fora do código e das saídas. As células de interpretação usam `MODELO_IA` e `ESFORCO_RACIOCINIO` para cada versão e `MODELO_IA_LONGITUDINAL` e `ESFORCO_RACIOCINIO_LONGITUDINAL` no bloco longitudinal. Confira o acesso ao modelo configurado antes de usar o modo assistido.

## Notebook de geração do HTML

Use como entrada um notebook de análise com as saídas científicas armazenadas e os registros de IA correspondentes ao modo de análise. O gerador usa `nbformat`, `nbconvert`, `beautifulsoup4` e `tinycss2`. As versões verificadas foram 5.11.1, 7.17.2, 4.15.0 e 1.5.1, respectivamente. O gerador não precisa do SDK de IA para converter as saídas armazenadas.

1. Para entrada local, mantenha `MECANISMO_ENTRADA_HTML = "local"`. Informe o caminho absoluto do notebook em `PIPELINE_ANALYSIS_NOTEBOOK` e o caminho absoluto de um diretório de saída separado em `PIPELINE_HTML_OUTPUT_DIR`. Também é possível preencher `NOTEBOOK_ANALISE_LOCAL` e `DIRETORIO_SAIDA_HTML` na célula de configuração.
2. Como alternativa no Colab, selecione `MECANISMO_ENTRADA_HTML = "colab"` e faça o upload de um único arquivo `.ipynb` com as saídas. Sem diretório configurado, o gerador usa o diretório de trabalho do kernel.
3. Execute as sete células do gerador em ordem. O gerador valida a estrutura e localiza semanticamente as seções e saídas exigidas. Ele confere os resultados armazenados, valida a compatibilidade com o perfil autônomo e converte com `ExecutePreprocessor.enabled=False`. A conversão usa as saídas armazenadas sem executar as células da análise.
4. Confira a aprovação das verificações e dos testes do gerador. O arquivo produzido chama-se `pipeline-technical-analysis.html` e fica no diretório de saída. Em caso de incompatibilidade ou falha, examine o diagnóstico antes de considerar o relatório válido.

### Perfil autônomo

O perfil padrão usa um template derivado de `lab` e suprime seletivamente os carregadores automáticos de RequireJS, MathJax, Mermaid e ELK. O gerador verifica a entrada e o HTML convertido. Widgets, JavaScript executável, dependências AMD, matemática renderizável, diagramas Mermaid e recursos ativos ou representações incompatíveis podem interromper a geração. A inspeção distingue conteúdo executável de código exibido.

## Testes automatizados

| Verificação | Resultado documentado |
|---|---:|
| Testes armazenados do instrumento de análise | 38, sendo 16 da rubrica, 12 da estrutura dos prompts e 10 longitudinais |
| Controles da primeira integração do gerador | 53 aprovados, sendo 13 estruturais, 16 de saída e 24 de HTML |
| Testes da primeira integração do gerador | 20 aprovados |

Os testes do instrumento verificam a análise e suas regras. A evidência de testes automatizados da aplicação no pipeline é avaliada separadamente.

## Rastreabilidade

Os snapshots fornecem as entradas para o notebook de análise. Os pares nome–SHA-256 identificam os bytes lidos e permitem conferir a integridade das entradas. O notebook reaplica a rubrica às evidências armazenadas, confere os seis campos da classificação individual e apresenta cinco tabelas científicas: matriz longitudinal, caracterização tecnológica, classificação, evolução e detalhamento. A tabela auxiliar registra a consistência. A evolução compara níveis determinados e registra separadamente transições com resultados indeterminados. O gerador verifica essas saídas e sua representação no HTML. O notebook incorporado com saídas armazenadas é uma derivação documental auditada da execução determinística com os snapshots anonimizados, sem nova execução da análise nessa derivação.

## Limitações da validação

- A análise determinística e a geração do HTML foram verificadas localmente. A validação experimental não incluiu execução real no Colab nem no modo assistido por IA.
- As duas gerações produziram HTMLs idênticos byte a byte. A segunda foi interrompida após a geração e a validação, antes da etapa final do gerador. A igualdade do HTML não demonstra repetibilidade operacional integral.
- A inspeção estática não identificou os carregamentos automáticos suprimidos. A inspeção visual e a navegação efetiva permanecem pendentes. Funcionamento offline integral e isolamento de rede não foram demonstrados.
- A seleção de artefatos e a anonimização delimitam as evidências disponíveis. Configurações versionadas e resultados da rubrica não comprovam execução em produção nem a maturidade DevOps integral da organização.
