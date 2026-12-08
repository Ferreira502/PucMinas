# Resumo Completo — Teoria dos Grafos (Prova 3)

Material de estudo baseado nos slides da disciplina (**PUC Minas — Ciência da Computação**):
* `Slides/Silvio/13-graphs-planarity.pdf`
* `Slides/Silvio/14-graphs-sets.pdf`
* `Slides/Edwaldo/Aula 21-Planaridade em Grafos.pdf`
* `Slides/Edwaldo/Aula 22-Coloração - Guloso - Welsh-Powell.pdf`
* `Slides/Edwaldo/Aula 23 -Independência-Dominância-Cobertura.pdf`

---

## 1. Os 4 Conjuntos Fundamentais em Grafos

Dado um grafo não direcionado $G = (V, E)$:

| Conjunto | Definição Formal | Ideia Prática |
| :--- | :--- | :--- |
| **Conjunto Independente** *(estável interno)* | $S \subseteq V$ tal que $\forall u, v \in S,\; (u, v) \notin E$ (**nenhum par** em $S$ tem aresta entre si). | Tarefas que podem executar juntas sem conflito. |
| **Clique** | $S \subseteq V$ tal que $\forall u, v \in S \; (u \neq v),\; (u, v) \in E$ (**todos os pares** ligados — subgrafo completo). | Grupo onde todos se conectam entre si. |
| **Cobertura de Vértices** *(Vertex Cover)* | $S \subseteq V$ tal que $\forall (u, v) \in E,\; u \in S \text{ ou } v \in S$ (**toda aresta** tem pelo menos uma ponta em $S$). | Câmeras nos cruzamentos vigiando todas as ruas. |
| **Conjunto Dominante** *(estável externo)* | $S \subseteq V$ tal que $\forall v \in V - S,\; \exists u \in S$ com $(u, v) \in E$ (**todo vértice fora de $S$** é vizinho de alguém em $S$). | Antenas/hospitais cobrindo todas as cidades. |

---

## 2. Máximo vs. Maximal e Mínimo vs. Minimal

Essa é uma das diferenças mais cobradas em prova:

* **Maximal *(local)*:** não é possível **adicionar** mais nenhum vértice sem violar a propriedade ($\nexists A$ válido com $S \subset A$).
* **Máximo *(global)*:** é o **maior de todos** os conjuntos válidos do grafo (maior cardinalidade).
  > *Todo conjunto máximo é maximal, mas **nem todo maximal é máximo**!*
* **Minimal *(local)*:** não é possível **remover** nenhum vértice sem violar a propriedade ($\nexists A$ válido com $A \subset S$).
* **Mínimo *(global)*:** é o **menor de todos** os conjuntos válidos do grafo (menor cardinalidade).
  > *Todo conjunto mínimo é minimal, mas **nem todo minimal é mínimo**!*

### Exemplo rápido — Caminho $P_3$: `a — b — c`
* **Conjunto Independente:**
  * `{b}` é **maximal** (não cabe mais ninguém), mas tamanho = 1.
  * `{a, c}` é **máximo** (e também maximal), tamanho = 2.
* **Cobertura de Vértices:**
  * `{a, c}` é **minimal** (se tirar `a` ou `c`, alguma aresta fica descoberta), mas tamanho = 2.
  * `{b}` é **mínima** (e também minimal), tamanho = 1.

---

## 3. Relações Fundamentais entre os Conjuntos

### 3.1 Conjunto Independente $\leftrightarrow$ Clique (no Grafo Complementar $\overline{G}$)
$$S \text{ é Conjunto Independente em } G \iff S \text{ é Clique em } \overline{G}$$

*(O grafo complementar $\overline{G}$ tem os mesmos vértices $V$, mas inverte as arestas: o que **não** tinha aresta em $G$ passa a ter em $\overline{G}$, e vice-versa.)*

### 3.2 Conjunto Independente $\leftrightarrow$ Cobertura de Vértices (no mesmo grafo $G$)
$$S \text{ é Cobertura de Vértices em } G \iff (V - S) \text{ é Conjunto Independente em } G$$

**Consequência direta (Identidade de Gallai):**
$$\alpha(G) + \tau(G) = |V|$$
onde $\alpha(G)$ é o tamanho do **maior conjunto independente** e $\tau(G)$ é o tamanho da **menor cobertura de vértices**.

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
