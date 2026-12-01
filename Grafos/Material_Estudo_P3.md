# Material de Estudo — Grafos (P3)

Guia completo e alinhado aos slides da disciplina (**Teoria dos Grafos e Computabilidade — PUC Minas**), dividido em dois grandes blocos: **Planaridade** e **Fluxo em Redes**.

---

# Parte 1: Planaridade

## 1. Grafos Planares e Faces

Um grafo $G = (V, E)$ é **planar** se pode ser desenhado no plano sem que nenhuma aresta cruze outra (arestas só podem se encontrar nos vértices). Esse desenho sem cruzamentos é chamado de **imersão planar** (*planar embedding*).

> [!NOTE]
> **Teorema de Fáry (1947):** Todo grafo **simples e planar** admite uma imersão planar em que todas as arestas são **segmentos de reta** (não precisa de curvas).

### O que é uma Face?
Quando desenhamos um grafo planar sem cruzamentos, as arestas e vértices dividem o plano em regiões conexas chamadas **faces** ($f$).

- **Face interna (limitada):** região cercada por um ciclo de arestas.
- **Face externa (ilimitada):** a região "de fora" do grafo. **Nunca se esqueça de contá-la!**
- **Invariância:** O número de faces $f$ **não muda**, independentemente de como você desenhe o grafo planar (desde que não haja cruzamentos).
- **Grau de uma face $\deg(r)$:** número de arestas que delimitam a face (se uma aresta for uma **ponte** com a mesma face dos dois lados, ela é contada **2 vezes** na fronteira daquela face).

$$\sum_{r \in F} \deg(r) = 2e$$

**Exemplos rápidos:**
- **Árvore ($P_k$ ou qualquer árvore):** não tem ciclos $\implies f = 1$ (apenas a face externa).
- **Ciclo ($C_k$):** 1 face interna + 1 face externa $\implies f = 2$.
- **$K_{2,3}$:** é planar! Tem $v = 5$, $e = 6$, $f = 3$.
- **$K_4$:** é planar! Tem $v = 4$, $e = 6$, $f = 4$.

---

## 2. Fórmula de Euler e Critérios de Não-Planaridade

Para qualquer grafo **planar e conexo** com $v$ vértices, $e$ arestas e $f$ faces:

$$v - e + f = 2$$

*(Se o grafo for desconexo com $c$ componentes conexas: $v - e + f = 1 + c$.)*

### Corolários essenciais para prova (testes rápidos!)

Para um grafo **simples, conexo e planar** com $v \ge 3$:

1. **Limite geral de arestas** (toda face tem grau $\ge 3$, logo $3f \le 2e$):
   $$e \le 3v - 6$$
2. **Se o grafo NÃO tem triângulos ($C_3$)** — por exemplo, grafos **bipartidos** (toda face tem grau $\ge 4$, logo $4f \le 2e$):
   $$e \le 2v - 4$$
3. **Grau mínimo:** Todo grafo simples e planar possui pelo menos um vértice com grau $\le 5$.

> [!WARNING]
> **Pegadinha clássica de prova:** As desigualdades $e \le 3v - 6$ e $e \le 2v - 4$ são condições **NECESSÁRIAS**, mas **NÃO SUFICIENTES** para planaridade!
> - Se **violar** a desigualdade $\implies$ o grafo **com certeza NÃO é planar**.
> - Se **satisfizer** a desigualdade $\implies$ **não garante** que é planar (pode conter um subgrafo não-planar escondido).

### Provando que $K_5$ e $K_{3,3}$ NÃO são planares
- **$K_5$:** $v = 5$, $e = 10$. Testando $e \le 3v - 6$:
  $$10 \le 3(5) - 6 = 9 \quad (\text{FALSO!}) \implies K_5 \text{ não é planar.}$$
- **$K_{3,3}$:** $v = 6$, $e = 9$. Como é bipartido, não tem $C_3$. Testando $e \le 2v - 4$:
  $$9 \le 2(6) - 4 = 8 \quad (\text{FALSO!}) \implies K_{3,3} \text{ não é planar.}$$

---

## 3. Homeomorfismo (Subdivisão e Suavização)

Para entender Kuratowski, precisamos de duas operações inversas que **não alteram a planaridade** de um grafo:

