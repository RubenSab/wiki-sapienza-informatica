---
updated_at: 2026-11-27T08:38:30.600+01:00
---
> Teorema: Esistono affermazioni matematiche **indipendenti**, ovvero che non si possono dimostrare vere o false.

Dimostra che l'aritmetica è [[logica|incompleta]], addirittura *qualunque* sua assiomatizzazione è incompleta. Non riguarda solo l'aritmetica, ma ogni cosa vagamente interessante (cioè che può esprimere *nel linguaggio stesso* la nozione di verità: il linguaggio riesce a ragionare su se stesso con formule come "la formula $F$ è falsa", in altre parole ha proprietà di [[primo e secondo ordine|secondo ordine]]) è inevitabilmente incompleta.

Si lega ai [[P vs NP|problemi NP completi]] tramite la [[teoria dell'incompletezza di Turing]].

# Sistemi di prova

> Vogliamo formalizzare una branca della matematica. Lo facciamo usando un **sistema di prova** $\Pi$:

 - Per ogni affermazione matematica, vera o falsa, esiste una rappresentazione $\langle x \rangle$ come stringa di lunghezza finita (una [[funzioni di codifica e decodifica|codifica]]).
- Anche per ogni dimostrazione c'è una rappresentazione $\langle \pi \rangle$ come stringa di lunghezza finita.
- Esiste un decisore $V$ (una [[macchina di Turing (TM)|TM]]) tale che $V(\langle x, \pi \rangle) = \text{ACC}$ se e solo se $\pi$ prova valida per $x$.

> Diciamo che $x$ è **dimostrabile** se esiste $\pi$ tale che $V(\langle x, \pi \rangle) = \text{ACC}$.

> Diciamo che $x$ è **indipendente** se né $x$, né $\neg x$ sono **dimostrabili**.

>Dato $V$ posso costruire un **dimostratore** $P$, una macchina di Turing che fa brute force su tutte le stringhe possibili, prese come dimostrazioni, e controlla se almeno una di esse è una prova della proposizione $x$.

1. per $k = 1, 2, 3, \ldots$
2. per ogni $w$ tale che $| w | = k$
3. se $V(\langle x, w \rangle) = \text{ACC}$ ritorna $w$ (lo scrive sul nastro).

> Definiamo il linguaggio che contiene tutte le proposizioni dimostrabili:

$$
\text{L}_{\text{provable}} = \{\langle x \rangle;\ x\ \text{è dimostrabile}\}
$$

> La seguente TM $R$ (il **decisore di prova**) prova a deciderlo, per $R(\langle x \rangle)$:

1. per $k = 1, 2, 3, \ldots$
2. per ogni $w$ tale che $| w | = k$
3. se $V(\langle x, w \rangle) = \text{ACC}$, allora $\text{ACC}$, se $V(\langle \neg x, \pi \rangle) = \text{ACC}$, allora $\text{REJ}$.

Cosa fa questa macchina? decide $\text{L}_\text{provable}$?

> Sia $\Pi$ un sistema di prova. Diciamo che $\Pi$ è:

- **consistente**, se $\forall x \quad x\ \text{è dimostrabile} \implies \neg x\ \text{non è dimostrabile}$).
- **valido**, se $\forall x \quad x\ \text{è dimostrabile} \implies \neg x\ \text{è vero}$.
- **completo**, se $\forall x \quad x \lor \neg x\ \text{è dimostrabile}$.

Proprietà:

- Se $\Pi$ è valido, allora è consistente.
- Se $\Pi$ è consistente e completo, allora $\forall x (x\ \text{è dimostrabile}) \lor (\neg x\ \text{è dimostrabile}))$.
- Se $\Pi$ è valido e completo, allora è consistente, cioè $\forall x (x\ \text{è dimostrabile e vero}) \lor (\neg x\ \text{è dimostrabile e vero}))$.

Ad esempio, il sistema di Tarski, che assiomatizza la geometria, è stato dimostrato sia valido che completo.

# Incompletezza

Nel '900, i matematici si resero conto che il $\Pi$ Zermelo-Frenkel è abbastanza espressivo da poter rappresentare tutte le $x$ affermazioni, quindi avrebbero voluto dimostrare che fosse valido e completo, ma Turing e Goedel dimostrarono il contrario.

Torniamo al *decisore di prova* $R$ che prova a decidere $\text{L}_{\text{provable}}$:

