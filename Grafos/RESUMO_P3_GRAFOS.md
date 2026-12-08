# Resumo Completo — Teoria dos Grafos (Prova 3)

Material de estudo baseado nos slides da disciplina (**PUC Minas — Ciência da Computação**):
* `Slides/Silvio/13-graphs-planarity.pdf`
* `Slides/Silvio/14-graphs-sets.pdf`
* `Slides/Edwaldo/Aula 21-Planaridade em Grafos.pdf`
* `Slides/Edwaldo/Aula 22-Coloração - Guloso - Welsh-Powell.pdf`
* `Slides/Edwaldo/Aula 23 -Independência-Dominância-Cobertura.pdf`

---

## 1. Os 4 Conjuntos Fundamentais em Grafos

Considere um grafo não direcionado e conexo. Abaixo estão as definições exatamente como apresentadas nos slides da disciplina, em linguagem direta, incluindo o conceito de **maximal/minimal** e **máximo/mínimo** para cada um:

### 1.1 Conjunto Independente *(também chamado de conjunto estável ou estável interno)*
* **Definição (slides):** É um grupo de vértices escolhidos no qual **nenhum par está ligado por uma aresta** — ou seja, não existem dois vértices vizinhos dentro do grupo (nenhuma aresta tem as duas pontas dentro dele).
* **Aplicações (slides):** agendamento de tarefas/exames sem conflito, distribuição de frequências sem interferência, alocação de recursos simultâneos.
* **Maximal *(pertinência)*:** É um conjunto independente que **não pode crescer mais** — não existe nenhum outro vértice do grafo que possa ser adicionado ao grupo sem desfazer escolhas já feitas (sem criar uma aresta entre dois vértices do grupo).
* **Máximo *(cardinalidade)*:** É o conjunto independente com a **maior quantidade possível de vértices** no grafo inteiro (não existe nenhum outro conjunto independente maior).
* **Número de independência *(ou estabilidade interna)*:** É simplesmente a **quantidade de vértices do maior conjunto independente** do grafo.

### 1.2 Clique
* **Definição (slides):** É um grupo de vértices que forma um **subgrafo completo**, ou seja, **todos os vértices do grupo estão ligados entre si** (todo par de vértices dentro da clique tem uma aresta ligando os dois).
* **Aplicações (slides):** redes sociais (grupo onde todos se conhecem mutuamente), biologia computacional (proteínas que interagem fortemente entre si), telecomunicações (alta conectividade direta).
* **Maximal *(pertinência)*:** É uma clique que **não pode crescer mais** — não existe nenhum vértice de fora que seja vizinho de todos os vértices que já estão na clique.
* **Máxima *(cardinalidade)*:** É a clique com a **maior quantidade possível de vértices** no grafo inteiro (não existe nenhuma outra clique maior).
* **Número clique:** É simplesmente a **quantidade de vértices da maior clique** do grafo.

### 1.3 Cobertura de Vértices *(também chamada de cobertura por vértices / Vertex Cover)*
* **Definição (slides):** É um grupo de vértices escolhidos tal que **toda aresta do grafo tem pelo menos uma de suas pontas dentro desse grupo**.
* **Aplicações (slides):** guaritas em rotatórias/esquinas vigiando todas as ruas de um condomínio.
* **Minimal *(pertinência)*:** É uma cobertura de vértices que **não pode diminuir mais** — se você remover qualquer vértice do grupo, pelo menos uma aresta do grafo vai ficar descoberta.
* **Mínima *(cardinalidade)*:** É a cobertura de vértices com a **menor quantidade possível de vértices** no grafo inteiro (não existe nenhuma outra cobertura menor).
* **Número de cobertura de vértices:** É simplesmente a **quantidade de vértices da menor cobertura** do grafo.

### 1.4 Conjunto Dominante *(também chamado de conjunto estável externo)*
* **Definição (slides):** É um grupo de vértices escolhidos tal que **todo vértice do grafo ou está dentro do grupo, ou é vizinho de pelo menos um vértice do grupo**.
* **Aplicações (slides):** câmeras de vigilância ou pontos de luz cobrindo todos os locais, redes de sensores, controle de tráfego (semáforos), centros de distribuição.
* **Minimal *(pertinência)*:** É um conjunto dominante que **não pode diminuir mais** — se você remover qualquer vértice do grupo, algum vértice do grafo vai deixar de ser dominado (não estará no grupo nem será vizinho de ninguém do grupo).
* **Mínimo *(cardinalidade)*:** É o conjunto dominante com a **menor quantidade possível de vértices** no grafo inteiro (não existe nenhum outro conjunto dominante menor).
* **Número de dominação *(ou estabilidade externa)*:** É simplesmente a **quantidade de vértices do menor conjunto dominante** do grafo.

