---
updated_at: 2026-12-03T09:02:08.963+01:00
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

---

```
fun plus 0 n = n
	| plus (succ m) n = succ (plus m n)
```

lambda astrazione

```
plus m n = rec m n (fn xy => succ y)
```

```
fun twice 0 = 0
	| twice (succ n) = succ(succ(twice(n)))
```

---

Dimostrazione di:

```
twice n = plus n n
```

Usiamo l'[[induzione]]

$$
\frac{P(0) \quad P(n) \implies P(n+1)}{\forall n \quad P(n)}
$$

$$
\text{twice}\ 0 \overset{?}{=} \text{plus}\ 0\ 0
$$

Si.

Ipotesi induttiva: $\text{twice}\ n = \text{plus}\ n\ n$

Possiamo dimostrare $\text{twice}(\text{succ}\ n) = \text{plus}(\text{succ}\ n,\ \text{succ}\ n)$ partendo dall'ipotesi induttiva?

Sappiamo che $\text{twice}(\text{succ}\ n) = \text{succ}(\text{succ}(\text{twice}\ n))$, quindi sviluppiamo l'ipotesi induttiva:

$$
\text{twice}\ n = \text{plus}\ n\ n \to \text{twice}(\text{succ}\ n) = \text{succ}(\text{succ}(\text{twice}\ n)) \to \text{twice}(\text{succ}\ n) = \text{succ}(\text{succ}(\text{plus}\ n\ n))
$$

$\text{succ}$ e $\text{plus}$ non hanno priorità e $\text{succ}$ è commutativo.

$$
\text{succ}(\text{succ}(\text{twice}\ n)) = \text{succ}(\text{plus}\ (\text{succ}\ n)\ n) = \text{succ}(\text{plus}\ n\ (\text{succ}\ n)) = \text{plus}(\text{succ}\ n,\ \text{succ}\ m)
$$

$$
\square
$$