1. **Subdivisão de aresta:** pegar uma aresta $\{a, b\}$ e inserir um novo vértice $e$ de **grau 2** no meio dela, trocando $\{a, b\}$ por $\{a, e\}$ e $\{e, b\}$.
2. **Suavização (*smoothing*):** operação inversa — se um vértice $e$ tem **grau exatamente 2** com vizinhos $a$ e $b$, removemos $e$ e as arestas $\{a, e\}, \{e, b\}$, conectando diretamente $\{a, b\}$.

```mermaid
flowchart LR
    subgraph Subdivisao["Subdivisão (insere vértice de grau 2)"]
        A1((a)) --- B1((b))
        A1 -.-> A2((a))
        A2 --- E2((e)) --- B2((b))
    end
    subgraph Suavizacao["Suavização / Smoothing (remove vértice de grau 2)"]
        A3((a)) --- E3((e)) --- B3((b))
        B3 -.-> A4((a))
        A4 --- B4((b))
    end
```

### Definição de Grafos Homeomórficos
Dois grafos $G_1$ e $G_2$ são **homeomórficos** se existe alguma subdivisão de $G_1$ que é **isomorfa** a alguma subdivisão de $G_2$ (ou seja, ambos podem ser obtidos a partir do mesmo grafo base apenas inserindo/removendo vértices de grau 2 em arestas).

---

## 4. Teorema de Kuratowski (1930)

> [!IMPORTANT]
> **Teorema de Kuratowski:** Um grafo $G$ é **planar** se, e somente se, **não contém nenhum subgrafo homeomórfico a $K_5$ ou a $K_{3,3}$**.

Em outras palavras: todo grafo não-planar esconde dentro de si (após apagar algumas arestas/vértices e aplicar *smoothing* nos vértices de grau 2) uma cópia de $K_5$ ou de $K_{3,3}$.

### Exemplo Clássico: Grafo de Petersen por Kuratowski
O Grafo de Petersen tem 10 vértices e 15 arestas (todos de grau 3 — logo não pode ter subgrafo homeomórfico a $K_5$, pois $K_5$ exige 5 vértices de grau $\ge 4$!).
1. Removemos 2 arestas convenientes (deixando 4 vértices com grau 2).
2. Aplicamos **suavização (*smoothing*)** nesses 4 vértices de grau 2.
3. O grafo resultante tem 6 vértices e 9 arestas, formando exatamente **$K_{3,3}$**.
4. Portanto, pelo Teorema de Kuratowski, o Grafo de Petersen **não é planar**.

---

## 5. Teorema de Wagner (1937)

Enquanto Kuratowski usa **subdivisão/suavização**, Wagner usa **contração de aresta** e o conceito de **menor (*minor*)**.

### Contração de Aresta ($G / xy$)
Dada uma aresta $\{x, y\} \in E$, contrair a aresta $xy$ significa fundir $x$ e $y$ em um único vértice:
- Removemos $y$ (e a aresta $\{x, y\}$).
- Todas as arestas antes ligadas a $y$ passam a se ligar a $x$.
- **Não são permitidos laços nem arestas múltiplas** (se $w$ já era vizinho de $x$ e de $y$, fica só uma aresta $\{w, x\}$).

### O que é um Menor (*Minor*)?
Um grafo $H$ é um **menor** de $G$ se $H$ pode ser obtido a partir de $G$ por uma sequência de:
1. Remoção de vértices;
2. Remoção de arestas;
3. **Contração de arestas**.

*(Equivalentemente, como nos slides: um menor de $G$ é qualquer subgrafo de uma contração de $G$.)*

> [!IMPORTANT]
> **Teorema de Wagner:** Um grafo $G$ é **planar** se, e somente se, **não contém nenhum menor isomorfo a $K_5$ ou a $K_{3,3}$**.

### Exemplo Clássico: Grafo de Petersen por Wagner
No Grafo de Petersen (pentágono externo + estrela interna ligados por 5 "raios"):
- Basta **contrair os 5 raios** que ligam cada vértice da estrela interna ao vértice correspondente do pentágono externo.
- Os 10 vértices viram 5 vértices, todos ligados entre si $\implies$ obtemos exatamente **$K_5$** como menor!