### Quadro-Resumo Rápido

| Conjunto | Regra Principal | Objetivo | Maximal / Minimal (não dá para aumentar/diminuir) | Máximo / Mínimo (melhor tamanho do grafo) |
| :--- | :--- | :--- | :--- | :--- |
| **Conjunto Independente** | Nenhum par de vértices do grupo tem aresta entre si | **Maximizar** | **Maximal:** não cabe mais nenhum vértice sem criar aresta interna | **Máximo:** maior conjunto independente possível |
| **Clique** | Todos os vértices do grupo têm aresta entre si | **Maximizar** | **Maximal:** não existe vértice de fora ligado a todos do grupo | **Máxima:** maior clique possível |
| **Cobertura de Vértices** | Toda aresta do grafo toca em pelo menos 1 vértice do grupo | **Minimizar** | **Minimal:** tirar qualquer vértice deixa alguma aresta sem cobertura | **Mínima:** menor cobertura possível |
| **Conjunto Dominante** | Todo vértice do grafo está no grupo ou é vizinho de alguém do grupo | **Minimizar** | **Minimal:** tirar qualquer vértice deixa alguém sem dominação | **Mínimo:** menor conjunto dominante possível |

*(Nota: em **Conjunto Independente** e **Clique**, busca-se **maximal/máximo** porque o menor possível seria óbvio demais — o conjunto vazio ou 1 vértice sozinho. Já em **Cobertura de Vértices** e **Conjunto Dominante**, busca-se **minimal/mínimo** porque o maior possível seria óbvio demais — pegar todos os vértices do grafo.)*

---

## 2. Máximo vs. Maximal e Mínimo vs. Minimal

Essa é uma das diferenças mais cobradas em prova (como enfatizado nos slides):

* **Maximal *(condição de pertinência)*:** um grupo é **maximal** quando **não está contido em nenhum outro grupo válido maior** — ou seja, não dá para **adicionar** mais nenhum vértice sem quebrar a regra.
* **Máximo *(condição de cardinalidade)*:** é o **maior de todos** os grupos válidos do grafo inteiro (maior quantidade de vértices).
  > *Todo conjunto máximo é maximal, mas **nem todo maximal é máximo**!*
* **Minimal *(condição de pertinência)*:** um grupo é **minimal** quando **não contém nenhum outro grupo válido menor dentro dele** — ou seja, não dá para **remover** nenhum vértice sem quebrar a regra.
* **Mínimo *(condição de cardinalidade)*:** é o **menor de todos** os grupos válidos do grafo inteiro (menor quantidade de vértices).
  > *Todo conjunto mínimo é minimal, mas **nem todo minimal é mínimo**!*

### Exemplo rápido — Caminho com 3 vértices: `a — b — c`
* **Conjunto Independente:**
  * `{b}` é **maximal** (não cabe nem `a` nem `c`, pois ambos encostam em `b`), mas tem tamanho 1.
  * `{a, c}` é **máximo** (e também maximal), com tamanho 2.
* **Clique:**
  * `{a, b}` e `{b, c}` são cliques **maximais** e também **máximas**, com tamanho 2.
* **Cobertura de Vértices:**
  * `{a, c}` é **minimal** (se tirar `a` ou `c`, uma das duas arestas fica descoberta), mas tem tamanho 2.
  * `{b}` é **mínima** (e também minimal), com tamanho 1.
* **Conjunto Dominante:**
  * `{a, c}` é **minimal** (se tirar `a`, ele fica sem dominação porque `b` não está no grupo; o mesmo vale para `c`), mas tem tamanho 2.
  * `{b}` é **mínimo** (e também minimal), com tamanho 1.

---

## 3. Relações Fundamentais entre os 4 Conjuntos

Abaixo estão **todas as 6 relações** entre os 4 conjuntos fundamentais (tanto no mesmo grafo quanto usando o **grafo complementar**):

