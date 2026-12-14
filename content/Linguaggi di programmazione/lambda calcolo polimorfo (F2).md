---
updated_at: 2025-12-17T02:32:40.965+01:00
---
> N.B.: Nessun programma di F2 va in loop.

# Premessa

Nel [[lambda calcolo tipato semplice (F1)]], un'[[espressione]] nel come:

$$
[\text{Fn}\ x \implies (x\ \text{true})[(x\ 5)\ \text{false}]](\text{Fn}\ y \implies \text{Fn}\ z \implies \text{not}\ z)
$$

intuitivamente dovrebbe fare $\text{true}$, ma non può essere tipata, perché di che tipo dovrebbe essere le varie $\text{Fn}$?

> Nel [[lambda calcolo]] tipato semplice, abbiamo le **astrazioni sui termini**, cioè possiamo scrivere $\text{Fn}\ x \implies x+5$, che *astrae* sul termine $x$, cioè $x$ può essere qualsiasi intero.

> Nel labda calcolo polimorfo, abbiamo **anche** le **astrazioni sui tipi**, ad esempio possiamo avere una [[funzione]] di tipo $\forall X \ (X \to \text{bool})$.

# Definizione

Aggiungiamo i due tipi $X$ e $\forall X\ (A)$.

> **Tipi**: $A, B ::= K \mid A \to B \mid X \mid \forall X\ (A)$

> **Termini**: $M, N ::= K \mid x \mid \text{Fn}\ x: A\implies M \mid MN$

Aggiungiamo poi anche due [[regola di inferenza|regole di inferenza]]:

$X$ non è un tipo "polimorfo", ma è un'"etichetta" definibile come uno o più altri tipi. L'astrazione consiste in questo.

$$
\frac{\Gamma \vdash \text{Fn}\ x: X \implies x:\ X \to X}{\Gamma \vdash \Lambda X (\text{Fn}\ x: X \implies x: \forall X\ (X \to X))}
$$

"Se tu mi dici chi è $X$, io divento una funzione $X \to X$".

> Nel mondo dei termini l'astrazione è il $\forall$; nel mondo dei tipi l'astrazione invece è $\Lambda$.
> $\Lambda X\ (M)$ vuol dire "$M$ è pronta a ricevere un *tipo* $B$ in input, e $M$ diventerà la versione di se stessa in cui $X$ è $B$".

La sua forma generale per variabili di tipo libere dentro un'espressione $M$ è:

$$
\frac{\Gamma \vdash M: A}{\Gamma \vdash \Lambda X\ (M): \forall X\ (A)}
$$

Ad esempio, posso passare un tipo $B$ a $\Lambda X\ (\text{Fn}\ x: X \implies x)$:

$$
(\Lambda X\ (\text{Fn}\ x: X \implies x))\ B \quad \rightsquigarrow \quad \text{Fn}\ x: B \implies x
$$

# "Churchificazione" dell'esempio iniziale

Abbiamo già visto che questo termine non può essere valutato in F1, ma in F2?

$$
[\text{Fn}\ x \implies (x\ \text{true})[(x\ 5)\ \text{false}]](\text{Fn}\ y \implies \text{Fn}\ z \implies \text{not}\ z)
$$

Ancora no, lo dobbiamo annotare con i tipi. Lo dobbiamo [[polimorfismo dei tipi|"churchizzare"]] per rendere il primo $\text{Fn}$ polimorfo.

$$
\text{Fn}\ x: \forall X\ (X \to (\text{bool} \to \text{bool})) \implies \ldots
$$

Poi abbiamo $x\ \text{true}$, ma non posso passargli valori non sapendo cos'è $x$, quindi scriviamo $x\ \text{bool}$ per rendere legale $x\ \text{true}$.

$$
\text{Fn}\ x: \forall X\ (X \to (\text{bool} \to \text{bool})) \implies (x\ \text{bool})\ \text{true}\ \ldots
$$

Continuiamo:

$$
\ldots\ [(x\ \text{int})\ 5\ \text{false}]
$$

Rimettiamo insieme:

$$
\text{Fn}\ x: \forall X\ (X \to (\text{bool} \to \text{bool})) \implies (x\ \text{bool})\ \text{true}\ [(x\ \text{int})\ 5\ \text{false}]\ (\Lambda X\ (\text{Fn}\ y: X \implies \text{Fn}\ z:\ \text{bool} \implies z))
$$

# Altro esempio

Churchifichiamo $\text{Fn}\ x \implies x\ x$ considerando $x$ intera:

$$
\text{Fn}\ x: \forall X\ (X \to X) \implies [x\ (\text{int} \to \text{int})]\ (x\ \text{int})
$$

Questo è di tipo $(\text{int} \to \text{int}) \to (\text{int} \to \text{int})$.