### Comparação Direta: Kuratowski vs. Wagner

| Critério | Teorema de Kuratowski | Teorema de Wagner |
|---|---|---|
| **Operação principal** | Subdivisão / Suavização (só vértices de grau 2) | Contração de aresta (qualquer aresta) |
| **Estrutura proibida** | Subgrafo **homeomórfico** a $K_5$ ou $K_{3,3}$ | **Menor** isomorfo a $K_5$ ou $K_{3,3}$ |
| **Grafo de Petersen** | Contém subdivisão de **$K_{3,3}$** (não de $K_5$) | Contém **$K_5$** (e também $K_{3,3}$) como menor |

---

## 6. Grafo Dual ($G^*$)

Dado um grafo planar $G = (V, E)$ já desenhado no plano sem cruzamentos, construímos o seu **grafo dual geométrico** $G^* = (V^*, E^*)$ assim:

1. **Vértices de $G^*$:** colocamos **1 vértice $v^*$ dentro de cada face** de $G$ (inclusive na face externa!).
2. **Arestas de $G^*$:** para cada aresta $e \in E$ de $G$ que separa duas faces $r_1$ e $r_2$, desenhamos uma aresta $e^* \in E^*$ conectando os vértices correspondentes $v_1^*$ e $v_2^*$, cruzando apenas $e$.

### Casos Especiais (Cuidado!)
- **Ponte em $G$:** separa uma face dela mesma $\implies$ vira um **laço** em $G^*$.
- **Duas faces que compartilham mais de uma aresta em $G$:** geram **arestas múltiplas (paralelas)** em $G^*$.
- Logo, o dual de um grafo simples pode ser um **multigrafo**!

### Propriedades que mais caem em prova

| Propriedade | Relação entre $G$ e $G^*$ |
|---|---|
| Vértices do dual | $\|V^*\| = f$ (número de faces de $G$) |
| Arestas do dual | $\|E^*\| = \|E\|$ (bijeção 1-para-1) |
| Faces do dual (se $G$ conexo) | $f^* = \|V\|$ |
| Grau de um vértice $v^* \in V^*$ | Igual ao **grau (número de arestas na fronteira)** da face correspondente em $G$ |
| $G^*$ é planar? | **Sim**, sempre! |
| $(G^*)^*$ é igual a $G$? | **Não são "iguais"**, mas são **isomorfos** ($(G^*)^* \cong G$) quando $G$ é conexo! *(Questão direta do slide 22 do Silvio!)* |

> [!TIP]
> **Aplicação clássica (Coloração de Mapas):** Graças à dualidade geométrica, colorir as regiões de um mapa de modo que regiões vizinhas tenham cores diferentes equivale a fazer uma **coloração própria de vértices** no grafo dual $G^*$. Pelo **Teorema das 4 Cores**, todo grafo planar tem número cromático $\chi(G) \le 4$.

---

# Parte 2: Fluxo em Redes

## 7. Fluxo Máximo e Algoritmo de Ford-Fulkerson

### Rede de Fluxo
Uma **rede de fluxo** é um grafo direcionado $G = (V, E)$ onde:
- Cada aresta $e \in E$ tem uma capacidade $c(e) > 0$ (normalmente inteira).
- Existe um vértice **fonte** $s \in V$ (gera fluxo; assume-se sem arestas entrando).
- Existe um vértice **sumidouro** $t \in V$ (absorve fluxo; assume-se sem arestas saindo).
- Os demais vértices são **internos**.

### Definição de Fluxo $s$-$t$
Uma função $f: E \to \mathbb{R}^+$ é um fluxo válido se satisfaz duas condições:
1. **Restrição de capacidade:** para toda aresta $e \in E$,
   $$0 \le f(e) \le c(e)$$
2. **Conservação de fluxo:** para todo vértice interno $v \in V \setminus \{s, t\}$, tudo que entra é igual a tudo que sai:
   $$f^{\text{in}}(v) = \sum_{e \text{ entra em } v} f(e) = \sum_{e \text{ sai de } v} f(e) = f^{\text{out}}(v)$$

O **valor do fluxo** é o total que sai da fonte:
$$\nu(f) = \sum_{e \text{ sai de } s} f(e) = f^{\text{out}}(s)$$

