---
updated_at: 2026-11-27T10:36:27.349+01:00
---
# Venturi ([[Automi calcolabilità e complessità]])

> Sia $M$ una [[macchina di Turing (TM)]] decisore. La [[complessità]] di tempo di $M$ è una [[funzione]] $t_{M}:\ \mathbb{N} \to \mathbb{N}\ \text{t.c.}\ t_{M}(n)= \underset{|x|=n}{\max}(\#\ \text{passi richiesti da}\ M(x))$, dove la stringa $x$ è l'input della TM.

Caso peggiore: massimo numero di passi per ogni $x$ di lunghezza $n$.

## Complessità di tempo per le varie TM

- Una TM $M'$, con complessità $t_{M'}$, che simula una **TM $M$ che può fare $\{L, R, S\}$** (con $S_{M} = L_{M'} + R_{M'}$), nel caso peggiore ha il doppio della complessità di $M$ (cioè $t_{M'} = 2(t_{M})$).
- Una TM $M'$, con complessità $t_{M'}$, che simula una **TM $M$ multinastro con $k$ nastri**, nel caso peggiore ha complessità $t_{M'} = O(t_{M}^{2}(n))$.
  Dimostrazione:
  Fase 1: La TM $M$ ci mette $O(n)$ per inizializzare la configurazione su tutti i nastri.
  Fase 2: Scansiono il nastro per capire dove puntano le testine e aggiorno il nastro di conseguenza. Perciò un passo di $M$ richiede in $M'$ una scansione. Quanto è lungo in nastro.
  Se $M$ ha tempo $t_{M}(n)$ i suoi nastri possono contenere al più $t_{M}(n)$ simboli. Quindi la lunghezza del nastro di $M'$ è $O(t_{M}(n))$.
  Ma allora per $t_{M}(n)$ passi $M'$ richiede $O(t^{2}_{M}(n))$. C'è anche il fattore iniziale $O(n)$, che è trascurabile perché $O(n) < O(t^{2}_{M}(n))$.

## Teorema di Hennes

> Ogni TM a nastro singolo richiede $\Omega(N^{2})$ tempo per PALINDROMES.

Questo ci dice che per gli algoritmi il modello di TM può fare la differenza. Per la complessità no.

## DTIME

> Il **Decision TIME** $\text{DTIME}(t(n))$ è l'[[insieme]] di tutti i linguaggi decidibili in al più $O(t(n))$ passi, cioé $\text{DTIME}(t(n)) = \{L \subseteq \Sigma^{\star}:\ \exists M \in \text{TM che decide L in}\ O(t(n))\}$ passi.

Ad esempio $\text{PALINDROMES} \in \text{DTIME}(n^{2})$ (e non $\notin \text{DTIME}(n)$).

## Classi di complessità temporale

> $\text{DTIME}$ permette di definire **classi di complessità**, come $P$ e $NP$.

- [[classe P (Polynomial time)]]
- [[classe EXP (EXPonential time)]]
- [[classe NP (Non Polynomial time)]]

I linguaggi che ci interessano sono:

- puzzle con tante soluzioni possibili.
- è possibile verificare in modo efficiente una soluzione candidata è corretta (classe NP).
- In tempo esponenziale posso trovare una soluzione usando la forza bruta (ovvero questi problemi sono in EXP).
- talvolta, sorprendentemente, in realtà questi problemi sono in $P$.

Vediamo diversi esempi di problema:

1. $\text{PATH} = \{\langle G, s, t\rangle:\ G=(V,E), s \in V, t \in V,\ \exists s \rightsquigarrow t\}$ ([[grafo#^3d7dec|cammini minimi]])
   Per verificarlo, basta verificare (in $O(m)$) che $v_{0}=s,\ v_{l}=t,\ (v_{i}, v_{i+1}) \in E$. (Quindi $\text{PATH} \in NP$)
   Inoltre, banalmente $\text{PATH} \in \text{EXP}$ perché $l \leq n$ e quindi ci sono al più $n^{n}=2^{n\log{n}}$ cammini.
   "Sorprendentemente", $\text{PATH}$ è anche in $P$. Idea implementativa: Marco $s$ come raggiungibile da se stesso. $\forall (u, v) \in E$ ripeto: se $u$ marcato e $v$ no, allora marco $v$. Mi fermo quando non marco più niente. Alla fine ottengo tutti i nodi raggiungibili da $s$, e se c'è $t$ allora accetto.
   Tempo: $O(n \cdot m) = O(n^{3}),\ m=|E|,\ n=|V|$
2. [[algoritmo per la 2-colorazione dei grafi|2-colorazione dei grafi]] $\text{2COL} = \{\langle G\rangle:\ G=(V,E),\ G\ \text{è 2 colorabile}\}$. Per gli stessi motivi dell'esempio precedente, $\text{2COL} \in P \land \text{2COL} \in EXP \land \text{2COL} \in NP$.
3. E la 3-colorazione? Anche quì $\text{3COL} \in \text{EXP} \land \text{3COL} \in \text{NP}$, ma non si sà se $\text{3COL} \in P$, ma se $\text{3COL}$ sarebbe in $P$ allora [[P vs NP|P sarebbe in NP]].
4. $\text{CLIQUE} = \{\langle G \rangle:\ G=(V,E) \land \triangle \in G\}$. Il numero di triangoli nel grafo è nell'ordine di $O(n^{3})$, quindi $\text{CLIQUE} \in P$.
   Controllare che tre vertici formino un triangolo è $O(1)$, quindi $\text{CLIQUE} \in NP$.
   Nessuno sa se se $\text{CLIQUE} \in \text{DTIME}(n^{2})$.
5. $\text{K-CLIQUE} \in \text{EXP}$, ma non sappiamo se $\in P$.

---

# Monti ([[introduzione agli algoritmi]])

> È la misura che quantifica con la notazione [[notazione asintotica]] il tempo che l'esecuzione di un [[algoritmo]] impiega indipendentemente dalla macchina su cui è implementato.

- [[complessità delle operazioni più comuni in Python]]
- [[esempi di algoritmi con diversa complessità]]