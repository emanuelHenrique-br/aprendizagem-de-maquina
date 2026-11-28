# Aprendizagem de máquina: dois estudos aplicados

Projetos acadêmicos em Python, com dados remotos, explicações em português e resultados salvos nos próprios notebooks. O foco está em construir avaliações reproduzíveis e interpretar os limites dos modelos.

## Executar agora no Google Colab

**Preços de imóveis:** [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/emanuelHenrique-br/aprendizagem-de-maquina/blob/main/previsao_precos_imoveis.ipynb)

**Violência de gênero em SP:** [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/emanuelHenrique-br/aprendizagem-de-maquina/blob/main/violencia_genero_sp.ipynb)

Clique em um botão acima e use **Ambiente de execução → Executar tudo**. As bases são carregadas automaticamente pelos links. Para editar e guardar alterações, salve uma cópia no seu Drive.

## Projetos

| Notebook | Pergunta | Avaliação |
| --- | --- | --- |
| [Preços de imóveis](previsao_precos_imoveis.ipynb) | Um modelo com características do imóvel e bairro supera a previsão pela média? | Teste aleatório reservado de 20%; escolha de modelo, grau e tratamento de extremos por validação cruzada no treino. |
| [Violência de gênero em SP](violencia_genero_sp.ipynb) | É possível prever os BOs do próximo mês por região melhor do que repetir o mês anterior? | Validação mensal com origem móvel antes de 2026; teste de janeiro a abril/2026. |

### Preços de imóveis

- Imputação, codificação de bairros, tratamento opcional de extremos e escala dentro do pipeline de validação.
- Comparação entre regressão linear e Lasso com expansão polinomial de graus 1 a 3.
- Diagnóstico IQR no treino; opção de limitar atributos numéricos, sem remover imóveis do teste.
- Baseline, MAE, RMSE, R², resíduos e erro nos preços extremos.

### Violência de gênero em São Paulo

- Junção com municípios e regiões do IBGE com validação de cardinalidade.
- Diagnóstico de ausências, conflitos na chave provisória de BO e cobertura mensal.
- Contagem mensal de BOs, lag de um mês e média móvel dos três meses anteriores.
- Comparação entre baseline, regressão linear e Random Forest; erros por região e validação temporal.
- Picos sinalizados por IQR do treino são preservados: podem representar aumentos reais.

## Resultados da execução salva

| Experimento | Modelo | MAE | RMSE |
| --- | --- | ---: | ---: |
| Imóveis — baseline | Média do treino | USD 62.575,93 | USD 87.619,03 |
| Imóveis — escolhido por CV | Lasso, grau 3, alpha 10, limite IQR 1,5 | USD 19.196,34 | USD 30.070,55 |
| BOs — baseline | Último mês | 157,07 BOs | 289,22 BOs |
| BOs — comparação | Regressão Linear | 101,14 BOs | 216,28 BOs |
| BOs — comparação | Random Forest | 146,75 BOs | 290,58 BOs |

A regressão linear foi melhor no teste temporal final, mas o baseline teve o menor MAE médio na validação histórica anterior ao teste. Portanto, esse resultado não demonstra superioridade consistente de um modelo. No estudo de imóveis, o erro é maior nos preços extremos; os notebooks mostram essa segmentação.

Os dois notebooks foram executados em sequência no ambiente local, com saídas e figuras salvas, e validados no formato Jupyter. Não houve execução em runtime novo do Colab. Os links das bases foram acessados durante a verificação.

## Como executar

**Google Colab:** clique em um dos botões acima e use **Ambiente de execução → Executar tudo**. A célula inicial instala as dependências. Não é necessário baixar manualmente as bases. A execução depende de internet e da disponibilidade dos links públicos.

**Localmente:** use Python 3.13 e, preferencialmente, um ambiente virtual:

```bash
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
# Linux/macOS: source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pip install jupyterlab
jupyter lab
```

Abra um notebook e execute as células na ordem. `requirements.txt` registra as versões do ambiente local usado na verificação; a instalação simplificada dos notebooks não fixa versões. Os resultados podem variar com versões de bibliotecas ou alterações nas fontes.

## Dados e procedência

| Fonte | Uso |
| --- | --- |
| [CSV de imóveis hospedado pelo grupo](https://raw.githubusercontent.com/almemanuel/ml-01-26-project/refs/heads/main/train.csv) | Atributos dos imóveis e `SalePrice` em dólares. |
| [Divisão Territorial Brasileira — IBGE](https://www.ibge.gov.br/geociencias/organizacao-do-territorio/divisao-regional/23701-divisao-territorial-brasileira.html) | Municípios e regiões de São Paulo; o notebook lê a cópia XLS indicada no código. |
| [SSP-SP: violência contra a mulher](https://www.ssp.sp.gov.br/estatistica/violencia-contra-a-mulher) | Origem declarada dos registros; o notebook lê o CSV preparado pelo grupo via Drive. |

Os dados não estão incorporados neste repositório. Os endereços de download estão nos notebooks. O trabalho temporal imprime hashes SHA256 para identificar os arquivos baixados. A hospedagem pelo grupo não substitui a atribuição e os termos de uso das fontes originais. Não se atribui licença nova às bases de terceiros.

## Limites de interpretação

O estudo de imóveis usa uma divisão aleatória de uma base histórica e não demonstra generalização para outras cidades ou períodos. Outlier não é sinônimo de dado incorreto; a opção de limitar atributos é avaliada dentro do treino.

No estudo temporal, a chave `id_delegacia + id` foi adotada pelo grupo e ainda depende de confirmação na documentação original. Conflitos e exclusões são quantificados. O preenchimento de meses sem registro com zero supõe cobertura da coleta. O corte em abril/2026 evita incluir maio, que tem somente um registro na versão recebida, mas não certifica completude dos meses anteriores. O arquivo bruto e o processo original de extração não foram auditados neste repositório.

A previsão temporal é de **um mês à frente**, usando observações anteriores disponíveis antes de cada previsão. Não representa previsão antecipada de seis meses. Os resultados descrevem registros administrativos, sem estimar prevalência real, risco individual ou causalidade. Não há sistema de alertas validado nem avaliação de falsos alarmes.

## Outros projetos do portfólio

- [Doceria Divina](https://github.com/emanuelHenrique-br/LojaDocesFullStack): interface, API de pedidos e PostgreSQL.
- [Consulta de produtos](https://github.com/emanuelHenrique-br/desafioProdutos): Node.js, MySQL e testes.
- [Two Sum com TDD](https://github.com/emanuelHenrique-br/Two-Sum): ciclo Red, Green e Refactor em C.
- [Fundamentos de computação](https://github.com/emanuelHenrique-br/projetos): estruturas de dados, Java e busca clássica em IA.

## Créditos dos trabalhos

O trabalho de violência de gênero foi desenvolvido coletivamente. Créditos explicitados no material original: **Emanuel Almeida — engenharia de dados; Pedro — métricas e testes**, com participação dos demais integrantes do grupo. As revisões de organização e avaliação preservam essa autoria coletiva.

## Organização

Os dois notebooks e este README são os arquivos de apresentação. Backups locais (`originais/`) e evidências temporárias de revisão (`.codex-review/`) são ignorados pelo Git.
