# Resumo Completo — Teoria dos Grafos (Prova 3)

Material de estudo baseado nos slides da disciplina (**PUC Minas — Ciência da Computação**):
* `Slides/Silvio/13-graphs-planarity.pdf`
* `Slides/Silvio/14-graphs-sets.pdf`
* `Slides/Edwaldo/Aula 21-Planaridade em Grafos.pdf`
* `Slides/Edwaldo/Aula 22-Coloração - Guloso - Welsh-Powell.pdf`
* `Slides/Edwaldo/Aula 23 -Independência-Dominância-Cobertura.pdf`

---

## 1. Os 4 Conjuntos Fundamentais em Grafos

Seja $G = (V, E)$ um grafo não direcionado conexo. Abaixo estão as definições exatamente como apresentadas nos slides da disciplina, incluindo qual é o conceito de **maximal/minimal** e **máximo/mínimo** para cada um:

### 1.1 Conjunto Independente *(conjunto estável / estável interno)*
* **Definição (slides):** Um subconjunto $S \subseteq V$ é um **conjunto independente** se, para todos os vértices $u, v \in S$, **não existir uma aresta** $(u, v) \in E$ — ou seja, não existem dois vértices adjacentes em $S$ (nenhuma aresta tem ambas as pontas em $S$).
* **Aplicações (slides):** agendamento de tarefas/exames sem conflito, distribuição de frequências sem interferência, alocação de recursos simultâneos.
* **Maximal *(pertinência)*:** $S \subseteq V$ é um **conjunto independente maximal** se não existe outro conjunto independente $A$ tal que $S \subset A$ (não podemos adicionar nenhum outro vértice sem desfazer escolhas já feitas).
* **Máximo *(cardinalidade)*:** $X$ é um **conjunto independente máximo** se não existe outro conjunto independente $S$ tal que $|S| > |X|$.
* **Número de independência / estabilidade interna:** $\alpha(G)$ *(slides do Edwaldo)* ou $\beta(G)$ *(slides do Silvio)* — é a cardinalidade do **maior conjunto independente (maximal)** de $G$.

### 1.2 Clique
* **Definição (slides):** Um subconjunto $V' \subseteq V$ é uma **clique** se induz um **subgrafo completo**, ou seja, um subconjunto de vértices no qual **todos os vértices são adjacentes entre si** ($\forall u, v \in V',\; u \neq v \implies (u, v) \in E$).
* **Aplicações (slides):** redes sociais (grupo onde todos se conhecem mutuamente), biologia computacional (proteínas que interagem fortemente entre si), telecomunicações (alta conectividade direta).
* **Maximal *(pertinência)*:** $S \subseteq V$ é uma **clique maximal** se não existe outra clique $A$ tal que $S \subset A$ (não é possível adicionar mais nenhum vértice que seja adjacente a todos os vértices de $S$).
* **Máxima *(cardinalidade)*:** $X$ é uma **clique máxima** se não existe outra clique $S$ tal que $|S| > |X|$.
* **Número clique:** $\omega(G)$ — é a cardinalidade da **clique máxima** de $G$.

### 1.3 Cobertura de Vértices *(cobertura por vértices / Vertex Cover)*
* **Definição (slides):** Um subconjunto $S \subseteq V$ é uma **cobertura de vértices** se, para **todas as arestas** $(u, v) \in E$, **pelo menos uma de suas pontas está em $S$** (ou seja, $u \in S$ ou $v \in S$).
* **Aplicações (slides):** guaritas em rotatórias/esquinas vigiando todas as ruas de um condomínio.
* **Minimal *(pertinência)*:** $S \subseteq V$ é uma **cobertura de vértices minimal** se não existe outra cobertura $A$ tal que $A \subset S$ (não pode ser diminuída — remover qualquer vértice deixa ao menos uma aresta descoberta).
* **Mínima *(cardinalidade)*:** $X$ é uma **cobertura de vértices mínima** se não existe outra cobertura $S$ tal que $|S| < |X|$.
* **Número de cobertura de vértices:** $\tau(G)$ — é a cardinalidade da **cobertura mínima** de $G$.

