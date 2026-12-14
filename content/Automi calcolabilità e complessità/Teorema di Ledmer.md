---
updated_at: 2026-12-11T10:34:20.710+01:00
---

> Assumendo $P \neq NP$, $\exists L$ tale che $L \notin P$ e $L$ non è [[NP completezza|NP completo]]. D'altra parte, se $P = NP$, allora (1) $NP = \text{NP-completo}$, (2) $\text{EXP} = \text{NEXP}$ e (3) Dato $L \in NP$ esiste una [[macchina di Turing (TM)]] [[classe P (Polynomial time)|polinomiale]] che trova un certificato $y$ per $x \in L$.

La dimostrazione è così complicata che non la vediamo nel dettaglio.

# Punti della dimostrazione

- Sia $A \in NP$, ( $A \neq \emptyset$ e $A \neq \Sigma^{\star}$) dimostro che $A$ è [[NP completezza|NP completo]], ovvero
  $\forall L \in NP \quad L \leq_{m}^{P} A$. Siccome $A \neq \emptyset,\ \Sigma^{\star}$ allora $\exists x_{\text{YES}},\ x_{\text{NO}}$ tale che $x_{\text{YES}} \in A$ ma $x_{\text{NO}} \notin A$.
- Considero la seguente [[riduzione]] $R$:
	- dato $x$, $R$ usa la TM deterministica per decidere $x \in L$ in tempo polinomiale.
	- Se la TM accetta, $R$ ritorna $x_{\text{YES}}$, altrimenti $x_{\text{NO}}$.
	  Ovviamente, $\forall x, x \in L \iff R(x) \in A$.
- La prova usa il *padding argument*: una tecnica per dimostrare che se vale l'uguaglianza tra due classi di complessità, allora ciò si trasla in classi di complessità più grandi.
  Sia $P = NP$. Mostriamo $NEXP \subseteq EXP$. (L'altra direzione è banale). Sia $L \in NEXP$ e mostriamo $L \in EXP$. Ci dobbiamo sbarazzare del [[non determinismo]]. Per farlo, useremo [[P vs NP|P = NP]]. Sia $N$ una NTM che decide $L$ in tempo [[classe EXP (EXPonential time)|esponenziale]] $2^{n^{k}}$ per una costante $k$. Consideriamo il [[linguaggio]]: $L_{\text{PAD}} = \{x\#1^{2^{{|x|}^k}}:\ x\in L\}\}$.
  Osservazione: per $y \in L_{\text{PAD}},\ |y|=m=n+1+2^{n^{k}}$, dove $n=|x|$. Quindi $m \geq 2^{n ^{k}}$.
- Mostriamo $L_\text{PAD} \in NP$. Poi usiamo questo fatto insieme a $P = NP$ per dimostrare che $L \in \text{EXP}$.
	- Per dimostrare $L_\text{PAD} \in NP$ definiamo una NTM $N'$ che prova a decidere $L_\text{PAD}$:
		- Dato $y$ con $|y| < m$, controlla che abbia la forma $y=x \# 1^{2^{{|x|}^{k}}}$. Questo richiede tempo deterministico $O(m)$.
		- Altrimenti lancia $N$ su $x$ e accetta $\iff$ $N$ accetta. Inoltre $N(x)$ richiede tempo $2^{n^{k}} \leq m$.
		  Pertanto, basta tempo $O(m)$.
- Chiaramente $x \in \text{LPAD} \iff N'\ \text{accetta}\ y$, ma $NP = P$, pertanto $\text{L}_\text{PAD} \in P$. Sia $M$ una TM deterministica che decide $L_\text{PAD}$ in tempo polinomiale.
- Dimostramo $L \in \text{EXP}$, ovvero definiamo una TM deterministica per decidere $L$.
	- Su input $x$, forma la stringa $y = x\#1^{2^{{|x|}^k}}$, il che richiede tempo $O(x\#1^{2^{{|x|}^k}})$ deterministico.
	- Poi lancia $M$ su $y$ e accetta $\iff$ $M$ accetta $y$. Ci mette tempo $\text{poly}(m)$, equivalente a $O(2^{n^{k}})^{O(1)}$, ovvero esponenziale in $n$.
- Vediamolo (cosa??? 🥀) prima per SAT. Sia $P=NP$, allora $SAT \in P$, ovvero esiste TM $M$ di tempo polinomiale tale che $M(\phi) = \text{ACC} \iff \phi$ soddisfacibile.
	- Troviamo un assegnamento $x_{1}, \ldots, x_{n}$: Fissiamo $x_{1} = 0$ e costruiamo $\phi'$ la formula ottenuta a partire da $\phi$ imponendo $x_{1}$ a $0$.
	- Lancio $M$ su $\phi'$, se acccetta esiste un assegmanento che inizia con $x_{1} = 0$. Altrimenti ogni assegnamento inizia $x_{1} = 1$ Poi continuo con $x_{2}, x_{3}, \ldots, x_{n}$.
	- La stessa tecnica si applica a qualsiasi $L \in NP$. Cioè esiste una TM $V$ tale che $\forall x, x \in L \iff \exists y$ tale che $V(x, y) = \text{ACC}$.
	- Allora fisso $x$ e considero il circuito $C_{x}(y) = V(x, y)$. Poi trovo assegnamento come prima.
$$
\square
$$