### Grafo Residual ($G_f$)
Dado um fluxo atual $f$ em $G$, o **grafo residual** $G_f$ tem os mesmos vértices de $G$ e mostra **quanto fluxo ainda podemos empurrar** (ou **desfazer**):
- **Aresta direta (*forward*):** se $e = (u, v) \in E$ tem $f(e) < c(e)$, existe $(u, v)$ em $G_f$ com capacidade residual $c_f(u, v) = c(e) - f(e)$.
- **Aresta reversa (*backward*):** se $e = (u, v) \in E$ tem $f(e) > 0$, existe $(v, u)$ em $G_f$ com capacidade residual $c_f(v, u) = f(e)$ (permite "devolver/redirecionar" fluxo já enviado!).

### Caminho Aumentante e Gargalo (*Bottleneck*)
- Um **caminho aumentante** $P$ é qualquer caminho simples de $s$ até $t$ em $G_f$ (usando apenas arestas com capacidade residual $> 0$).
- O **gargalo** do caminho é a menor capacidade residual em $P$:
  $$b = \text{bottleneck}(P, f) = \min_{e \in P} c_f(e)$$
- Ao executar `augment(f, P)`:
  - Para cada aresta **direta** $e \in P$: $f(e) \leftarrow f(e) + b$
  - Para cada aresta **reversa** $e' \in P$: $f(e) \leftarrow f(e) - b$
  - O novo valor do fluxo aumenta estritamente: $\nu(f') = \nu(f) + b$.

### Algoritmo de Ford-Fulkerson
```text
1. Inicialize f(e) = 0 para toda aresta e em E
2. Enquanto existir um caminho s-t simples P no grafo residual G_f:
     b = bottleneck(P, f)
     f = augment(f, P)     // soma b nas diretas, subtrai b nas reversas
     Atualize G_f
3. Retorne f
```

### Exemplo Passo a Passo (do slide do Silvio)
```mermaid
flowchart LR
    s((s)) -->|"20"| u((u))
    s -->|"10"| v((v))
    u -->|"30"| v
    u -->|"10"| t((t))
    v -->|"20"| t
```
1. **Iteração 1:** Escolhemos $P_1 = s \to u \to v \to t$. Gargalo $b = \min(20, 30, 20) = 20$.
   - Fluxos: $(s,u)=20/20$, $(u,v)=20/30$, $(v,t)=20/20$. Valor $\nu(f) = 20$.
   - No grafo residual $G_f$, surge a aresta **reversa** $(v, u)$ com capacidade residual $20$!
2. **Iteração 2:** Escolhemos $P_2 = s \to v \to u \to t$ (usando a aresta reversa $(v, u)$!). Gargalo $b = \min(10, 20, 10) = 10$.
   - Somamos 10 em $(s,v)$ e $(u,t)$, e **subtraímos** 10 em $(u,v)$ (que vai de 20 para 10).
   - Fluxos finais: $(s,u)=20/20$, $(s,v)=10/10$, $(u,v)=10/30$, $(u,t)=10/10$, $(v,t)=20/20$. Valor $\nu(f) = 30$.
3. **Parada:** Em $G_f$, não existe mais nenhum caminho de $s$ até $t$ (ambas as arestas saindo de $s$ estão saturadas). **Fluxo máximo = 30.**

### Complexidade e o "Caso Ruim"
- **Ford-Fulkerson (genérico):** $O(E \cdot \nu(f^*))$ ou $O(E \cdot C)$, onde $C = \sum_{e \text{ sai de } s} c(e)$. É **pseudo-polinomial**!
  - *Caso ruim clássico:* $s \to u$ (100), $u \to t$ (100), $s \to v$ (100), $v \to t$ (100), e aresta central $u \to v$ (1). Se o algoritmo alternar usando a aresta central de capacidade 1, faz **200 iterações** em vez de 2!
- **Edmonds-Karp:** escolhe sempre o **menor caminho em número de arestas** em $G_f$ usando **BFS**. Complexidade **fortemente polinomial**: $O(V \cdot E^2)$.
- **Dinic:** constrói grafos de níveis com BFS e envia fluxos bloqueantes com DFS. Complexidade: $O(V^2 \cdot E)$.

---

## 8. Widest Path (Caminho Mais Largo / Maior Gargalo)

O problema do **Widest Path** (ou *Maximum Capacity Path* / *Maximum Bottleneck Path*) pede, entre todos os caminhos de $s$ até $t$ em um grafo ponderado por capacidades $c(e)$, aquele cuja **menor aresta (gargalo) seja a maior possível**:

$$\text{WidestPath}(s, t) = \arg\max_{P: s \leadsto t} \left( \min_{e \in P} c(e) \right)$$

> [!TIP]
> **Analogia intuitiva:** Pense em um caminhão levando carga de $s$ até $t$ por estradas com limites de peso (capacidades). Você não quer a soma das capacidades; você quer a rota cujo **ponto mais estreito (ponte mais fraca)** suporte o maior peso possível!

### Como calcular? (Dijkstra Modificado)
É idêntico ao Dijkstra tradicional, trocando:
- **Minimizar soma** $\longrightarrow$ **Maximizar o mínimo**
- **Min-Heap** $\longrightarrow$ **Max-Heap** (fila de prioridade máxima)

```text
1. Para todo v em V: cap[v] = 0; pai[v] = NIL
2. cap[s] = +∞
3. Insira todos os vértices na Max-Heap Q (chave = cap[v])
4. Enquanto Q não estiver vazia:
     u = Extract-Max(Q)
     Para cada aresta (u, v) com capacidade c(u, v):
       gargalo = min(cap[u], c(u, v))
       Se gargalo > cap[v]:
         cap[v] = gargalo
         pai[v] = u
         Increase-Key(Q, v, cap[v])
```
- **Complexidade:** $O((V + E) \log V)$ com heap binário (mesma do Dijkstra).

### Conexões importantes para a P3
1. **Widest Path no Fluxo Máximo (*Fattest Augmenting Path*):**
   - No slide 22 do Silvio, surge a ideia de melhorar o Ford-Fulkerson escolhendo em cada iteração o caminho aumentante com **maior gargalo** — ou seja, rodando **Widest Path** no grafo residual $G_f$!
   - Isso evita o caso ruim da aresta de capacidade 1 e limita o número de iterações a $O(E \log C)$ (complexidade total $O(E^2 \log V \log C)$).
2. **Widest Path em grafos não-direcionados e Árvore Geradora Máxima (MaxST):**
   - Em um grafo não-direcionado, o caminho único entre $s$ e $t$ em qualquer **Árvore Geradora Máxima** (Kruskal/Prim invertidos) é **sempre** um Widest Path!

---

## 9. Teorema do Fluxo Máximo – Corte Mínimo (*Max-Flow Min-Cut*)

### O que é um Corte $s$-$t$?
Um **corte $s$-$t$** é uma partição $(A, B)$ do conjunto de vértices $V$ ($A \cup B = V$, $A \cap B = \emptyset$) tal que:
$$s \in A \quad \text{e} \quad t \in B$$

A **capacidade do corte** $(A, B)$ é a soma das capacidades **apenas das arestas que SAEM de $A$ e ENTRAM em $B$**:
$$c(A, B) = \sum_{\substack{e = (u, v) \in E \\ u \in A,\; v \in B}} c(e)$$

> [!WARNING]
> **Erro mais comum na prova:** Arestas que vão **de $B$ para $A$** (voltando para o lado da fonte) **NÃO entram** na soma da capacidade do corte $c(A, B)$!

### Relação entre qualquer Fluxo e qualquer Corte
Para **qualquer** fluxo válido $f$ e **qualquer** corte $s$-$t$ $(A, B)$:
1. O valor do fluxo líquido que atravessa o corte é sempre igual ao valor do fluxo:
   $$\nu(f) = f^{\text{out}}(A) - f^{\text{in}}(A)$$
2. Como $f^{\text{in}}(A) \ge 0$ e $f(e) \le c(e)$, temos a **dualidade fraca**:
   $$\nu(f) = f^{\text{out}}(A) - f^{\text{in}}(A) \le f^{\text{out}}(A) \le c(A, B)$$

Ou seja: **o valor de qualquer fluxo é sempre $\le$ a capacidade de qualquer corte**. Logo, se encontrarmos um fluxo $f$ e um corte $(A, B)$ com $\nu(f) = c(A, B)$, temos certeza absoluta de que $f$ é **máximo** e $(A, B)$ é **mínimo**!

### Enunciado do Teorema
> [!IMPORTANT]
> **Teorema do Fluxo Máximo – Corte Mínimo:** Em toda rede de fluxo, o **valor máximo de um fluxo $s$-$t$** é **igual** à **capacidade mínima de um corte $s$-$t$**:
> $$\max_{f} \nu(f) = \min_{(A, B)} c(A, B)$$
>
> **Corolário da Integralidade:** Se todas as capacidades $c(e)$ são inteiras, existe um fluxo máximo $f$ em que todo $f(e)$ é inteiro.

### Como encontrar o Corte Mínimo na prova (Receita infalível!)
Quando Ford-Fulkerson (ou Edmonds-Karp) termina, não há mais caminho de $s$ até $t$ no grafo residual final $G_f$:
1. Defina $A^*$ = conjunto de todos os vértices **alcançáveis a partir de $s$** no grafo residual final $G_f$ (usando apenas arestas residuais com capacidade $> 0$).
2. Defina $B^* = V \setminus A^*$.
3. Como $s \in A^*$ e $t \notin A^*$ (pois o algoritmo parou), $(A^*, B^*)$ é um corte $s$-$t$.
4. **Por que $\nu(f) = c(A^*, B^*)$?**
   - Toda aresta original $e = (u, v)$ indo de $A^*$ para $B^*$ está **saturada** ($f(e) = c(e)$) — senão haveria aresta direta residual e $v$ seria alcançável!
   - Toda aresta original $e' = (u', v')$ voltando de $B^*$ para $A^*$ tem **fluxo zero** ($f(e') = 0$) — senão haveria aresta reversa residual e $u'$ seria alcançável!
   - Logo: $\nu(f) = f^{\text{out}}(A^*) - f^{\text{in}}(A^*) = c(A^*, B^*) - 0 = c(A^*, B^*)$.