### 1.4 Conjunto Dominante *(conjunto estável externo)*
* **Definição (slides):** Um subconjunto $S \subseteq V$ é um **conjunto dominante** se **todo vértice do grafo está em $S$ ou é adjacente a pelo menos um vértice de $S$** ($\forall v \in V - S,\; \exists u \in S$ tal que $(u, v) \in E$).
* **Aplicações (slides):** câmeras de vigilância/pontos de luz cobrindo todos os pontos, redes de sensores, controle de tráfego (semáforos), centros de distribuição.
* **Minimal *(pertinência)*:** $S \subseteq V$ é um **conjunto dominante minimal** se não existe outro conjunto dominante $A$ tal que $A \subset S$ (não pode ser diminuído sem deixar algum vértice sem dominação).
* **Mínimo *(cardinalidade)*:** $X$ é um **conjunto dominante mínimo** se não existe outro conjunto dominante $S$ tal que $|S| < |X|$.
* **Número de dominação / estabilidade externa:** $\gamma(G)$ *(slides do Edwaldo/Zenilton)* — é a cardinalidade do **menor conjunto dominante (minimal)** de $G$.

### Quadro-Resumo Rápido

| Conjunto | Condição | Tipo de Otimização | Maximal / Minimal | Ótimo (Cardinalidade) |
| :--- | :--- | :--- | :--- | :--- |
| **Conjunto Independente** | Nenhum par de vértices em $S$ é adjacente | **Maximizar** | **Maximal:** $\nexists A$ indep. com $S \subset A$ | **Máximo:** $\alpha(G)$ |
| **Clique** | Todos os pares de vértices em $S$ são adjacentes | **Maximizar** | **Maximal:** $\nexists A$ clique com $S \subset A$ | **Máxima:** $\omega(G)$ |
| **Cobertura de Vértices** | Toda aresta tem pelo menos uma ponta em $S$ | **Minimizar** | **Minimal:** $\nexists A$ cob. com $A \subset S$ | **Mínima:** $\tau(G)$ |
| **Conjunto Dominante** | Todo vértice está em $S$ ou é vizinho de $S$ | **Minimizar** | **Minimal:** $\nexists A$ dom. com $A \subset S$ | **Mínimo:** $\gamma(G)$ |

*(Nota: em Conjunto Independente e Clique, busca-se **maximal/máximo** porque o minimal seria trivial — $\emptyset$ ou um vértice isolado. Já em Cobertura de Vértices e Conjunto Dominante, busca-se **minimal/mínimo** porque o maximal seria trivial — pegar todos os vértices $V$.)*

---

## 2. Máximo vs. Maximal e Mínimo vs. Minimal

Essa é uma das diferenças mais cobradas em prova (como enfatizado nos slides):

* **Maximal *(condição de pertinência)*:** um subconjunto $G_s$ é **maximal** em relação a uma propriedade $\tau$ se **não for subconjunto** de nenhum outro subconjunto que também possua $\tau$ ($\nexists A$ válido com $G_s \subset A$). Ou seja, não dá para **adicionar** mais nenhum vértice.
* **Máximo *(condição de cardinalidade)*:** é o **maior de todos** os conjuntos válidos do grafo (maior número de elementos).
  > *Todo conjunto máximo é maximal, mas **nem todo maximal é máximo**!*
* **Minimal *(condição de pertinência)*:** um subconjunto $G_s$ é **minimal** em relação a uma propriedade $\tau$ se **não for superconjunto** de nenhum outro subconjunto que também possua $\tau$ ($\nexists A$ válido com $A \subset G_s$). Ou seja, não dá para **remover** nenhum vértice.
* **Mínimo *(condição de cardinalidade)*:** é o **menor de todos** os conjuntos válidos do grafo (menor número de elementos).
  > *Todo conjunto mínimo é minimal, mas **nem todo minimal é mínimo**!*

