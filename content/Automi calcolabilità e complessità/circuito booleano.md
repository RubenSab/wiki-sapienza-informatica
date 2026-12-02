---
updated_at: 2026-12-02T10:25:39.722+01:00
---
> Un **circuito [[algebra di Boole|booleano]]** è un [[grafo|DAG]] i cui nodi sono le [[porte logiche]] e gli archi sono le connessioni. Il fan-in (grado entrante) e il fan-out (grado uscente) di ogni nodo sono arbitrari.

A noi interressano i circuiti $C:\ \{0, 1\}^{n} \to \{0, 1\}$

> I **letterali** sono lettere come $A$ che possono assumere valori $T$ o $F$.

> Le **variabili** sono composizioni di letterali, come $A \lor B$.

> N.B.: I circuiti sono un modello di computazione limitato che opera su input di **lunghezza fissa**.

Rappresentazione: $\langle C \rangle$ sarebbe la [[funzioni di codifica e decodifica|codifica]] del circuito. La [[complessità]] si misura in funzione del numero di variabili $n$ e di porte $m$. Ovviamente $n \leq m \leq | \langle C \rangle |$.

Per descrivere il circuito ho bisogno di $\geq 1$ bit per gate.

# Circuit-eval

> Per un determinato circuito $C$ e un determinato input $x$ adatto per il circuito $C$, il problema **Circuit-eval** corrisponde a controllare se $\langle C, x \rangle$ appartiene al [[linguaggio]]
> $\{\langle C, x\rangle:\ C(x)=T\}$.

Ovviamente Circuit-eval $\in$ [[classe P (Polynomial time)]]

# Circuit-sat

> Corrisponde a controllare se un determinato circuito $C$ è soddisfacibile, cioè se esiste un input $x$, per cui $C(x)=T$, ovvero $\{\langle C \rangle:\ \exists x \in \{0, 1\}^{n}\ \text{t.c.}\ C(x)=T\}$

Ovviamente Circuit-sat $\in$ [[classe EXP (EXPonential time)]] perché ci sono al più $2^{n}$ assegnazioni e controllare una richiede tempo polinomiale.

Intuitivamente anche Circuit-sat $\in$ [[classe NP (Non Polynomial time)]], ma non sappiamo ancora se Circuit-sat $\in$ P. Se e solo se lo fosse, allora [[P vs NP|P sarebbe uguale a NP]].

Alcuni sottocasi:

## Formula-sat

> Come per Circuit-sat ma $C$ è una **formula** (fan-out = 1 per ogni porta logica).

## CNF-sat

> Come per Formula-sat ma $C$ è composta da tante *clausole* in $\land$ con ogni clausola di soli $\lor$ ([[espressioni booleane#^e74b60|forma canonica POS]]).

## K-sat

> Come per CNF-sat ma le clausole di $C$ hanno una lunghezza massima (numero di letterali) $K$.

- $\text{3SAT} \in \text{EXP}, \text{NP}$
- $\text{3SAT} \in P \iff \text{P} = \text{NP}$
- $\text{2SAT} \in P$

### Dimostrazione che $\text{2SAT} \in P$

Sia $\phi(x_{1}, \ldots, x_{n})$ una formula con $n$ uguale al numero di variabili, $m$ di clausole e $z$ di letterali.

L'idea è per che ogni $\phi$ posso definire un grafo diretto usando la logica:

$$
X \lor Y \equiv \overline{X} \implies Y \equiv \overline{Y} \implies X
$$

> N.B.: A quanto pare la "freccetta" tra i nodi è l'implicazione: $E = \{(a, b) \in E \mid a \to b\}$.

Definiamo un grafo orientato: vertici $(x_{1}, \overline{x_{1}}, \ldots, x_{n}, \overline{x_{n}})$ (perché non abbiamo il not, abbiamo solo gli archi "implica") e per ogni clausola $x \lor y$ aggiungiamo archi $\overline{x}y$ e $\overline{y}x$.

Esempio:

$$
(\overline{X} \lor Y) \land (\overline{Y} \lor Z) \land (X \lor \overline{Z}) \land (Y \lor Z)
$$

![[Pasted image 20261202091505.png]]

> N.B.: Questo non è un circuito booleano perché ha i cicli, ma è un grafo di implicazioni.

### Lemma

$\phi$ è soddisfacibile se e solo se nessuna [[grafo#^a11a4b|componente fortemente connessa]] contiene una variabile e la sua negata.

#### $\implies$

una variabile e la sua negata.

Dimostrazione:

Fortemente connessa $\equiv$ ogni vertice raggiungibile a partire da qualsiasi altro vertice.

Sia $\phi$ soddisfacibile e la sua $ab$ un arco in $G$.

Osservazione: Se $a = T$ allora anche $b = T$; questo perché l'arco $ab$ corrisponde alla clausola $\overline{a} \lor b$.

Ma allora, per ogni letterale $x$ se c'è un cammino $x \to \overline{x}$ allora $x = F$. (Questo perché $x = T$ implica usando Osservazione $\overline{x} = T$ ovvero $x=F$, quindi contraddizione).

Analogamente se c'è un cammino $\overline{x} \to x$ allora $\overline{x} = F$

Pertanto se $\phi$ è soddisfacibile per nessun letterale ci possono essere entrambi i cammini $x \to \overline{x}$ e $\overline{x} \to x$.

Ovvero nessuna componento fortemente connessa contiene sia $x$ che il suo negato.

#### $\Longleftarrow$

Assumiamo che nessuna componente strettamente connessa contenga $x$ e $\overline{x}$ per ogni $x$.

Troviamo assegnamento:

- Dato $G$ ordiniamo topologicamente le componenti fortemente connesse $C_{1}, C_{2}, C_{3},\ldots$, fattibile in tempo $O(|V|+|E|)$.
- Per ogni $x$ impongo $x=T \iff$ se appare dopo di $\overline{x}$. altrimenti $x=F$.

Affermazione finale: per nessun arco $ab \in G$ abbiamo che $a = T$ e $b=F$.

Osserviamo però che questo implica il lemma, perché se ci fosse la clausola $x\lor y\ \text{t.c.}\ x=y=F$ allora avremmo l'arco $\overline{x}y\ \text{t.c.}\ \overline{x}=T\ \land y = F$.

Dimostrazione affermazione: supponiamo affermazione falsa e quindi sia $ab$ arco tale che $a=T$ e $b=F$.

Supponiamo che $a$ compaia nella componente $c_{i}$. Siccome c'è $ab$ arco, nella formula c'è la clausola $\overline{a} \lor b$ che ha generato anche l'arco $\overline{b}\overline{a}$.

Pertanto, se $a=T$, $\overline{a} = F$ e $\overline{a}$ appare prima di $C_{i}$, ovvero appartiene a $C_{j}$ con $j < i$.

> The **WORST** *proof* **EVER**???

Analogamente, siccome $b=F$, il verticce $\overline{b}$ appare DOPO $C_{i}$, ovvero appartiene a $C_{k}$ tale che $k > i > j$. Ma allora l'arco $\overline{b}\overline{a}$ connette $C_{k}$ a $C_{i}$ e contraddice l'ordine topologico.

> **ALL** in *his* **HEAD**???

> Our **PROOFS** are **ENLARGING**???