### Aplicações Clássicas (Slides do Silvio)
1. **Emparelhamento Bipartido Máximo:** Em um grafo bipartido $G = (L \cup R, E)$, crie fonte $s$ ligada a todo $u \in L$, sumidouro $t$ recebendo de todo $v \in R$, direcione as arestas de $L \to R$ e coloque **capacidade 1** em todas as arestas. O fluxo máximo = tamanho do maior emparelhamento!
2. **Caminhos Aresta-Disjuntos:** Coloque **capacidade 1** em todas as arestas do grafo direcionado. O **fluxo máximo** de $s$ até $t$ = **número máximo de caminhos aresta-disjuntos** de $s$ até $t$. *(Caiu na P3 2024/2, Questão 9!)*
3. **Conectividade de Rede (Teorema de Menger):** O **número mínimo de arestas** cuja remoção desconecta $t$ de $s$ é igual à capacidade do **corte mínimo** (com capacidades 1), que pelo teorema é igual ao número máximo de caminhos aresta-disjuntos!

---

# Colinha de Ouro (Fórmulas e Resumo Rápido)

| Tópico | Fórmula / Regra de Ouro |
|---|---|
| Fórmula de Euler (planar conexo) | $v - e + f = 2$ |
| Euler (desconexo com $c$ comp.) | $v - e + f = 1 + c$ |
| Soma dos graus das faces | $\sum \deg(r) = 2e$ |
| Limite de arestas (planar simples, $v \ge 3$) | $e \le 3v - 6$ |
| Limite sem triângulos / bipartido ($v \ge 3$) | $e \le 2v - 4$ |
| Kuratowski | Planar $\iff$ sem subgrafo **homeomórfico** a $K_5$ ou $K_{3,3}$ |
| Wagner | Planar $\iff$ sem **menor** (contrações + remoções) isomorfo a $K_5$ ou $K_{3,3}$ |
| Grafo Dual $G^*$ | $\|V^*\| = f$, $\|E^*\| = e$, $f^* = v$ (se conexo), $(G^*)^* \cong G$ |
| Grafo Residual $G_f$ | Direta: $c(e) - f(e)$ (se $< c$); Reversa: $f(e)$ (se $> 0$) |
| Fluxo Máximo = Corte Mínimo | $\max \nu(f) = \min c(A, B)$; $A^* = \text{alcançáveis de } s \text{ em } G_f$ |
| Widest Path | $\max_{P} \min_{e \in P} c(e)$ — Dijkstra com Max-Heap |
| Complexidades | FF: $O(E \cdot C)$ \| EK: $O(VE^2)$ \| Dinic: $O(V^2 E)$ \| Widest: $O((V+E)\log V)$ |

