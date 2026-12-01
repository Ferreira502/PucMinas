# Lista 08 — Deep Learning (CNN) e Agrupamento (K-Means, DBSCAN e SOM)

**Disciplina:** Inteligência Artificial — PUC Minas  
**Professora:** Cristiane Neri Nobre  
**Aluno:** Gabriel Ferreira Pereira  
**Notebooks:** [Lista08_Q1_CNN_Homer_vs_Bart.ipynb](Lista08_Q1_CNN_Homer_vs_Bart.ipynb) | [Lista08_Q2_Agrupamento_Iris.ipynb](Lista08_Q2_Agrupamento_Iris.ipynb)

---

## Questão 01 — Classificação de Imagens com CNN (Homer vs. Bart)

### 1.1 Preparação dos Dados
- **Base de dados:** *Images of Simpsons* (`aasousa/images-simpsons`, Kaggle), baixada integralmente para a pasta local `dataset_homer_bart/` com **269 imagens** no formato `.bmp` (**160 Bart** e **109 Homer**).
- **Divisão estratificada:** 80% treino (172 treino interno + 43 validação interna) e 20% teste isolado (**54 imagens**), com `random_state=42` e balanceamento de perda via `class_weight`.
- **Pré-processamento:** conversão para RGB (com composição em fundo branco quando há canal alfa), redimensionamento para **150×150 pixels** e normalização dos pixels para o intervalo $[0, 1]$.
- **Data Augmentation (somente no treino):** inversão horizontal (`RandomFlip`), rotação aleatória ($\pm 12\%$), zoom ($\pm 15\%$) e translação ($\pm 8\%$).

![Amostras da base](figuras_q1/01_amostras_dataset.png)
![Data Augmentation](figuras_q1/02_data_augmentation.png)

### 1.2 Arquiteturas CNN, Flatten vs. GAP e Hiperparâmetros

| Arquitetura | Parâmetros | Épocas | Val Acc (%) | Teste Acc (%) | Precisão (%) | Recall (%) | F1-Score (%) | ROC-AUC |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| CNN 1: Baseline (1 bloco + Flatten) | 11,521,025 | 22 | 83.72 | 79.63 | 76.19 | 72.73 | 74.42 | 0.8878 |
| CNN 2: 3 blocos + Flatten | 2,747,585 | 17 | 88.37 | 85.19 | 79.17 | 86.36 | 82.61 | 0.9006 |
| CNN 3: 3 blocos + GAP | 98,081 | 13 | 65.12 | 57.41 | 33.33 | 4.55 | 8.00 | 0.4276 |
| CNN 4: Compacta (2 blocos + GAP) | 5,265 | 35 | 83.72 | 62.96 | 53.33 | 72.73 | 61.54 | 0.7116 |

**Análise Flatten vs. Global Average Pooling (GAP) e modelos mais simples:**
- A **CNN 2 (3 blocos Conv2D + MaxPooling2D + Flatten + Dropout 0,4)** obteve o melhor desempenho geral (**85,19% de acurácia**, **82,61% de F1-Score** e **0,9006 de ROC-AUC**), reduzindo os parâmetros em 76% em relação à CNN 1 Baseline (2,75M vs. 11,52M) enquanto aprofundava a extração hierárquica de características.
- A substituição de `Flatten` por **GAP** reduziu drasticamente o número de parâmetros (de 2,75M para **98.081** na CNN 3 e apenas **5.265** na CNN 4 Compacta). Contudo, com apenas 172 imagens no treino interno e `BatchNormalization` sob lotes pequenos (batch=16), a CNN 3 apresentou subajuste sob *EarlyStopping*, enquanto a **CNN 4 Compacta (2 blocos + GAP)** generalizou melhor que a CNN 3 (62,96% de acurácia e 83,72% na validação). Como `Flatten` preserva a disposição espacial absoluta (ex.: camisa branca/calça azul de Homer vs. camisa laranja/bermuda azul e cabelo espetado de Bart), modelos com `Flatten` e regularização por `Dropout` foram superiores nesta base enxuta.