*(Lembrete: o **grafo complementar** tem exatamente os mesmos vértices do grafo original, mas **inverte todas as arestas** — onde NÃO havia aresta passa a ter, e onde havia aresta deixa de ter.)*

### 3.1 Conjunto Independente ↔ Clique *(no grafo complementar)*
* **Um grupo de vértices é Conjunto Independente no grafo original se, e somente se, esse mesmo grupo é uma Clique no grafo complementar.**
* Vale também para maximal e máximo: o maior conjunto independente do grafo original é a maior clique do grafo complementar (e vice-versa).
* **Tamanho:** o tamanho do maior conjunto independente no grafo original é **igual** ao tamanho da maior clique no grafo complementar.
* *Aplicação prática (slide):* para encontrar uma clique em um grafo, basta inverter as arestas (montar o grafo complementar) e rodar o algoritmo de conjunto independente.

### 3.2 Conjunto Independente ↔ Cobertura de Vértices *(no mesmo grafo)*
* **Um grupo de vértices é Cobertura de Vértices no grafo se, e somente se, os vértices que ficaram de fora formam um Conjunto Independente no mesmo grafo.**
* Vale também para minimal/maximal e mínimo/máximo: se você pega a **menor cobertura de vértices**, o restante dos vértices forma o **maior conjunto independente** (e vice-versa).
* **Tamanho (Identidade de Gallai):**
  > **Tamanho do maior conjunto independente + Tamanho da menor cobertura = Total de vértices do grafo**

### 3.3 Clique ↔ Cobertura de Vértices *(no grafo complementar)*
Combinando as duas relações anteriores (inverte o grafo para o **grafo complementar** **e** pega os **vértices que ficaram de fora**):
* **Um grupo de vértices é Clique no grafo original se, e somente se, os vértices que ficaram de fora formam uma Cobertura de Vértices no grafo complementar.**
* *(E no sentido contrário: um grupo é Cobertura de Vértices no grafo original se, e somente se, os vértices que ficaram de fora formam uma Clique no grafo complementar.)*
* **Por quê?** Se todos dentro do grupo estão ligados no grafo original (clique), então no grafo complementar **ninguém** dentro desse grupo tem aresta entre si (eles viram um conjunto independente). Logo, toda aresta do grafo complementar obrigatoriamente encosta em pelo menos um vértice que ficou de fora (cobertura de vértices)!
* Vale também para ótimo: a **maior clique** no grafo original corresponde exatamente aos vértices de fora da **menor cobertura** no grafo complementar.
* **Tamanho:**
  > **Tamanho da maior clique no grafo original + Tamanho da menor cobertura no grafo complementar = Total de vértices do grafo**

### 3.4 Conjunto Independente → Conjunto Dominante *(no mesmo grafo)*
* **Todo Conjunto Independente Maximal é sempre um Conjunto Dominante** *(e inclusive um conjunto dominante minimal)*.
  * *Por quê?* Se um conjunto independente é maximal, nenhum vértice de fora pode entrar nele — e o único motivo para não poder entrar é que esse vértice de fora já tem pelo menos um vizinho dentro do grupo. Logo, todos os vértices de fora estão dominados!
* **O contrário NÃO é verdade (slide):** um conjunto dominante (mesmo o mínimo) **pode não ser independente**.
  * *Exemplo:* no caminho `a — b — c — d`, o grupo `{b, c}` é um conjunto dominante mínimo (tamanho 2), mas não é independente porque `b` e `c` têm uma aresta ligando os dois.
* **Tamanho:** o menor conjunto dominante é sempre **menor ou igual** ao maior conjunto independente.

### 3.5 Cobertura de Vértices → Conjunto Dominante *(no mesmo grafo, sem vértices isolados)*
* **Toda Cobertura de Vértices é sempre um Conjunto Dominante** *(desde que o grafo não tenha vértices isolados — o que sempre vale em grafos conexos com 2 ou mais vértices)*.
  * *Por quê?* Como todo vértice de fora tem pelo menos uma aresta saindo dele, e toda aresta precisa ter uma ponta na cobertura, essa ponta só pode estar dentro do grupo. Logo, todo vértice de fora é vizinho de alguém do grupo (está dominado).