---

# Questões de Fixação (Estilo P3 — PUC Minas)

### Questão 1 (Euler e Planaridade)
Um grafo simples, conexo e planar tem $10$ vértices e $15$ arestas. Quantas faces ele possui? E se ele fosse **bipartido** com $7$ vértices e $11$ arestas, poderia ser planar?

<details>
<summary>Ver Gabarito Comentado</summary>

1. Pela Fórmula de Euler: $v - e + f = 2 \implies 10 - 15 + f = 2 \implies f = 7$ faces (6 internas + 1 externa).
2. Sendo bipartido, não possui triângulos ($C_3$), logo precisa satisfazer $e \le 2v - 4$. Testando: $11 \le 2(7) - 4 = 10$ (**FALSO**). Portanto, **não pode ser planar**.

</details>

### Questão 2 (Kuratowski vs. Wagner)
Julgue V ou F:
1. `( )` O Grafo de Petersen contém um subgrafo homeomórfico a $K_5$.
2. `( )` O Grafo de Petersen contém $K_5$ como menor.
3. `( )` Se um grafo simples satisfaz $e \le 3v - 6$, então ele é necessariamente planar.
4. `( )` O dual do dual de um grafo planar conexo $G$ é sempre isomorfo a $G$.

<details>
<summary>Ver Gabarito Comentado</summary>

