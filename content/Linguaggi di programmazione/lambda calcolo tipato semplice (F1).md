---
updated_at: 2026-12-03T12:24:17.116+01:00
---
> **Tipi**: $A, B ::= K \mid A \to B$

> **Termini**: $M, N ::= K \mid x \mid \text{Fn}\ x: A\implies M \mid MN$

I sequenti che parlano dei tipi sono nella forma $\Gamma \vdash M: A$, dove:

- $\Gamma$ è l'[[ambiente]],
- $M$ è un'[[espressione]],
- $A$ è il tipo di $M$.

Si leggono "nel contesto dove l'argomento $x_{1}$ ha tipo $X_{2}$, dove ... e dove $x_{n}$ ha tipo $X_{n}$, 
l'espressione $M$ ha tipo $A$".

- [[polimorfismo dei tipi]]

> N.B.: Non permette [[funzioni]] come il [[combinatore di punto fisso]]: per quello serve il [[lambda calcolo polimorfo (F2)]].

# Sequenti

## Tipo di un tipo primitivo ($k$)

$$
\Gamma \vdash k: K
$$

## Tipo di una variabile ($x$)

$$
\Gamma_{1}, x:A, \Gamma_{2} \vdash x:A
$$

## Tipo di una funzione ($\text{Fn}\ x$) che prende in input un oggetto di tipo $A$

*"Nel contesto $\Gamma$ (aumentato dal fatto che $x$ ha tipo $A$) dove l'espressione $M$ ha tipo $B$, la funzione che prende input un oggetto di tipo $A$ ha tipo $A \to B$."*

$$
\frac{\Gamma, x:A \vdash M:B}{\Gamma \vdash \text{Fn}\ x:A \implies M: A \to B}
$$

È "stranamente" simile al teorema di deduzione della logica: *"in un contesto $\Gamma$ aumentato dal fatto che $A$ è vero e $B$ è derivabile da $A$, $A$ implica $B$"*.

$$
\frac{\Gamma, A \vdash B}{\Gamma \vdash A \implies B}
$$

## Tipo dell'applicazione ($MN$) della funzione $M$ (che prende in input un oggetto di tipo $A$) sull'oggetto $N$ di tipo $A$

*"Nel contesto $\Gamma$, dove l'espressione $M$ ha tipo $A\to B$ e dove l'espressione $N$ ha tipo $A$, l'applicazione di $M$ a $N$ ha tipo $B$"*

$$
\frac{\Gamma \vdash M:A \to B \quad \Gamma \vdash N:A}{\Gamma \vdash MN: B}
$$

È "stranamente" simile al *modus ponens* della logica: *"in un contesto $\Gamma$ aumentato dal fatto che $A$ implica $B$ e $A$ è vero, $B$ è vero"*.

$$
\frac{\Gamma, A \implies B \quad \Gamma, A}{\Gamma, B}
$$

# Esercizi

#todo

Trova il tipo di:

$$
X: C,\ X: A \quad \vdash \quad (\text{Fn}\ y:\ (A \to B) \to B \implies z)(\text{Fn}\ w: A \to B \implies wx)
$$