# Consumo de Energia Elétrica no Brasil (2004–2023)

> MVP de Análise de Dados e Boas Práticas avaliando o consumo de energia elétrica (MWh) e unidades consumidoras nas 27 Unidades da Federação (UFs) entre janeiro de 2004 e dezembro de 2023, testando hipóteses sobre distribuição regional (Norte/Nordeste vs. Sudeste) e sazonalidade no verão.

**Autor:** Diego Coutinho de Andrade  
**Matrícula:** 4052026001194  
**Data de entrega:** 12/11/2026  
**Notebook no Google Colab:** https://colab.research.google.com/drive/1kk--jqyyyltihQiX3QhJ_bPmirLvVglj?usp=sharing

---

## 1. Visão Geral do Projeto

O projeto investiga o comportamento do consumo de energia elétrica no Brasil ao longo de 20 anos (2004 a 2023) a partir de dados mensais por Unidade da Federação e categoria de consumo.

### Hipóteses investigadas
* **H1 (Regional):** A região Norte (por extensão territorial) ou a região Nordeste (por temperaturas elevadas) lideram o consumo de energia elétrica.
* **H2 (Sazonalidade):** O consumo de energia é expressivamente maior no verão (dezembro, janeiro e fevereiro) devido ao uso de refrigeração e ventilação.

> **Escopo e limites:** A base permite análise por estado (UF) e macro-região, mas não contém detalhamento por município, distrito ou bairro. O escopo deste MVP foca na análise descritiva geral, sem análise aprofundada segmentada por tipo de consumo nem modelagem preditiva.

---

## 2. Fonte e Estrutura dos Dados

* **Fonte:** [Base dos Dados — Consumo de Energia Elétrica no Brasil](https://basedosdados.org/dataset/3e31e540-81ba-4665-9e72-3f81c176adad?table=b955feef-1649-428b-ba46-bc891d2facc2) (última atualização na fonte em `2024-03-25`, dados obtidos em `12/11/2026`).
* **Arquivo bruto utilizado:** `consumo_energia_eletrica_uf.csv` (38.880 linhas e 6 colunas; dataset balanceado com 27 UFs × 12 meses × 20 anos × 6 tipos de registro = 6.480 registros por tipo de consumo).

### Dicionário das variáveis originais
| Variável | Tipo original | Unidade / Categorias | Observações |
| :--- | :--- | :--- | :--- |
| `ano` | `int64` | Ano (`2004`–`2023`) | Sem ausências |
| `mes` | `int64` | Mês (`1`–`12`) | Sem ausências |
| `sigla_uf` | `object` (`STRING`) | Sigla da UF (27 estados/DF) | Sem ausências |
| `tipo_consumo` | `object` (`STRING`) | `Total`, `Cativo`, `Residencial`, `Comercial`, `Industrial`, `Outros` | Sem ausências |
| `numero_consumidores` | `float64` (`INT64`) | Unidade consumidora | 12.960 `NaN` (correspondentes a `Total` e `Cativo`) |
| `consumo` | `int64` (`FLOAT64`) | MWh | Sem ausências |

---

## 3. Estrutura do Repositório

```text
├── consumo_energia_eletrica_uf.csv   # Base bruta original (2004-2023)
└── README.md                         # Documentação do projeto

## 4. Etapas Realizadas, Decisões e Estado Final dos Dados
Auditoria e decisões de pré-processamento
Remoção de Total e Cativo (D1): A auditoria de consumo mostrou que Total coincide com a soma das categorias (Residencial, Comercial, Industrial, Outros), evitando dupla contagem; já Cativo não distingue classes de consumo nem separa consumidores livres. Remover ambas as categorias eliminou os 12.960 valores NaN de numero_consumidores e reduziu o dataset de 38.880 para 25.920 linhas.

Otimização de tipos e engenharia de atributo (D2): Conversão de sigla_uf e tipo_consumo para category, compactação de ano (Int16), mes (Int8) e numero_consumidores (renomeada para registros, Int32), além da criação da coluna regiao (N, NE, CO, SE, S) via .map(). O uso de memória caiu de 1,8+ MB (df original) para 912,7 KB (df_limpo com 7 colunas).

Foco descritivo e não aplicação de OneHotEncoder (D3): Como o objetivo é análise exploratória e verificação de hipóteses sem treino de modelo supervisionado, OneHotEncoder não foi aplicado.

Visões produzidas e integridade
Base preparada (df_limpo): 25.920 registros, 7 colunas (ano, mes, sigla_uf, tipo_consumo, registros, consumo, regiao), sem valores nulos remanescentes (0 NaN).

Tabulações e gráficos: Estatísticas descritivas (.describe(), quantis, groupby(..., observed=True)), tabela anual de mediana para Verão (mes 12, 1, 2) vs. Fora do Verão, boxplot por região e série anual do percentil 90 (Q90).

5. Como Executar e Reproduzir
Abra o notebook pelo link do Google Colab: https://colab.research.google.com/drive/1kk--jqyyyltihQiX3QhJ_bPmirLvVglj?usp=sharing

O notebook carrega o dataset diretamente da URL bruta no GitHub (https://raw.githubusercontent.com/DomDigon/mvp-energia-dados/refs/heads/main/consumo_energia_eletrica_uf.csv).

Execute as células em ordem sequencial (Ambiente de execução > Executar tudo).

Ambiente registrado na execução: Python 3.13.18, pandas 2.2.3, numpy 2.4.6, matplotlib 3.10.0, seaborn 0.13.2, scikit-learn 1.6.1.

6. Principais Resultados, Limitações e Próximos Passos
H1 não se sustenta: A região Sudeste apresenta maior consumo de energia elétrica, enquanto o Norte figura entre os menores patamares no recorte regional analisado.

H2 não se sustenta no agregado geral: Comparando Verão (meses 12, 1 e 2) contra Fora do Verão, não há aumento expressivo generalizado no total consolidado (média geral próxima de ~340,9 mil MWh no verão vs. ~338,6 mil MWh fora do verão; mediana anual variando conforme o ano).

Limitações: Ausência de granularidade municipal, ausência de análise isolada por tipo_consumo (ex.: comportamento residencial vs. férias coletivas na indústria) e não aplicação de codificação categórica para modelagem.

Próximos passos: aprofundar comparações por tipo_consumo e por UF ao longo do tempo, e avaliar séries temporais ou modelos preditivos de tendência caso surjam novas hipóteses.

7. Referências e Declaração de IA
Fonte de dados: Base dos Dados — Consumo de Energia Elétrica no Brasil (2004-01 a 2023-12).

Uso de IA: O Gemini foi utilizado como assistente para revisão, explicação de conceitos/erros em Python/pandas e sugestões de organização e melhoria do texto.
