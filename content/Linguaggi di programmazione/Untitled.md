---
updated_at: 2026-11-26T10:45:58.696+01:00
---
#todo

```
datatype N-list = empty | cons of N-list x N
```

![[Pasted image 20261126101706.png]]

$$
\begin{cases} \text{fact}\ 0 = 1 \\
\text{fact} (\text{succ}\ n) = \text{succ}(n) \cdot (\text{fact}\ n) \end{cases}
$$

Dati un insieme $A$, un elemento $a \in A$ ed una funzione $h:\ A \times \mathbb{N} \to A$ vale
$\exists !\ f: \mathbb{N} \to A\ \text{t.c.}\ f(a)=0 \land f(\text{succ}\ n) = h(f(n), n)$ esiste un unico omomorfismo "modificato". Non è il normale lemma di Lamback perché $h$ e $f$ dovrebbero avere la stessa segnatura, ma qua abbiamo $f(n)$ e $h(f(n), n)$. $h$ non è un'endofunzione, ma un'endofunzione "arricchita".

In system T abbiamo tutta la sintassi astratta, ma al posto di $\rho\ M\ N$ esiste $\text{rec}\ M\ N\ L$.

- $M$ = zero
- $N$ = endofunzione arricchita
- $L$ = elemento su cui applicare l'omomorfismo

$\text{rec}$ non restituisce funzioni, ma elementi.

È facile scrivere $\rho$ come $\text{rec}$ per [[curryficazione]] (aggiungendo un argomento $y$)

$$
\rho\ M\ N = \text{rec}\ M\ (\text{Fn}\ x\ y \implies N\ y)
$$


$$
\begin{cases} \text{rec}\ M\ N\ 0 = M \\
\text{rec}\ M\ N\ (\text{succ}\ L) = N (L,\ \text{rec}\ M\ N\ L)
\end{cases}
$$