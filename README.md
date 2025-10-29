# Desafio de Dados do Brasil

## 📋 Descrição do Projeto

Este projeto realiza uma análise integrada de dados municipais brasileiros, explorando a relação entre qualidade da educação (IDEB), saneamento básico e renda per capita. O objetivo é identificar correlações e padrões que possam informar políticas públicas e estratégias de desenvolvimento regional.

## 📊 Bases de Dados Utilizadas

### 1. **IDEB (Índice de Desenvolvimento da Educação Básica)**
- **Arquivo**: `ideb_territorios-31-2021-AI (3).xlsx`
- **Fonte**: INEP
- **Descrição**: Dados sobre o desempenho educacional dos municípios
- **Variáveis de interesse**: IDEB, ano, ID do município

### 2. **Renda Média Domiciliar Per Capita - 2010**
- **Arquivo**: `ibge_censo_cnv_rendamg203613187_60_133_29.csv`
- **Fonte**: IBGE (Censo 2010)
- **Descrição**: Renda média domiciliar per capita dos municípios de Minas Gerais em 2010
- **Variáveis de interesse**: ID do município, renda per capita

### 3. **Renda Média Domiciliar Per Capita - 2000**
- **Arquivo**: `ibge_censo_cnv_rendamg204155187_60_133_29.csv`
- **Fonte**: IBGE (Censo 2000)
- **Descrição**: Renda média domiciliar per capita dos municípios de Minas Gerais em 2000
- **Variáveis de interesse**: ID do município, renda per capita

### 4. **Atlas de Esgotos**
- **Arquivo**: `br_ana_atlas_esgotos_municipio.csv`
- **Fonte**: Agência Nacional de Águas e Saneamento (ANA)
- **Descrição**: Dados sobre coleta e tratamento de esgoto sanitário
- **Variáveis de interesse**: ID do município, índice de população sem esgoto

### 5. **PIB dos Municípios**
- **Arquivo**: `PIB dos Municípios - base de dados 2010-2021.xlsx`
- **Fonte**: IBGE
- **Descrição**: Produto Interno Bruto dos municípios brasileiros
- **Observação**: Utilizado apenas para garantir amplitude de cobertura, não incluído na análise final

## 🔄 Processamento dos Dados

### 1. Padronização dos IDs dos Municípios
Todos os IDs foram padronizados para 6 dígitos (padrão IBGE):
- **IDEB**: Removido último dígito (de 7 para 6 dígitos)
- **Atlas de Esgotos**: Removido último dígito (de 7 para 6 dígitos)
- **PIB**: Removido último dígito (de 7 para 6 dígitos)
- **Renda**: Extraído ID de 6 dígitos do nome concatenado

### 2. Consolidação do IDEB
Como a base IDEB possui múltiplos anos para o mesmo município, foi calculada a **média do IDEB** por município, evitando duplicação de registros.

### 3. Estruturação de Renda
As bases de renda foram estruturadas separando o ID do município do nome, mantendo informações de 2000 e 2010 como variáveis distintas.

### 4. Criação de Variáveis Derivadas

#### Salários Mínimos de Referência
- **2000**: R$ 151,00
- **2010**: R$ 510,00

#### Índices de Renda em Salários Mínimos
- `indice_renda_per_capita_2000`: Renda per capita 2000 / 151
- `indice_renda_per_capita_2010`: Renda per capita 2010 / 510

## 📈 Análises Realizadas

### 1. Classificação por Qualidade do Ensino

Municípios foram classificados em:
- **Alta Qualidade**: IDEB ≥ 6.0
- **Baixa Qualidade**: IDEB < 6.0

**Visualização**: Histograma mostrando a distribuição dos municípios entre as duas categorias.

### 2. Distribuição do Índice de Esgoto

**Visualização**: Boxplot da distribuição do índice de população sem coleta e tratamento de esgoto, revelando quartis, mediana e outliers.

### 3. Análise de Correlação: IDEB vs Índice de Esgoto

**Método**: Correlação de Pearson
- Cálculo do coeficiente de correlação
- Teste de significância estatística (p-value)
- Visualização através de gráfico de dispersão com linha de tendência

### 4. Análise de Correlação Múltipla

Análise de correlação entre três variáveis:
- IDEB
- Índice de Saneamento Básico (esgoto)
- Renda Per Capita de 2010

**Visualizações**:
- Matriz de correlação com heatmap
- Gráficos de dispersão pareados com linhas de tendência

## 📁 Estrutura de Arquivos

```
desafio_dados_brasil/
├── Data/                          # Dados brutos
│   ├── ideb_territorios-31-2021-AI (3).xlsx
│   ├── ibge_censo_cnv_rendamg203613187_60_133_29.csv
│   ├── ibge_censo_cnv_rendamg204155187_60_133_29.csv
│   ├── br_ana_atlas_esgotos_municipio.csv
│   └── PIB dos Municípios - base de dados 2010-2021.xlsx
├── Notebook/
│   └── investigar_dados.ipynb    # Notebook principal com todas as análises
├── Resultados/
│   ├── bases_tratadas/           # Bases processadas e unificadas
│   └── graficos/                 # Gráficos salvos
├── requirements.txt              # Dependências do projeto
└── README.md                     # Este arquivo
```

## 🛠️ Tecnologias Utilizadas

- **Python 3.x**
- **Pandas**: Manipulação e análise de dados
- **NumPy**: Operações numéricas
- **Matplotlib**: Visualizações básicas
- **Seaborn**: Visualizações estatísticas avançadas
- **SciPy**: Análises estatísticas


## 🚀 Como Usar

1. Abrir o notebook `Notebook/investigar_dados.ipynb` no Jupyter
2. Executar as células na ordem para:
   - Carregar os dados
   - Processar e unificar as bases
   - Gerar análises estatísticas
   - Visualizar resultados

## 📊 Principais Resultados

### Base Unificada Final

A base unificada contém as seguintes colunas:
- `id_municipio`: ID do município (6 dígitos)
- `ideb`: Índice de Desenvolvimento da Educação Básica (média)
- `renda_per_capita_2010`: Renda per capita em 2010 (R$)
- `renda_per_capita_2000`: Renda per capita em 2000 (R$)
- `indice_sem_esgoto`: Índice de população sem esgoto
- `salario_minimo_2000`: Salário mínimo em 2000 (R$ 151)
- `salario_minimo_2010`: Salário mínimo em 2010 (R$ 510)
- `indice_renda_per_capita_2010`: Renda em salários mínimos de 2010
- `indice_renda_per_capita_2000`: Renda em salários mínimos de 2000
- `qualidade_ensino`: Classificação (Alta/Baixa Qualidade)

