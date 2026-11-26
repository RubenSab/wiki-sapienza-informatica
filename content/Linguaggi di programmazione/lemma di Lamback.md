---
updated_at: 2026-11-26T09:09:51.113+01:00
---

**Teorema**: Se $A$ è induttiva e $B$ ha la stessa segnatura di $A$, allora esiste un **unico omomorfismo** da $A$ a $B$ ($\exists !\ f: A \to B$).

> **Lemma di Lamback** (è più importante del suo teorema sopra): $A, B$ sono induttive e hanno la stessa segnatura $\implies A, B$ sono isomorfe.

Il lemma di Lamback si può usare per dimostrare che due algebre sono isomorfe in modo elegante:

- Assumiamo che le algebre induttive $A$ e $B$ hanno un omomorfismo $h_{1}:\ A \to B$ e $h_{2}:\ B \to A$.
- La funzione di identità $\text{Id}(X)$ sull'algebra $X$ crea banalmente un isomorfismo $X \leftrightarrow X$.
- Si può combinare tutto in una sola funzione, la quale è un omomorfismo (si capisce seguendo le linee del disegno). Inoltre, dato che l'identità è l'unico omomorfismo tra un'algebra a se stessa, allora questa combinazione di funzioni è unica, quindi l'omomorfismo trovato è unico.

![[Pasted image 20261001105356.png]]

---

Non riguarda strettamente i morfismi tra algebre, ma questi diagrammi sono utili per dimostrare proposizioni come:

![[Pasted image 20261001110530.png]]

dove $(L, +_{\text{append}})$ è l'algebra delle liste.