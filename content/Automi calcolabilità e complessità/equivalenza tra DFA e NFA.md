---
updated_at: 2026-11-25T10:59:54.050+01:00
---
> Due [[automa|automi]] si dicono **equivalenti** se riconoscono lo stesso [[linguaggio]].

> Teorema: I [[automa deterministico a stati finiti (DFA)|DFA]] e i [[automa non deterministico a stati finiti (NFA)|NFA]] riconoscono gli stessi [[linguaggio|linguaggi]], cioè i [[linguaggio regolare|linguaggi regolari]]. $\mathcal{L}(DFA) = \mathcal{L}(NFA) = \text{REG}$

**Dimostrazione**:

1. Banalmente $\mathcal{L}(DFA) \subseteq \mathcal{L}(NFA)$ perchè, per definizione, un DFA è un caso speciale di un NFA.
2. Ora bisogna dimostrare $\mathcal{L}(NFA) \subseteq \mathcal{L}(DFA)$.
	1. Sia $N = (Q_{N}, \Sigma, \delta_{N}, q_{0}^{N}, F_{N})$ un NFA tale che $L(N) = A$. Devo mostrare che esiste un DFA $M$ tale che $L(M) = A$.
	   Per costruire il DFA $M$ bisogna unire tutti i possibili cammini di computazione esplorati dal NFA $N$ in un singolo DFA.
	2. Quindi $Q_{M} = \mathcal{P}(Q_{N})$, cioè quando $Q_{N}$ sta in più stati contemporaneamente, $Q_{M}$ è in uno solo stato $\in \mathcal{P}(Q_{N})$. Ogni elemento di questo [[insieme]] ([[insieme delle parti|delle parti]]) rappresenta più stati di $Q_{N}$ allo stesso tempo.
	3. Definiamo i componenti della tupla di $M$ che ci mancano:
		1. $q_{0}$: Per lo stato iniziale vale $q_{0}^{M} = \{q_{0}^{N}\}$.
		2. $F_{M}$: Quand'è che $N$ accetta una stringa? Quando almeno uno dei suoi cammini la accetta. Di conseguenza, $M$ deve accettare una stringa quando almeno uno dei cammini di $N$ la accetta.
		   $F_{M} = \{R \in Q_{M}:\ R \cap F_{N} \neq \emptyset\}$ (cioè $R$ contiene almeno uno stato finale di $F_{N}$).
		3. $\delta_{M}:$ la [[funzione]] di transizione deve essere definita come $\delta_{M}:\ Q_{M} \times \Sigma \to Q_{M}$. Inoltre ogni stato di $N$ contenuto all'interno di uno stato di $M$ deve puntare all'insieme dato dall'unione di tutti gli stati di $N$ raggiungibili da esso, cioè $\delta_{M}(R, a) = \bigcup_{r \in R} \delta_{N}(r, a)$.
	4. Aggiungiamo gli $\varepsilon$-archi. Cosa cambia? (nota: $E(\text{stato})$ è l'insieme di stati di $N$ raggiungibili tramite 0 o più $\varepsilon$ archi).
		1. Definiamo $q_{0}' = E(\{q_{0}^{N}\})$.
		2. Definiamo $\delta_{M}'(R, a) = \bigcup_{r \in R} E(\delta_{N}(r, a))$
	5. Abbiamo ottenuto il DFA
	   $$
	   M = \left(Q_{M} = \mathcal{P}(Q_{N}),\quad \Sigma,\quad \delta'_{M} = \bigcup_{r \in R} E(\delta_{N}(r, a)),\quad q_{0}^{M} = E(\{q_{0}^{N}\}),\quad F_{M} = \{R \in Q_{M}:\ R \cap F_{N} \neq \emptyset\}\right)
	   $$
	   Equivalente al NFA $M$.
# Esercizio



![[Pasted image 20261002082023.png]]

## 1. Definizione degli stati $Q_{m}$

$$
\quad Q_{m} = \{q_{\emptyset},\ q_{\{1\}},\ q_{\{2\}},\ q_{\{3\}},\ q_{\{1, 2\}},\ q_{\{2, 3\}},\ q_{\{1, 3\}},\ q_{\{1, 2, 3\}}\}
$$

## 2. Definizione dello stato iniziale $q_{0}^{M}$

$$
q_{0}^{M} = q_{1, 3}
$$

## 3. Definizione degli stati finali $F_{M}$

$$
F_{M} = \{q_{\{1\}},\ q_{\{1, 2\}},\ q_{\{1, 3\}},\ q_{\{1, 2, 3\}}\}
$$

## 4. Definizione della funzione di transizione $S_{M}$

$$
S_{M}:\quad Q_{M} \times \Sigma \to Q_{M}
$$

Considero i diversi casi:

- Nello stato $q_{1}$:
	- se $N$ legge $b$ può transitare in $q_{2}$, cioè $S_{M}(q_{\{1\}}, b) = q_{\{2\}}$.
	- se $N$ legge $a$ va in uno stato pozzo, cioè $S_{M}(q_{\{1\}}, a) = q_{\emptyset}$.
- Nello stato $q_{2}$:
	- se $N$ legge $a$ può transitare in $q_{2}$ e $q_{3}$, cioè $S_{M}(q_{\{2\}}, a) = q_{\{2, 3\}}$.
	- se $N$ legge $b$ può transitare in $q_{3}$, cioè $S_{M}(q_{\{2\}}, b) = q_{\{3\}}$.
- Nello stato $q_{3}$:
	- se $N$ legge $a$ può transitare in $q_{1}$, cioè $S_{M}(q_{\{3\}}, a) = q_{\{1, 3\}}$. Nell'insieme c'è anche $q_{3}$ perché si prende immediatamente l'$\varepsilon$-arco da $q_{1}$.
	- se $N$ legge $b$ va in uno stato pozzo, cioè $S_{M}(q_{\{1\}}, b) = q_{\emptyset}$.

> N.B.: Per un qualsiasi stato $q_{n}$ si deve **MAI** definire $S_{M}(q_{n}, \varepsilon)$, ma accorpare la destinazione dell'$\varepsilon$-arco nella $S_{M}$ degli altri input, cioè $S_{M}(q_{n}, \text{input}_{k})$.

## Disegno del DFA $M$

![[Pasted image 20261002085242.png]]