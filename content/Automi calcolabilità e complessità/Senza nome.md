---
updated_at: 2026-12-11T09:12:45.124+01:00
---
#todo 

Abbiamo dimostrato che SAT è [[NP completezza|NP completo]].

In realtà anche 3-SAT è NP completo: questo richiese un'analisi più accurata della [[riduzione]] di [[teorema di Cook Levin|Cook Levin]] per mostrare che fornisce una formula 3-SAT.

Ovviamente, anche CIRCUIT-SAT è NP completo.

Consideriamo altri esempi:

- CLIQUE = $\{\langle G, k \rangle:\ G=(V,E)\ \text{con k-clique}\}$ (clique = sottoporzioni di [[grafo]] completamente connesse) Pure questo è NP-completo.
- $\text{3-COL}=\{\langle G \rangle:\ G=(V, E)\ \text{è 3 colorabile}\}$. Pure questo è NP-completo. Anche 4-COL.

# Teorema $\text{SAT} \leq_{m}^{P} \text{CLIQUE}$. Quindi CLIQUE è NP-completo

Infatti $\forall L \in NP \quad L \leq_{m}^{P} \text{3SAT} \leq_{m}^{P} \text{CLIQUE}$, ovvero $L \leq_{m}^{P} \text{CLIQUE}$.

Sia $\phi$ una for,ula con $k$ clausole:

$$
\phi = (a_{1} \lor b_{1} \lor c_{1}) \lor \ldots \lor (a_{k} \lor b_{k} \lor c_{k})
$$

Costruiamo la riduzione $f: \Sigma^{\star} \dashv \Sigma^{\star}$ computabile in [[complessità temporale|tempo polinomiale]] tale che $\forall \phi:\ \phi \in \text{3SAT} \iff f(\phi) \in \text{CLIQUE}$. Ovviamente $f(\phi) = \langle G, k \rangle$.

Il grafo: I nodi sono le variabili $x_{1}, x_{2}, x_{3}, \ldots$ e $\overline{x_{1}}, \overline{x_{2}}, \overline{x_{3}}, \ldots$. Creo un nodo per ogni letterale e  organizzo i nodi di $k$ tuple $t_{1}, \ldots, t_{k}$ corrispondenti alle clausole.

Metto tutti gli archi tranne:

- gli archi tra nodi della stessa tupla,
- niente archi tra $x$ e $\overline{x}$

Esempio: $\phi = (x_{1} \lor x_{2} \lor  x_{1}) \land (\overline{x_{1}} \lor \overline{x_{2}} \lor \overline{x_{2}}) \land (\overline{x_{1}} \lor x_{2} \lor  x_{2})$

![[Drawing 2026-12-11 08.45.16.excalidraw.png]]

Devo dimostrare che $\phi$ soddisfacibile $\iff$ $G$ contiene K-CLIQUE.

Supponiamo $\phi$ soddisfacibile. Allora c'è almeno un letterale vero in ogni clausola. Selezioniamo il nodo corrispondente in ogni tupla e affermo che questa sia una K-CLIQUE. Perché? Non lo sarebbe solo se una tupla seleziono $x$ e in un'altra $\overline{x}$, ma questo è impossibile perché solo uno tra $x$ e $\overline{x}$ può essere vero.

D'altra parte, sia $G$ tale che contiene K-CLIQUE. Tutti i nodi della clique appartengono a tuple diverse.

Tutti i nodi della CLIQUE appartengono a tuple diverse, quindi ciascuna tupla contiene un nodo della clique. Assegno le variabili in modo che ogni letterale che corrisponde a un nodo della clique risulti vero.

Questo è possibile perché nodi con etichetta complementare non sono connessi. Facendo questo assegnamento non vado mai in contraddizione.

$$\square$$

Esempio di assegnamento: $x_{1} = F, x_{2} = V$

![[Drawing 2026-12-11 09.10.42.excalidraw]]