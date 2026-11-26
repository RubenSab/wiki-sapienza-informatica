---
updated_at: 2026-11-26T15:23:44.208+01:00
---
#todo pag 79
# Definizione

> La **[[logica]] di Hoare** sono [[regola di inferenza|regole di inferenza]] che abbinate a un [[linguaggio di programmazione]] costitutiscono una [[semantica]] *assiomatica* che consente di *dedurre* **triple di Hoare**.

> N.B.: La logica di Hoare è completa.


# Triple di Hoare

$$
\{A\}\ p\ \{B\}
$$

dove $A$ è un'espressione booleana ([[semantica|semanticamente]] sono le **precondizioni**), $p$ è un [[programma]] e $B$ è un'altra espressione booleana (semanticamente sono le **postcondizioni**).

> N.B.: La logica di Hoare non supporta nativamente le variabili locali.

## Esempio

$$
\{x>1\}\ x ::= x+47\ \{x>48\}
$$

# Logica di Hoare sul linguaggio While

Noi la vedremo applicata al **linguaggio While**:

$$
M, N ::= \underset{\text{costante}}{\underbrace{\mathcal{k}}} \mid \underset{\text{variabile}}{\underbrace{x}} \mid N+M \\
A, B ::= \text{true} \mid \text{false} \mid A \implies B \mid A < B \mid M = N \\
p, q ::= \text{skip} \mid p;q \mid x ::= M \mid \text{if}\ B\ \text{then}\ p\ \text{else}\ q \mid \text{while}\ B\ \text{do}\ p
$$

Abbinato agli **assiomi o regole strutturali** ([[regola di inferenza|regole di inferenza]]) (triple valide):

$$
\{A\}\ p\ \{\text{true}\} \\
\{\text{false}\}\ p\ \{B\} \\
\frac{\{A\}\ p\ \{B\} \quad \ldots \quad \{A\}\ p\ \{B_{n}\}}{\{A\}\ p\ \{B_{0} \land B_{1} \land \ldots \land B_{n}\}} \\
$$

Se definissimo la regola dell'OR come

$$
\frac{\{A\}\ p\ \{B_{i}\}}{\{A\}\ p\ \{B_{0} \land B_{1} \land \ldots \land B_{n}\}}
$$

Allora la logica sarebbe corretta, ma **non completa**, perché non potremmo dimostrare la verità di $\{\text{true}\}\ y := 12\ \{x<7 \lor x \geq 7\}$, perché la precondizione $\text{true}$ non da informazioni utili per dimostrare che $y:= 12$ porta alla postcondizione $\{x<7 \lor x \geq 7\}$ Questa regola non va in contraddizione con quelle precedenti, ma è inutile.

> $\{A\}\ p\ \{\text{true}\}$ e $\{\text{false}\}\ p\ \{B\}$ sono **duali**. Cosa significa duale? Intuitivamente, il true è l'anti-false, l'or è l'anti-and e il per ogni è l'anti-esiste.

Per avere l'or bisogna costruire l'anti-and.

Regola **Weakening**:

$$
\frac{\{A\}\ p\ \{C\} \quad C \implies B}{\{A\}\ p\ \{B\}}
$$

La duale della Weakening è la **Strenghtening**:

$$
\frac{\{C\}\ p\ \{B\} \quad A \implies C}{\{A\}\ p\ \{B\}}
$$

Regola **OR**:

$$
\frac{\{A_{0}\}\ p\ \{B\} \quad \ldots \quad \{A_{n}\}\ p\ \{B\}}{\{A_{0} \land A_{1} \land \ldots \land A_{n}\}\ p\ \{B\}}
$$

## Altre regole

$$
\{A\}\ \text{skip}\ \{A\}
$$

#todo