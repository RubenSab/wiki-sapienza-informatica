---
updated_at: 2026-12-11T09:22:15.009+01:00
---
Introdotto da Cook e Levin, è uno degli avanzamenti più importanti sulla questione [[P vs NP]].

# Tesi: SAT è [[NP completezza|NP-completo]]

Abbiamo già dimostrato che $\text{SAT} \in \text{NP}$.

Quindi resta da dimostrare che SAT sia completo, ovvero $\forall A \in NP \quad A \leq_{m}^{P} \text{SAT}$, Cioè per ogni stringa accettata dalla [[macchina di Turing (TM)]] $\phi$ è [[soddisfacibilità|soddifacibile]].

Sia $N_{A}$ una TM che decide $A$ in [[complessità temporale|tempo]] $n^{k}-3$ per qualche costante $k$, dove:

- $n$ è la dimensione dell'input,
- $k$ è una costante,
- $-3$ è lì perchè processeremo la stringa in aggiunta a due simboli $\#$ e un simbolo $q$ che denota la posizione della testina sul nastro.

L'idea è creare una formula $\phi$ tale che:

$$
\forall x \in \{0, 1\}^{k}:\quad x \in A \iff N_{A}(x) = \text{ACC} \iff \phi\ \text{è soddisfacibile}
$$

Praticamente $\phi$ da vero se $x$ è nel linguaggio e falso altrimenti.

Pensiamo alla computazione di $N_{A}(x)$ come tabelle nel formato.:

![[Pasted image 20261209092635.png]]

La tabella $T$ rappresenta un'esecuzione di $N_{A}(x)$ avendo fissato le sue scelte non deterministiche: la prima è la [[configurazione#^8f10d6|configurazione]] iniziale e le righe successive seguono dalla precedente in accordo a $\delta_{N_{A}}$ avendo fissato le scelte non deterministiche.

La "finestra" isola la porzione di tabella che cambia in un passo di computazione (se legittimo): è una griglia $3 \times 2$ la cui prima riga è centrata sulla testina e la seconda riga può essere "simbolo simbolo testina" o "testina simbolo simbolo" (in base alla transizione a destra o a sinistra che fa la testina passando all'istante identificato dalla prima riga della finestra alla seconda riga).

La tabella è accettante se contiene una configurazione accettante.

Sia $C = Q \cup \Gamma \cup \{\#\}$. $C$ sono i possibili simboli che possono essere in una cella.

Definiamo le variabili di $\phi$: le sue variabili sono l'[[insieme]] $\overline{X}$ di tutte le $x_{i, j, s}$ tale che $i \in [1,\ n^{k}], j \in [1,\ n^{k}], s \in C$. Però a queste variabili serve un valore: definiamo un assegnamento di $\overline{X}$:
$x_{i, j, s} = \text{vero} \iff T[i, j] = s$.

Rimane da progettare $\phi$ in modo che sia soddisfacibile $\iff$ esiste una tabella accettante.

$$
\phi = \phi_{\text{CELL}} \land \phi_{\text{START}} \land \phi_{\text{MOVE}} \land \phi_{\text{ACC}}
$$

- $\phi_\text{CELL}$: Controlla che tutte le celle abbiano assegnato uno e un solo valore $\forall i, j\ \exists!\ s \quad x_{i, j, s} = \text{vero}$
- $\phi_\text{START}$: Controlla che la prima riga sia una configurazione iniziale $x_{0, 0, \#} = \text{vero} \land x_{0, 1, q_{0}} = \text{vero} \land x_{0, 2, \text{input}_{1}} = \text{vero} \land \ldots \land x_{0, n^{k}, \#} = \text{vero}$
- $\phi_\text{MOVE}$: le finestre sono tutte lecite secondo la funzione di transizione $\delta_{N_{A}}$.
- $\phi_\text{ACC}$: esiste una configurazione che raggiunge $q_{\text{acc}}$,  $\exists i, j \quad x_{i, j, q_\text{acc}} = \text{vero}$.