**Experimento de Hiperparâmetros (Taxa de Aprendizado e Capacidade na CNN 3 GAP):**

| Configuração | Parâmetros | Épocas | Val Acc (%) | Teste Acc (%) | Precisão (%) | Recall (%) | F1-Score (%) | ROC-AUC |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| GAP | lr=1e-2, Dense=32 | 98,081 | 9 | 60.47 | 42.59 | 41.51 | 100.00 | 58.67 | 0.6790 |
| GAP | lr=1e-3, Dense=32 | 98,081 | 12 | 67.44 | 59.26 | 50.00 | 4.55 | 8.33 | 0.4943 |
| GAP | lr=3e-4, Dense=32 | 98,081 | 9 | 69.77 | 59.26 | 0.00 | 0.00 | 0.00 | 0.4645 |
| GAP | lr=1e-3, Dense=64, Drop=0.4 | 102,241 | 10 | 65.12 | 59.26 | 0.00 | 0.00 | 0.00 | 0.4418 |

![Curvas de Treinamento](figuras_q1/03_curvas_treinamento_arquiteturas.png)
![Curvas de Hiperparâmetros](figuras_q1/04_hiperparametros_curvas.png)

### 1.3 Avaliação no Teste e Inferência em Imagens Novas
- **Modelo selecionado (maior acurácia de validação):** `CNN 2: 3 blocos + Flatten`.
- **Matriz de confusão no teste (54 imagens):** Bart corretamente classificado = 27/32; Homer corretamente classificado = 19/22.

![Avaliação no Teste](figuras_q1/05_avaliacao_teste_matriz_comparacao.png)

**Teste com 4 imagens novas (externas ao Kaggle, salvas em `imagens_novas/`):**

| Arquivo | Classe Real | Classe Prevista | Prob. Homer (sigmoid) | Confiança (%) | Acertou |
|---|---|---|---:|---:|---|
| `bart_novo_1.png` | Bart | Homer | 0.6947 | 69.47% | Não |
| `bart_novo_2.png` | Bart | Bart | 0.0140 | 98.60% | Sim |
| `homer_novo_1.png` | Homer | Homer | 0.9487 | 94.87% | Sim |
| `homer_novo_2.png` | Homer | Homer | 0.9178 | 91.78% | Sim |

O modelo acertou **3 de 4 imagens externas (75%)**, inclusive dois quadros reais de episódios com fundo complexo (`bart_novo_2.png` com 98,6% e `homer_novo_2.png` com 91,8%), além da ilustração oficial de Homer (`homer_novo_1.png`, 94,9%). O único erro ocorreu em `bart_novo_1.png` (confiança moderada de 69,5%), em que o fundo branco extenso combinado aos tons azuis do short e tênis confundiu o classificador com o padrão camisa branca + calça azul de Homer.

![Teste Imagens Novas](figuras_q1/06_teste_imagens_novas.png)

**Código da Questão 01:** [Lista08_Q1_CNN_Homer_vs_Bart.ipynb](Lista08_Q1_CNN_Homer_vs_Bart.ipynb)

---

## Questão 02 — Agrupamento na Base de Dados Iris

### 2.1 Pré-processamento: Outliers e Métodos de Normalização
- **Outliers:** Pelo critério IQR, apenas `sepal width (cm)` apresentou **4 outliers** (índices `[15, 32, 33, 60]`), e pelo critério $|z|>3$ apenas o índice 15 (4,4 cm). Como são variações botânicas legítimas e a sua remoção reduziu a acurácia mapeada e o ARI, mantivemos os 150 registros.
- **Normalização:** Comparamos dados brutos, `StandardScaler`, `MinMaxScaler` e `RobustScaler`:

