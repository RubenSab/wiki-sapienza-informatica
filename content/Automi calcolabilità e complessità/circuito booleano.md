---
updated_at: 2026-12-02T12:26:04.006+01:00
---
 > Un **circuito [[algebra di Boole|booleano]]** è un [[grafo|DAG]] i cui nodi sono le [[porte logiche]] e gli archi sono le connessioni. Il fan-in (grado entrante) e il fan-out (grado uscente) di ogni nodo sono arbitrari.

A noi interressano i circuiti $C:\ \{0, 1\}^{n} \to \{0, 1\}$

> Le **variabili** sono $A, B,$ etc.

> I **letterali** sono variabili ($A$) o variabili negate ($\neg A$).

> N.B.: I circuiti sono un modello di computazione limitato che opera su input di **lunghezza fissa**.

Rappresentazione: $\langle C \rangle$ sarebbe la [[funzioni di codifica e decodifica|codifica]] del circuito. La [[complessità]] si misura in funzione del numero di variabili $n$ e di porte $m$. Ovviamente $n \leq m \leq | \langle C \rangle |$.

Per descrivere il circuito ho bisogno di $\geq 1$ bit per gate.

# Circuit-eval (valutazione del circuito)

> Per un determinato circuito $C$ e un determinato input $x$ adatto per il circuito $C$, il problema **Circuit-eval** corrisponde a controllare se $\langle C, x \rangle$ appartiene al [[linguaggio]]
> $\{\langle C, x\rangle:\ C(x)=T\}$.

Ovviamente Circuit-eval $\in$ [[classe P (Polynomial time)]]

# Circuit-sat ([[soddisfacibilità]] del circuito)

> Corrisponde a controllare se un determinato circuito $C$ è soddisfacibile, cioè se esiste un input $x$, per cui $C(x)=T$, ovvero $\{\langle C \rangle:\ \exists x \in \{0, 1\}^{n}\ \text{t.c.}\ C(x)=T\}$

Ovviamente Circuit-sat $\in$ [[classe EXP (EXPonential time)]] perché ci sono al più $2^{n}$ assegnazioni e controllare una richiede tempo polinomiale.

Intuitivamente anche Circuit-sat $\in$ [[classe NP (Non Polynomial time)]], ma non sappiamo ancora se Circuit-sat $\in$ P. Se e solo se lo fosse, allora [[P vs NP|P sarebbe uguale a NP]].

Alcuni sottocasi:

## Formula-sat

> Come per Circuit-sat ma $C$ è un *caso specifico* di un circuito booleano, cioè una **formula** (fan-out = 1 per ogni porta logica).

## CNF-sat