### Exemplo rápido — Caminho $P_3$: `a — b — c`
* **Conjunto Independente:**
  * `{b}` é **maximal** (não cabe mais ninguém), mas tamanho = 1.
  * `{a, c}` é **máximo** (e também maximal), tamanho = 2 ($\alpha(P_3) = 2$).
* **Clique:**
  * `{a, b}` e `{b, c}` são cliques **maximais** e também **máximas**, tamanho = 2 ($\omega(P_3) = 2$).
* **Cobertura de Vértices:**
  * `{a, c}` é **minimal** (se tirar `a` ou `c`, alguma aresta fica descoberta), mas tamanho = 2.
  * `{b}` é **mínima** (e também minimal), tamanho = 1 ($\tau(P_3) = 1$).
* **Conjunto Dominante:**
  * `{a, c}` é **minimal** (se tirar `a`, ele deixa de ser dominado porque `b` não está em $S$; o mesmo vale para `c`), tamanho = 2.
  * `{b}` é **mínimo** (e também minimal), tamanho = 1 ($\gamma(P_3) = 1$).

---

## 3. Relações Fundamentais entre os 4 Conjuntos

Abaixo estão **todas as 6 relações** entre os 4 conjuntos fundamentais (tanto no mesmo grafo $G$ quanto usando o grafo complementar $\overline{G}$):

*(Lembrete: o **grafo complementar $\overline{G}$** tem os mesmos vértices $V$, mas inverte as arestas — o que **não** tinha aresta em $G$ passa a ter em $\overline{G}$, e vice-versa.)*

### 3.1 Conjunto Independente $\leftrightarrow$ Clique *(em $\overline{G}$)*
$$S \text{ é Conjunto Independente em } G \iff S \text{ é Clique em } \overline{G}$$
* Vale também para maximal/máximo: $S$ é **independente maximal (máximo)** em $G \iff S$ é **clique maximal (máxima)** em $\overline{G}$.
* **Cardinalidade:** $\alpha(G) = \omega(\overline{G})$ e $\omega(G) = \alpha(\overline{G})$.
* *Aplicação prática (slide):* para encontrar uma clique em $G$, basta rodar o algoritmo de conjunto independente no grafo complementar $\overline{G}$.

### 3.2 Conjunto Independente $\leftrightarrow$ Cobertura de Vértices *(no mesmo grafo $G$)*
$$S \text{ é Cobertura de Vértices em } G \iff (V - S) \text{ é Conjunto Independente em } G$$
* Vale também para minimal/maximal e mínimo/máximo: $S$ é **cobertura minimal (mínima)** em $G \iff (V - S)$ é **independente maximal (máximo)** em $G$.
* **Cardinalidade (Identidade de Gallai):**
  $$\alpha(G) + \tau(G) = |V|$$

### 3.3 Clique $\leftrightarrow$ Cobertura de Vértices *(em $\overline{G}$)*
Combinando as relações **3.1** e **3.2** (inverte-se o conjunto de vértices para $V - S$ **e** o grafo para $\overline{G}$):
$$S \text{ é Clique em } G \iff (V - S) \text{ é Cobertura de Vértices em } \overline{G}$$
*(E simetricamente: $S$ é Cobertura de Vértices em $G \iff (V - S)$ é Clique em $\overline{G}$.)*
* **Por quê?** Se $S$ é clique em $G$, então todos os pares em $S$ têm aresta em $G$ $\implies$ **nenhum** par em $S$ tem aresta em $\overline{G}$ ($S$ é independente em $\overline{G}$) $\implies$ toda aresta de $\overline{G}$ precisa ter pelo menos uma ponta fora de $S$, ou seja, em $V - S$!
* Vale também para ótimo: $S$ é **clique maximal (máxima)** em $G \iff (V - S)$ é **cobertura minimal (mínima)** em $\overline{G}$.
* **Cardinalidade:**
  $$\omega(G) + \tau(\overline{G}) = |V| \qquad \text{e} \qquad \tau(G) + \omega(\overline{G}) = |V|$$