1. **F** — Todos os vértices do Petersen têm grau 3; uma subdivisão de $K_5$ exige 5 vértices de grau $\ge 4$. Ele contém subdivisão de $K_{3,3}$.
2. **V** — Contraindo os 5 raios que ligam a estrela interna ao pentágono externo, obtemos $K_5$.
3. **F** — É condição necessária, não suficiente (ex.: $K_{3,3}$ tem $v=6, e=9 \le 3(6)-6 = 12$, mas não é planar!).
4. **V** — $(G^*)^* \cong G$ para grafos planares conexos.

</details>

### Questão 3 (Fluxo Máximo e Corte Mínimo)
Considere a rede com vértices $\{s, a, b, t\}$ e arestas direcionadas: $(s, a)=10$, $(s, b)=5$, $(a, b)=15$, $(a, t)=5$, $(b, t)=10$.
1. Qual o valor do fluxo máximo?
2. Qual o corte mínimo $(A^*, B^*)$?
3. Qual o **Widest Path** de $s$ até $t$ nessa rede?

<details>
<summary>Ver Gabarito Comentado</summary>

1. **Fluxo máximo = 15:**
   - $P_1 = s \to a \to t$ (gargalo 5): $\nu(f) = 5$.
   - $P_2 = s \to a \to b \to t$ (gargalo 5): $\nu(f) = 10$.
   - $P_3 = s \to b \to t$ (gargalo 5): $\nu(f) = 15$.
   - Satura $(s,a)=10/10$ e $(s,b)=5/5$ (e também $(a,t)=5/5$ e $(b,t)=10/10$).
2. **Corte mínimo:** No grafo residual final, de $s$ não sai nenhuma aresta com capacidade residual $> 0$, logo $A^* = \{s\}$ e $B^* = \{a, b, t\}$, com capacidade $c(A^*, B^*) = c(s,a) + c(s,b) = 10 + 5 = 15$. *(Outro corte mínimo igualmente válido seria $A = \{s, a, b\}, B = \{t\}$, também com capacidade $5 + 10 = 15$.)*
3. **Widest Path:** Os caminhos de $s$ a $t$ e seus gargalos são:
   - $s \to a \to t$: $\min(10, 5) = 5$
   - $s \to b \to t$: $\min(5, 10) = 5$
   - $s \to a \to b \to t$: $\min(10, 15, 10) = \mathbf{10}$
   - Logo, o Widest Path é **$s \to a \to b \to t$** com gargalo **10**.

</details>
