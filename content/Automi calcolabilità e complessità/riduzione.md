---
updated_at: 2026-12-09T08:38:57.564+01:00
---
È un modo per dimostrare che alcuni linguaggi non sono [[macchina di Turing (TM)|Turing riconoscibili/decidibili]].

Consideriamo le $TM$ che calcolano [[funzione|funzioni]] (input $\langle f, w \rangle$ su nastro, calcolo della funzione nell'esecuzione, output $f(w)$ su un nastro qualsiasi).

> $f:\ \Sigma^{\star} \to \Sigma^{\star}$ è [[calcolabilità|calcolabile]] se $\exists\ \text{TM}\ \text{t.c.}\ \forall w \in \Sigma^{\star}\ M$ si ferma con $f(w)$ sul nastro.

> Un [[linguaggio]] $A$ è riducibile mediante una funzione al linguaggio $B$ (si denota con $A \leq_{m} B$, $m$ sta per [[applicazione|mapping]]) se $\exists f:\ \Sigma^{\star} \to \Sigma^{\star}\ \text{t.c.}\ \forall w \in A \iff f(w) \in B$. Le [[cardinalità]] degli [[insieme|insiemi]] $A$ e $B$ possono differire perchè la mappa non è [[applicazione biiettiva o biiezione|biunivoca]].

> Siano $A,\ B$ linguaggi. Diciamo che $A$è riducibile polinomialmente mediante una funzione a $B$ e si denota $A \leq_{m}^{P} B$ se $\exists R \in \text{TM}$ con [[complessità]] di tempo polinomiale tale che:

$$
\forall x \in \{0, 1\}^{k} \quad x \in A \iff R(x) \in B
$$

# Teorema $A \leq_{m}^{P} B \land B \in P \implies A \in P$

> Se $A \leq_{m}^{P} B$ e $B \in P$, allora $A \in P$.

Dimostrazione:

Data una [[macchina di Turing (TM)]] con [[classe P (Polynomial time)|tempo polinomiale]] $M_{B}$ tale che $L(M_{B}) = B$ la TM $M_{A}(x) = M_{B}(R(x))$ ha tempo polinomiale e inoltre $\forall x \in \{0, 1\}^{k},\ x \in A \iff R(x) \in B \iff M_{B}(R(x)) = \text{ACC} \iff M_{A}(x) = \text{ACC}$.

# Teorema $A \leq_{m}^{NP} B \land B \in NP \implies A \in NP$

Dimostrazione:

Come prima, ma stavolta basta considerare una TM non deterministica $N_{B}$ decisore polinomiale di $B$ e $N_{A}(x) = N_{B}(R(x))$.