* **O contrário NÃO é verdade:** um conjunto dominante **não precisa** ser cobertura de vértices, pois dominar todos os *vértices* não garante cobrir todas as *arestas* entre os vértices que ficaram de fora.
  * *Exemplo:* no triângulo `a — b — c — a`, o grupo `{a}` é dominante mínimo (tamanho 1), mas não cobre a aresta entre `b` e `c` (a cobertura mínima precisa de 2 vértices).
* **Tamanho:** o menor conjunto dominante é sempre **menor ou igual** à menor cobertura de vértices.

### 3.6 Clique → Conjunto Dominante *(no grafo complementar)*
* **No mesmo grafo:** não existe regra fixa — uma clique não precisa dominar o grafo todo (pode ser só um triângulo em um canto) e um conjunto dominante não precisa ser uma clique.
* **No grafo complementar:** combinando as relações **3.1** e **3.4**, como toda **clique maximal** no grafo original vira um **conjunto independente maximal** no grafo complementar, e todo independente maximal é dominante:
  > **Toda Clique Maximal no grafo original é sempre um Conjunto Dominante (minimal) no grafo complementar.**
* **Tamanho:** o menor conjunto dominante no grafo complementar é sempre **menor ou igual** à maior clique no grafo original.

### Resumo Visual das Relações

| Par de Conjuntos | Relação em Português Direto | Relação de Tamanho |
| :--- | :--- | :--- |
| **Independente ↔ Clique** | Grupo independente no grafo original = mesmo grupo é clique no grafo complementar | Maior independente (original) = Maior clique (complementar) |
| **Independente ↔ Cobertura** | Grupo é cobertura no grafo = vértices que ficaram de fora formam conjunto independente | Maior independente + Menor cobertura = Total de vértices |
| **Clique ↔ Cobertura** | Grupo é clique no grafo original = vértices que ficaram de fora formam cobertura no grafo complementar | Maior clique (original) + Menor cobertura (complementar) = Total de vértices |
| **Independente → Dominante** | Todo conjunto independente **maximal** é sempre dominante *(o contrário não vale)* | Menor dominante ≤ Maior independente |
| **Cobertura → Dominante** | Toda cobertura é sempre dominante *(sem vértice isolado; o contrário não vale)* | Menor dominante ≤ Menor cobertura |
| **Clique → Dominante** | Toda clique **maximal** no grafo original é dominante no grafo complementar | Menor dominante (complementar) ≤ Maior clique (original) |

---

## 4. Algoritmos Gulosos e Por Que NÃO São Ótimos

Encontrar a solução **ótima** (máxima/mínima) para Conjunto Independente, Clique, Cobertura de Vértices ou Conjunto Dominante é um problema **NP-Difícil / NP-Completo** (não se conhece algoritmo polinomial exato). Por isso, usam-se **heurísticas gulosas** que são rápidas, mas **não garantem a solução ótima**.

### 4.1 Algoritmo Guloso para Conjunto Independente *(menor grau)*
```text
S = ∅
enquanto V ≠ ∅ faça:
    u = vértice de MENOR grau em G
    S = S ∪ {u}
    V = V - {u} - Γ(u)   // remove u e todos os seus vizinhos
retorne S
```
* **Por que NÃO é ótimo?** Garante apenas um conjunto **maximal**, não necessariamente o **máximo**. Escolher um vértice de menor grau (ou um empate de menor grau) pode eliminar justamente vizinhos que fariam parte de um conjunto independente maior.

### 4.2 Algoritmo Guloso para Cobertura de Vértices *(maior grau)*
```text
S = ∅
enquanto E ≠ ∅ faça:
    u = vértice de MAIOR grau em G
    S = S ∪ {u}
    remova u e todas as arestas incidentes a u
retorne S
```
* **Por que NÃO é ótimo?** Um vértice de maior grau pode ser uma armadilha.
* **Contraexemplo clássico:** um vértice central $x$ ligado a $a, b, c$ (logo $\text{grau}(x) = 3$), e cada um de $a, b, c$ ligado a uma folha exclusiva $a', b', c'$ ($\text{grau} = 2$).
  * O **guloso** escolhe $x$ primeiro e depois ainda precisa escolher $a, b, c$ para cobrir as folhas → cobertura de tamanho **4** ($\{x, a, b, c\}$).
  * A **solução ótima** era escolher apenas $\{a, b, c\}$ → tamanho **3**!