| Normalização | WCSS | Silhouette | Davies-Bouldin | Calinski-Harabasz | ARI | Acurácia Mapeada (%) | Erros |
|---|---:|---:|---:|---:|---:|---:|---:|
| Sem normalização | 78.851 | 0.5528 | 0.6620 | 561.63 | 0.7302 | 89.33% | 16 |
| StandardScaler (Z-score) | 139.820 | 0.4599 | 0.8336 | 241.90 | 0.6201 | 83.33% | 25 |
| MinMaxScaler [0, 1] | 6.982 | 0.5048 | 0.7603 | 359.85 | 0.7163 | 88.67% | 17 |
| RobustScaler (Mediana/IQR) | 73.184 | 0.4436 | 0.8306 | 177.64 | 0.5803 | 81.33% | 28 |
| StandardScaler (sem 4 outliers) | 134.346 | 0.4670 | 0.8311 | 239.31 | 0.5853 | 81.51% | 27 |
| MinMaxScaler (sem 4 outliers) | 7.989 | 0.4772 | 0.8122 | 306.69 | 0.6619 | 86.30% | 20 |

Entre os métodos de normalização, **`MinMaxScaler [0, 1]`** alcançou o melhor equilíbrio (`Silhouette = 0,5048`, `ARI = 0,7163`, `88,67%` de acurácia mapeada), pois evita que `sepal width` (menos discriminativa) ganhe peso excessivo como ocorre no `StandardScaler` (`83,33%`).

![Outliers Boxplot](figuras_q2/01_outliers_boxplot.png)
![Comparação Normalização](figuras_q2/02_comparacao_normalizacao.png)

### 2.2 Qualidade dos Agrupamentos e Equações Matemáticas
- **Método do Cotovelo (WCSS):** $\text{WCSS}(k) = \sum_{j=1}^{k} \sum_{x_i \in C_j} \|x_i - \mu_j\|_2^2$.
- **Coeficiente de Silhueta:** $s(i) = \frac{b(i) - a(i)}{\max\{a(i), b(i)\}} \in [-1, 1]$, sendo $a(i)$ a distância média intra-cluster e $b(i)$ a menor distância média a outro cluster.
- **Métricas extras implementadas:** **Davies-Bouldin (DBI)** $= \frac{1}{k}\sum_{i=1}^k \max_{j \neq i}\frac{S_i+S_j}{M_{ij}}$ (menor é melhor) e **Calinski-Harabasz (CH)** $= \frac{\text{Tr}(B_k)/(k-1)}{\text{Tr}(W_k)/(n-k)}$ (maior é melhor).

| k | WCSS | Silhouette | Davies-Bouldin | Calinski-Harabasz |
|---:|---:|---:|---:|---:|
| 2 | 12.1278 | 0.6300 | 0.4862 | 354.37 |
| 3 | 6.9822 | 0.5048 | 0.7603 | 359.85 |
| 4 | 5.5169 | 0.4451 | 0.9004 | 314.47 |
| 5 | 4.5809 | 0.3526 | 0.9570 | 289.51 |
| 6 | 3.9753 | 0.3500 | 0.9689 | 269.44 |
| 7 | 3.4736 | 0.3380 | 1.0154 | 258.62 |
| 8 | 3.1435 | 0.3304 | 1.0406 | 245.37 |
| 9 | 2.8140 | 0.3191 | 1.0253 | 240.21 |
| 10 | 2.5362 | 0.3390 | 0.9245 | 236.93 |

Enquanto $k=2$ maximiza a Silhueta (`0,6300`) por separar *setosa* das demais, o **cotovelo da curva WCSS** e o **pico do Índice de Calinski-Harabasz (`359,85`)** confirmam **$k=3$** como partição ideal.

![Métricas por k](figuras_q2/03_metricas_por_k.png)
![Silhouette detalhado](figuras_q2/04_silhouette_detalhado.png)

### 2.3 Hiperparâmetros: Inicialização de Centróides e Métricas de Distância
- **`k-means++` vs. `random`:** Com `n_init=1`, `k-means++` apresentou WCSS médio muito mais estável (`7,0384 ± 0,0688`) do que `random` (`7,4154 ± 1,1607`) e convergiu em menos iterações. Com `n_init=20`, ambos convergiram consistentemente para `WCSS = 6,9822` (`std = 0`).
- **Métricas de distância:**

