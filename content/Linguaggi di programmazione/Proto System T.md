---
updated_at: 2026-12-03T08:41:58.227+01:00
---
Nel [[lambda calcolo]] non abbiamo un costrutto un costrutto per definire [[funzione|funzioni]] per clausole come abbiamo fatto ad esempio [[algebra induttiva#^828ca7|qui]].

> Introduciamo il [[linguaggio]] **Proto System T**:

$$
M,N::= \emptyset \mid \text{succ}\ M \mid x \mid \text{Fn}\ x \implies M \mid MN \mid \rho\ M N
$$

> $\rho$ è la "funzione di [[lemma di Lamback|Lamback]]" (di fatto applica il teorema di Lamback) che prende l'elemento neutro di un'[[algebra induttiva]] e il costruttore della stessa e restituisce l'unico [[omomorfismo]] dall'algebra dei [[numeri naturali]] a quella descritta dagli argomenti.
> È evidentemente una funzione di [[ordine]] superiore, perché restituisce funzioni.

Ad esempio possiamo definire $M$ come l'elemento neutro dell'[[algebra di Boole]] ($\text{true}$) e $N$ come il suo costruttore ([[algebra induttiva#^ada79c|is_even]]) ed esprimerlo come "$\text{is-even} = \rho\ \text{true}\ \text{not}$".
$\rho$ in questo caso definisce un omomorfismo $\mathbb{N} \to \mathbb{B}$.

$$
\begin{cases}
\text{is-even}(0) = \text{true} \\
\text{is-even}(\text{succ}(n)) = \text{not}(\text{is-even}(n)) \\
\end{cases}
\quad \text{si esprime come} \quad
\begin{cases}
\rho\ M\ N\ (0) = M \\
\rho\ M\ N\ (\text{succ}\ L) = N(\rho\ M\ N\ (L))
\end{cases}
$$

Denotiamo $(\text{Fn}\ x \implies \text{succ}(\text{succ}\ x))\ 0 = \text{succ}(\text{succ}\ 0)$ come $(\text{Fn}\ x \implies M)\ N \overset{\beta}{=}[N / x]\ M$. Questa è la [[beta-regola]].