### 4.3 Algoritmo Guloso para Conjunto Dominante *(maior grau)*
```text
D = ∅
enquanto V ≠ ∅ faça:
    u = vértice de MAIOR grau em G
    D = D ∪ {u}
    V = V - {u} - Γ(u)
retorne D
```
* Também é uma **heurística** (não garante o conjunto dominante mínimo).

---

## 5. Conjunto Potência e Algoritmo Ótimo (Força Bruta)

* **Conjunto Potência $\mathcal{P}(V)$:** é o conjunto de **todos os subconjuntos possíveis** de $V$. Se $|V| = n$, existem exatamente **$2^n$ subconjuntos** (ou seja, $2^n$ subgrafos induzidos possíveis).
* **Algoritmo Ótimo para Conjunto Independente Máximo (Força Bruta):**
  1. Gere todos os **$2^n$ subconjuntos** $S \in \mathcal{P}(V)$ (todos os subgrafos induzidos possíveis de $G$).
  2. Para cada subconjunto $S$, verifique se não há nenhuma aresta entre pares de vértices de $S$ (ou seja, se $S$ é um conjunto independente).
  3. Retorne o conjunto independente de **maior tamanho**.
* **Complexidade:** garante 100% a solução **ótima**, porém tem custo **exponencial** $O(2^n \cdot n^2)$ — inviável para grafos grandes.

---

## 6. Grafos Planares e Teorema das 4 Cores

### 6.1 Grafos Planares
* **Definição:** um grafo é **planar** se pode ser desenhado no plano **sem que duas arestas se cruzem**.
* **Fórmula de Euler** *(para grafo planar conexo)*:
  $$v - e + f = 2$$
  *(onde $v$ = vértices, $e$ = arestas, $f$ = faces — incluindo a face externa infinita).*
* **Condições necessárias (testes rápidos para provar NÃO-planaridade):**
  * Todo grafo planar simples ($v \ge 3$) satisfaz: **$e \le 3v - 6$**.
  * Se for simples e **sem triângulos ($C_3$)** (ex.: bipartido): **$e \le 2v - 4$**.
  * Todo grafo planar simples possui pelo menos um vértice com **grau $\le 5$**.
* **Teorema de Kuratowski:** um grafo é planar se, e somente se, **não** contém um subgrafo que seja subdivisão de **$K_5$** ou **$K_{3,3}$**.

### 6.2 Teorema das 4 Cores e Coloração
* **Coloração de Vértices:** atribuir cores aos vértices de modo que vértices adjacentes nunca tenham a mesma cor. O menor número de cores necessário é o **número cromático $\chi(G)$**.
* **Teorema das 4 Cores:** **todo grafo planar** (sem laços) pode ser colorido com **no máximo 4 cores** ($\chi(G) \le 4$).
  * *Aplicação clássica:* coloração de mapas políticos (cada região/país é um vértice; fronteiras comuns são arestas → todo mapa forma um grafo planar, logo 4 cores sempre bastam!).
* **Algoritmo de Welsh-Powell (heurística gulosa de coloração):**
  1. Ordene os vértices em ordem **decrescente de grau**.
  2. Atribua a primeira cor ao primeiro vértice e a todos os vértices seguintes na lista que não sejam adjacentes a nenhum vértice já pintado com essa cor.
  3. Repita com uma nova cor para os vértices restantes até colorir todo o grafo.
  * *Atenção:* assim como os demais gulosos, **não garante** o número mínimo de cores $\chi(G)$.

---

## 7. Grafo de Conflito

* **Definição:** grafo em que cada **vértice** representa uma tarefa, evento ou recurso (ex.: disciplina, prova, processo, variável de programa) e existe uma **aresta** entre dois vértices sempre que eles **não podem coexistir / entram em conflito** (ex.: mesmo aluno faz duas provas, dois processos disputam o mesmo recurso, duas variáveis vivas ao mesmo tempo em um compilador).
* **Relação com toda a matéria:**
  * **Coloração de vértices** no grafo de conflito $\rightarrow$ encontra o número mínimo de horários / salas / registradores sem conflito (**cada cor é um grupo sem conflito**).
  * **Conjunto independente** no grafo de conflito $\rightarrow$ encontra um grupo de tarefas que **podem executar em paralelo** sem conflito!
  * **Clique** no grafo de conflito $\rightarrow$ grupo de tarefas onde **todas conflitam entre si** (dá um limite inferior para o número de cores: $\chi(G) \ge \omega(G)$).
