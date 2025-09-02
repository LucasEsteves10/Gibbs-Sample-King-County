# Seleção Bayesiana de Variáveis para Precificação de Imóveis

## 🚀 Visão Geral do Projeto

Este projeto aplica um modelo de **Regressão Linear Bayesiana** para identificar os fatores mais relevantes na precificação de imóveis em King County, WA (EUA). O diferencial deste trabalho é a combinação de uma metodologia robusta de **seleção de variáveis** com a **implementação de um amostrador de Gibbs (Gibbs Sampler) do zero em R**, utilizado para estimar a distribuição a posteriori dos parâmetros do modelo final.

A análise parte de um conjunto amplo de preditores e culmina em um modelo parcimonioso e de alta performance, que foi rigorosamente validado através de validação cruzada.

**Fonte dos Dados:** [House Sales in King County, USA (Kaggle)](https://www.kaggle.com/datasets/harlfoxem/housesalesprediction)

## 🎯 Objetivos

* **Realizar a seleção de variáveis** para identificar o subconjunto de preditores com maior poder explicativo e relevância estatística.
* **Implementar um algoritmo MCMC (Gibbs Sampling)** diretamente em R para estimar os parâmetros do modelo de regressão selecionado.
* **Obter as distribuições a posteriori** completas para cada coeficiente ($\beta_j$) e para a variância dos erros ($\sigma^2$).
* **Analisar a convergência** das cadeias de Markov para validar os resultados da simulação.
* **Validar a performance preditiva** do modelo final utilizando uma abordagem de validação cruzada k-fold.

## 🛠️ Metodologia

### 1. Modelagem Inicial e Seleção de Variáveis
O ponto de partida foi um modelo linear abrangente, incluindo diversas características dos imóveis. A partir dele, foi conduzido um processo de seleção de variáveis. Embora o código implemente o Gibbs Sampling para um modelo final, a escolha dessas variáveis foi guiada por uma análise prévia (evidenciada no código R inicial com `lm()`), buscando um equilíbrio entre poder explicativo e simplicidade do modelo, um princípio fundamental na modelagem bayesiana.

As variáveis preditoras selecionadas para o modelo final foram:
* **bathrooms**: Número de banheiros
* **log(sqft_living)**: Logaritmo da área útil
* **view**: Nível de qualidade da vista
* **condition**: Condição geral do imóvel
* **grade**: Qualidade da construção e design
* **waterfront**: Indicador de imóvel à beira da água
* **lat**: Latitude (proxy para localização)

### 2. Modelo Estatístico Bayesiano
O logaritmo do preço do imóvel ($y_i$) foi modelado pela regressão com as variáveis selecionadas, conforme a equação abaixo:

![Fórmula do Modelo Estatístico](https://latex.codecogs.com/png.latex?%5Cdpi%7B150%7D%20\log(\text{price}_i)%20=%20y_i%20\sim%20\mathcal{N}(\mathbf{x}_i^T\boldsymbol{\beta},%20\sigma^2))

### 3. Priors (Distribuições a Priori)
Para a estimação, foram utilizadas as seguintes distribuições a priori não informativas ou semi-conjugadas:
* **Coeficientes $\boldsymbol{\beta}$**: Uma distribuição Normal multivariada com média 0 e baixa precisão.
* **Variância $\sigma^2$**: Uma distribuição Gama Inversa.

### 4. Estimação via Gibbs Sampling (Implementado em R)
A distribuição a posteriori conjunta foi amostrada utilizando um **Amostrador de Gibbs implementado manualmente em R**. O algoritmo itera amostrando de forma sucessiva das distribuições condicionais completas de cada parâmetro, uma demonstração de profundo entendimento dos métodos MCMC.

### 5. Validação do Modelo
A capacidade preditiva foi avaliada através de **validação cruzada com 5 folds (k-fold)**, calculando-se o RMSE (Root Mean Squared Error) para testar a performance do modelo em dados não vistos.

## 🛠️ Ferramentas e Bibliotecas

* **Linguagem:** R
* **Bibliotecas Principais:**
    * `mvtnorm`: Para gerar amostras da distribuição Normal Multivariada.
    * `coda`: Análise de convergência e sumarização dos resultados MCMC.
    * `dplyr`: Manipulação de dados.
    * `ggplot2`: Visualização de dados.

## 📈 Resultados e Conclusões

O modelo final apresentou excelente ajuste e convergência. As médias das distribuições a posteriori foram usadas para interpretar o impacto de cada variável. Os coeficientes foram transformados para refletir o **impacto percentual médio no preço do imóvel**.

* **Frente para a água (`waterfront`):** Um imóvel com frente para a água é, em média, **53.7%** mais caro.
* **Qualidade da construção (`grade`):** Cada ponto adicional na escala de qualidade está associado a um aumento médio de **18.5%** no preço.
* **Condição (`condition`):** Cada ponto a mais na avaliação da condição do imóvel aumenta seu preço em média em **9.4%**.
* **Área construída (`log(sqft_living)`):** Um aumento de 1% na área útil corresponde a um aumento médio de **0.40%** no preço.
* **Banheiros (`bathrooms`):** Cada banheiro adicional está associado a um aumento médio de **2.02%** no preço.

### Visualização Chave: Distribuições a Posteriori
O gráfico abaixo exibe as densidades a posteriori para os coeficientes do modelo final. A forma das distribuições representa nosso conhecimento atualizado sobre o efeito de cada variável.

![Distribuições a Posteriori dos Coeficientes](images/distribuicao_posteriori.png)

## 🚀 Como Executar o Projeto

1.  Clone este repositório.
2.  Abra o arquivo `PROJETO GIBBS.Rmd` no RStudio.
3.  Certifique-se de que o arquivo de dados `kc_house_data.csv` esteja na subpasta `data/`.
4.  Instale as bibliotecas R necessárias, listadas no início do script.
5.  Execute os blocos de código (*chunks*) para replicar a análise completa.
