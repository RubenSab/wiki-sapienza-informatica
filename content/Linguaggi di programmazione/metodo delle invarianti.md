---
updated_at: 2026-11-26T15:23:11.263+01:00
---
Se un [[programma]] non avesse [[effetto computazionale (side effect)|effetti computazionali]] e consistesse in una serie di assegnamenti, sarebbe facile controllare se la traccia di esecuzione corrisponde con la descrizione matematica di cosa calcola il programma o meno.

Tuttavia, in presenza di loop, non si può sempre sapere a priori il loro numero di iterazioni.

> Ciò si risolve trovando le **invarianti**, delle proposizioni (che devono essere abbastanza forti per essere utili) sui side effect dei loop, vere prima e dopo il loop, indipendentemente dal numero di iterazioni. Un invariante è una proprietà $P$ che vale dopo $n \geq 0$ iterazioni.

> Il metodo delle invarianti consiste in:

1. Trovare una proprietà (utile a dimostrare la [[correttezza]] del [[programma]]) vera quando il programma esce dal loop,
2. Dimostrare che vale per un $n$ arbitrario ($P(n)$) ed è valida all'inizio del loop
   ($P(0)$): per [[induzione]], $P$ sarà un'invariante.

# Esempio con l'[[algoritmo]] della moltiplicazione egizia

``` java
public static void main(String[] args) {
	int a = 45;
	int b = 138;
	int x = a, y = b, res = 0;
	while (y >= 1) {
		if (y % 2 == 0) {
			x = x + x;
			y = y/2;
		} else {
			res = res + x;
			y = y - 1;
		}
	}
	System.out.println(a + " times " + b + " is " + res);
}
```

Provare la correttezza di questo programma vuol dire provare che `res` corrisponde a `a` (iniziale) per `b` (iniziale).

La proprietà $y \geq 0 \land x \cdot y + \text{res} = a \cdot b$ vale prima del loop per dimostrazione diretta. Dimostriamo che è un'invariante del loop.

- Se il programma entra nella branch true, si avrà $2x \cdot \frac{y}{2} + \text{res}$, che è uguale a $x \cdot y + \text{res}$.
- Se il programa entra nella branch false, si avrà $x \cdot (y-1) + \text{res} + x = xy - x + \text{res} + x = x \cdot y + \text{res}$.

Appena $y \geq 1$ è falso, si esce dal loop, ma nell'iterazione precedente valeva.

Quindi $y \geq 0 \land x \cdot y + \text{res} = a \cdot b$ è un'invariante del loop.

Per l'invariante, $0 \leq y < 1 \to y = 0$. Inoltre $x \cdot y = 0 \to \text{res} = a \cdot b$.

$\square$