### 3.4 Conjunto Independente $\leftrightarrow$ Conjunto Dominante *(no mesmo grafo $G$)*
* **Todo Conjunto Independente Maximal é sempre um Conjunto Dominante** *(e inclusive um conjunto dominante minimal)*.
  * *Por quê?* Se $S$ é independente maximal, nenhum vértice $v \in V - S$ pode ser adicionado a $S$; logo, $v$ **obrigatoriamente** tem pelo menos um vizinho em $S$ (portanto $S$ domina todo $V - S$).
* **A recíproca NÃO vale (slide):** um conjunto dominante (mesmo mínimo) **pode não ser independente**.
  * *Exemplo:* no caminho $P_4$ (`a — b — c — d`), $\{b, c\}$ é conjunto dominante mínimo ($\gamma = 2$), mas não é independente pois existe a aresta $(b, c)$.
* **Cardinalidade:**
  $$\gamma(G) \le \alpha(G)$$

### 3.5 Cobertura de Vértices $\leftrightarrow$ Conjunto Dominante *(no mesmo grafo $G$, sem vértices isolados)*
* **Toda Cobertura de Vértices é um Conjunto Dominante** *(em grafos sem vértices isolados, como todo grafo conexo com $|V| \ge 2$)*.
  * *Por quê?* Se $v \in V - S$, como $v$ não é isolado, existe alguma aresta $(v, u) \in E$. Como $S$ é cobertura de vértices e $v \notin S$, obrigatoriamente $u \in S$ — logo $v$ é dominado por $u \in S$.
* **A recíproca NÃO vale:** um conjunto dominante **não precisa** ser cobertura de vértices, pois dominar todos os *vértices* não garante cobrir todas as *arestas* entre vértices fora de $S$.
  * *Exemplo:* no triângulo $K_3$ (`a — b — c — a`), $\{a\}$ é dominante mínimo ($\gamma = 1$), mas não cobre a aresta $(b, c)$ ($\tau = 2$).
* **Cardinalidade (sem vértices isolados):**
  $$\gamma(G) \le \tau(G)$$

### 3.6 Clique $\leftrightarrow$ Conjunto Dominante *(via $\overline{G}$)*
* **No mesmo grafo $G$:** não há implicação direta — uma clique não precisa dominar o grafo todo (pode ser só um triângulo em um canto) e um conjunto dominante não precisa ser clique.
* **No grafo complementar $\overline{G}$:** combinando **3.1** e **3.4**, como toda **clique maximal** em $G$ é um **conjunto independente maximal** em $\overline{G}$, e todo independente maximal é dominante:
  $$S \text{ é Clique Maximal em } G \implies S \text{ é Conjunto Dominante (minimal) em } \overline{G}$$
* **Cardinalidade:**
  $$\gamma(\overline{G}) \le \omega(G) \qquad \text{e} \qquad \gamma(G) \le \omega(\overline{G})$$

### Resumo Visual das Relações

| Par de Conjuntos | Relação | Fórmula de Cardinalidade |
| :--- | :--- | :--- |
| **Independente $\leftrightarrow$ Clique** | $S$ indep. em $G \iff S$ clique em $\overline{G}$ | $\alpha(G) = \omega(\overline{G})$ |
| **Independente $\leftrightarrow$ Cobertura** | $S$ cob. em $G \iff V - S$ indep. em $G$ | $\alpha(G) + \tau(G) = \|V\|$ |
| **Clique $\leftrightarrow$ Cobertura** | $S$ clique em $G \iff V - S$ cob. em $\overline{G}$ | $\omega(G) + \tau(\overline{G}) = \|V\|$ |
| **Independente $\to$ Dominante** | Todo indep. **maximal** é dominante (recíproca falsa) | $\gamma(G) \le \alpha(G)$ |
| **Cobertura $\to$ Dominante** | Toda cobertura é dominante *(sem vértice isolado; recíproca falsa)* | $\gamma(G) \le \tau(G)$ |
| **Clique $\to$ Dominante ($\overline{G}$)** | Toda clique **maximal** em $G$ é dominante em $\overline{G}$ | $\gamma(\overline{G}) \le \omega(G)$ |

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