| Métrica de Distância | Silhouette (própria) | Silhouette (Euclidiana) | DBI | CH | ARI | Acurácia (%) | Erros |
|---|---:|---:|---:|---:|---:|---:|---:|
| Euclidiana (L2) | 0.5048 | 0.5048 | 0.7603 | 359.85 | 0.7163 | 88.67% | 17 |
| Manhattan (L1 / K-Medians) | 0.5320 | 0.5024 | 0.7636 | 357.21 | 0.7437 | 90.00% | 15 |
| Cosseno (Spherical) | 0.5938 | 0.3245 | 2.0297 | 196.80 | 0.5113 | 72.67% | 41 |

A distância **Manhattan ($L_1$ / K-Medians)** atingiu **90,0% de acurácia mapeada (15 erros)** e `ARI = 0,7437`, superando ligeiramente a Euclidiana (88,67%, 17 erros), enquanto a distância **Cosseno** caiu para 72,67% por ignorar a magnitude absoluta dos atributos (crucial para separar *versicolor* de *virginica*).

### 2.4 Comparação entre K-Means, DBSCAN e SOM

| Algoritmo | Grupos | Ruído | Silhouette | DBI | CH | ARI | NMI | Acurácia (%) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| K-Means (k=3) | 3 | 0 | 0.5048 | 0.7603 | 359.85 | 0.7163 | 0.7419 | 88.67% |
| DBSCAN (eps=0.18, ms=5) | 2 | 5 | 0.6432 | 0.4701 | 379.01 | 0.5503 | 0.6858 | — |
| SOM (grade 1x3) | 3 | 0 | 0.5048 | 0.7603 | 359.85 | 0.7163 | 0.7419 | 88.67% |

- O **DBSCAN** (`eps=0,18`, `min_samples=5`) encontrou **2 grupos** (+ 5 pontos de ruído), unindo *versicolor* e *virginica* em um único componente de densidade contínua — portanto **não** encontrou a mesma quantidade de grupos que o K-Means.
- O **SOM** (grade `1×3`) encontrou **3 grupos** equivalentes aos do K-Means (`Silhouette = 0,5048`, `ARI = 0,7163`, `88,67%`), e a U-Matrix `6×6` evidencia claramente a fronteira densa entre *setosa* e as demais espécies, bem como a transição suave entre *versicolor* e *virginica*.

![Comparação Algoritmos](figuras_q2/05_comparacao_algoritmos.png)

### 2.5 Análise Visual das Instâncias Agrupadas Incorretamente pelo K-Means
- O K-Means (com `MinMaxScaler`, $k=3$) classificou corretamente **133 de 150 instâncias (88.67%)**, cometendo **17 erros**:
  - **Setosa:** 50/50 corretas (**0 erros**), pois é linearmente separável.
  - **Versicolor:** 47/50 corretas (**3 erros** atribuídos a *virginica*: índices 50, 52, 77).
  - **Virginica:** 36/50 corretas (**14 erros** atribuídos a *versicolor*: índices 101, 106, 113, 119, 121, 123, 126, 127, 133, 134, 138, 142, 146, 149).
- Todos os erros situam-se exatamente na região de sobreposição geométrica entre *versicolor* e *virginica* (pétalas de comprimento ~4,5–5,1 cm e largura ~1,5–1,9 cm), onde fronteiras esféricas de Voronoi do K-Means não conseguem separar perfeitamente as duas distribuições.

![Erros K-Means Visual](figuras_q2/06_erros_kmeans_visual.png)
![Matriz de Confusão K-Means](figuras_q2/07_matriz_confusao_kmeans.png)

**Código da Questão 02:** [Lista08_Q2_Agrupamento_Iris.ipynb](Lista08_Q2_Agrupamento_Iris.ipynb)
