---
updated_at: 2026-11-26T11:49:03.356+01:00
---
Divisione intera $x \div y$, risultato memorizzato in $a$:

```
b:=x; a:=0; while (b>=y) do (b:=b-y; a:=a+1)
```

> N.B.: Le divisioni intere funzionano perché il while non parte mai.

# Dimostrazione con la [[logica di Hoare]]

Sappiamo che $x \div y = a$ quando $ay + b = x$ (con resto $= b$).

$$
\{\text{true}\}\quad b:=x;\ a:=0;\ \text{while}\ (b \geq y)\ \text{do}\ (b:=b-y;\ a:=a+1)\quad \{ay+b=x\}
$$

Questa tripla non rappresenta completamente la realtà e evidenzia delle mancanze nel programma, ad esempio il programma con $-2 \div 100$ darebbe $0$, quando ci aspetteremmo $-1$: in generale non funziona per le $x$ negative.
Abbiamo dimostrato che il programma non rappresenta la divisione intera per tutti gli argomenti possibili, ma possiamo restringere le precondizioni per dimostrare la sua correttezza nei casi in cui funziona.

Notiamo che nelle postcondizioni $b$ deve essere minore di $y$, perché se il resto fosse maggiore del divisore, il dividendo dovrebbe essere diviso almeno un'altra volta.
Inoltre $b$ non può essere negativo, perché il resto è non negativo per definizione.

$$
\{x \geq 0\}\quad b:=x;\ a:=0;\ \text{while}\ (b \geq y)\ \text{do}\ (b:=b-y;\ a:=a+1)\quad \{ay+b=x \land b<y \land b \geq 0 \}
$$

*Chiamiamo $A$ il pezzo di postcondizione $ay+b = x \land b \geq 0$.*

Se dimostriamo sia la tripla $\{x \geq 0\}\ b:=x;\ a:=0\ \{A\}$ che
$\{A\}\ \text{while}\ b \geq y\ \text{do}\ (b:=b-y;\ a:=a+1)\ \{A \land b < y\}$ (la quale a sua volta è vera se $\{A \land b \geq y\}\ b := b-y;\ a := a+1\ \{A\}$ ), abbiamo dimostrato la tripla iniziale.

#todo 

istanza dell'assioma dell'istanziamento


---

$$
\frac{\{A \land B\}\ p\ \{A\}}{\{A\}\ \text{while}\ B\ \text{do}\ p\ \{A \land \neg B\}}
$$