> Come per Formula-sat ma $C$ è composta da tante *clausole* in $\land$ con ogni clausola di soli $\lor$ ([[espressioni booleane#^e74b60|forma canonica POS]]).

## K-sat

> Come per CNF-sat ma le clausole di $C$ hanno una lunghezza massima (numero di letterali) $K$.

- $\text{3SAT} \in \text{EXP}, \text{NP}$
- $\text{3SAT} \in P \iff \text{P} = \text{NP}$
- $\text{2SAT} \in P$

### Dimostrazione che $\text{2SAT} \in P$

> N.B.: Nonostate le formule siano casi specifici dei circuiti booleani **che non hanno cicli** per definizione, esse si possono trasformare in grafi di implicazioni **che possono avere cicli**.

Sia $\phi(X_{1}, \ldots, X_{n})$ una formula con $n$ uguale al numero di variabili distinte, $m$ di clausole e $z$ di *occorrenze* di letterali in tutta la formula.

L'idea è che posso trasformare ogni formula $\phi$ in un *grafo di implicazioni*, in cui gli **archi** sono $E = \{(a, b) \in E \mid a \implies b\}$.

Dato che ogni clausola $X \lor Y$ può essere trasformata nei due seguenti modi equivalenti,

$$
X \lor Y \quad \equiv \quad \overline{X} \implies Y \quad \equiv \quad \overline{Y} \implies X
$$

allora aggiungiamo sempre entrambi gli archi $\overline{X}Y$ e $\overline{Y}X$, dato che di fatto entrambi esistono.

I **vertici** del grafo di implicazioni sono i letterali $(X_{1}, \overline{X_{1}}, \ldots, X_{n}, \overline{X_{n}})$.

Esempio: la formula $(\overline{X} \lor Y) \land (\overline{Y} \lor Z) \land (X \lor \overline{Z}) \land (Y \lor Z)$ si trasforma nel grafo di implicazioni:

![[Pasted image 20261202091505.png]]

### Lemma

> $\phi$ è soddisfacibile se e solo se nessuna [[grafo#^a11a4b|componente fortemente connessa]] del suo grafo di implicazioni contiene una variabile e la sua negazione.

#### Parte se: se $\phi$ è soddisfacibile allora nessuna SSC del suo grafo di implicazioni contiene una variabile e la sua negazione.

Ricordiamo che fortemente connessa significa che ogni suo vertice è raggiungibile a partire da qualsiasi altro suo vertice.

Sia $\phi$ soddisfacibile e sia $(a,b)$ un arco in $G$.

*Osservazione*: Se $a = T$ allora anche $b = T$; questo perché l'arco $ab$ corrisponde alla clausola $\overline{a} \lor b$.

Ma allora, per ogni letterale $x$, se esiste un cammino $x \to \overline{x}$ allora $x = F$. (Questo perché $x = T$ implica (usando *Osservazione*) $\overline{x} = T$ ovvero $x=F$, quindi ci sarebbe una contraddizione altrimenti).

Analogamente se c'è un cammino $\overline{x} \to x$ allora $\overline{x} = F$

Pertanto se $\phi$ è soddisfacibile, allora per nessun letterale ci possono essere entrambi i cammini $x \to \overline{x}$ e $\overline{x} \to x$.

Ovvero nessuna SSC contiene sia $x$ che il suo negato.

#### Parte solo se: se nessuna SSC del suo grafo di implicazioni contiene una variabile e la sua negazione, allora $\phi$ è soddisfacibile.

Assumiamo che nessuna componente strettamente connessa contenga $x$ e $\overline{x}$ per ogni variabile.

Troviamo assegnamento:

- Dato $G$, consideriamo le componenti fortemente connesse $C_{1}, C_{2}, C_{3},\ldots$ come nodi (grafo condensato), poi [[ordinamento topologico|ordiniamoli topologicamente]], che è fattibile in tempo $O(|V|+|E|)$.
- Per ogni $x$ impongo $x=T \iff$ se appare dopo di $\overline{x}$. altrimenti $x=F$.

Claim: per nessun arco $ab \in G$ abbiamo che $a = T$ e $b=F$.

Osserviamo però che questo implica il lemma, perché se ci fosse la clausola $x\lor y\ \text{t.c.}\ x=y=F$ allora avremmo l'arco $\overline{x}y\ \text{t.c.}\ \overline{x}=T\ \land y = F$.

Dimostrazione claim: supponiamo per assurdo che il claim sia falso e quindi sia $ab$ un arco tale che $a=T$ e $b=F$.

Supponiamo che $a$ compaia nella componente $c_{i}$. Siccome c'è l'arco $ab$, allora per la definizione di arco, nella formula c'è la clausola $\overline{a} \lor b$ che ha generato anche l'arco $\overline{b}\overline{a}$.

Pertanto, se $a=T$, $\overline{a} = F$, allora $\overline{a}$ appare prima di $C_{i}$, ovvero appartiene a $C_{j}$ con $j < i$.

Analogamente, siccome $b=F$, il vertice $\overline{b}$ appare in una componente successiva a $C_{i}$ nell'ordinamento topologico, ovvero appartiene a $C_{k}$ tale che $k > i > j$. Ma allora l'arco $\overline{b}\overline{a}$ connette $C_{k}$ a $C_{i}$, contraddicendo l'ordine topologico.

$$
\square
$$