- Se $\Pi$ è valido, quando $R$ termina fornisce la risposta corretta.
- Se $\Pi$ è completo, allora $R$ è un decisore, perché se andasse in loop allora né $x$ né $\neg x$ sarebbero dimostrabili.
- Se $\Pi$ è valido e completo, allora $R(\langle x \rangle) = \text{ACC}$ se e solo se $x$ è vera e $\text{REJ}$ altrimenti.

## Primo teorema di incompletezza

> Ogni sistema di prova $F$ che può esprimere l'aritmetica di base è incompleto.
 
1. Prima dimostriamo che se il $\Pi$ Zermelo-Frenkel è valido, allora non può essere completo.
2. Poi mostriamo come costruire un'affermazione indipendente.
3. Infine eliminiamo il concetto di verità usando solo la consistenza.

### Primo passo

 Assumiamo $\Pi$ valido e completo e consideriamo la seguente TM per
 $\text{HALT}_{\text{TM}}=\{\langle M, w\rangle:\ M \in \text{TM} \land M(w) \neq \infty\}$ (vuol dire che $M$ è abbastanza espressivo da esprimere affermazioni su macchine di Turing e $M$ termina sempre).

Introduciamo una macchina di Turing $D(\langle M, w \rangle)$ che ritorna l'output di $R(\langle M(w) \neq \infty \rangle)$.

### Secondo passo

Se ZF è valido e completo, $D$ decide $\text{HALT}_{\text{TM}}$. Ma l'[[halting problem]] è indecidibile, quindi siamo arrivati a una contraddizione $\square$.

La conseguenza è che anche Peano, che esprime tutta la matematica, non può essere valido e completo.

Se ZF è consistente, allora l'affermazione "ZF è consistente" non è dimostrabile in ZF.

### Terzo passo

Ora eliminiamo il concetto di verità.

> Teorema: ZF non può essere consistente e completo.

Osservazione: ci sono affermazioni semplici che sono per forza vere.

Lemma: Se una TM ha una certa traccia di esecuzione per $t \geq 1$ passi, allora esiste in ZF una prova di questa affermazione.

Dimostrazione: Basta eseguire le TM e partire dalla configurazione iniziale e quella dopo $t$ passi.

Esempio: "$M \in \text{TM},\ M(w) \neq \infty$" ammette una prova in ZF, se $M(w)$ termina su input $w$. Dimostro il primo teorema. Considero la TM $D$ che su input $\langle M \rangle$:

TM $D(\langle M \rangle)$:

1. per $k = 1, 2, 3, \ldots$
2. per ogni $w$ tale che $| w | = k$
3. se $w$ è dimostrazione di "$M(\langle M \rangle) \neq \infty$", allora entra nello stato "muovi sempre a dx".
4. se $w$ è dimostrazione dell'affermazione "$M(\langle M \rangle) = \infty$", allora termina.

Cosa diciamo su $D(\langle D \rangle)$? Siccome ZF è consistente, allora al più una tra "$D(\langle D \rangle) \neq \infty$" e "$D(\langle D \rangle) = \infty$" è dimostrabile. Tuttavia:

- Se "$D(\langle D \rangle) = \infty$" è dimostrabile, allora $D(\langle D \rangle)$ trova la dimostrazione $w$ di questa affermazione allora termina. Ma allora $\exists$ una prova che in ZF di "$D(\langle D \rangle) \neq \infty$". Questo porta a una contraddizione della consistenza di ZF.
- Se "$D(\langle D \rangle) \neq \infty$" è dimostrabile, allora $D(\langle D \rangle)$ trova la dimostrazione $w$ di questa affermazione allora termina. Ma allora $\exists$ una prova che in ZF di "$D(\langle D \rangle) = \infty$". Questo porta a una contraddizione della consistenza di ZF.

Abbiamo eliminato il concetto di verità. $\square$

# Secondo teorema di incompletezza

> Se ZF è consistente allora ZF è incompleto e l'affermazione "ZF è consistente" non è dimostrabile in ZF.

$D(\langle D \rangle)$ non trova una dimostrazione né per $D(\langle D \rangle) \neq \infty$ né per $D(\langle D \rangle) = \infty$, allora va in loop.

Abbiamo dimostrato che se ZF è consistente, $D(\langle D \rangle)= \infty$, cioé va in loop.

Ma allora, da una parte ZF deve essere consistente (altimenti tutto si dimostra per contraddizione), e dall'altra l'affermazione $D(\langle D\rangle) = \infty$ non è dimostrabile.

L'unica via d'uscita è che ZF non può dimostrare l'affermazione "ZF è consistente". $\square$