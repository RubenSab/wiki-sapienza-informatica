---
updated_at: 2026-11-25T10:58:16.601+01:00
---
> Un [[automa]] **non deterministico** è un'automa che in qualsiai stato corrente può avere **più** stati prossimi.

> Il non determinismo è una generalizzazione del determinismo, quindi ogni NFA è automaticamente un [[automa deterministico a stati finiti (DFA)]].

> Un *Non deterministic Finite state Automaton* è una quintupla $N = (Q, \Sigma, \delta, q_{0}, f)$, dove $Q, \Sigma, q_{0}, F$ corrispondono a quelle del DFA, mentre la differenza della [[funzione]] di transizione $\delta$ è che da ogni stato del NFA si può transitare verso **più stati**.

$$
\delta:\quad Q \times (\underset{\Sigma \cup \{\varepsilon\}}{\underbrace{\Sigma_\varepsilon}})\quad \to \underset{\text{insieme delle parti}}{\underbrace{\mathcal{P}(Q)}}
$$

- $\mathcal{P}(Q)$ è l'[[insieme delle parti]] di $Q$.
- $\varepsilon$ è un'etichetta degli archi che procedono da uno stato al prossimo **automaticamente**, senza dover ricevere un input $\in \Sigma$.

Dal punto di vista dei cammini di computazione, i DFA ne compiono solo uno, e alla fine rifiutano o accettano la stringa in input. Invece gli NFA, i cammini di computazione possono "sdoppiarsi": **a ogni transizione da uno a $n$ stati, l'automa crea copie di se stesso**, le quali continuano l'esecuzione in parallelo.

![[Pasted image 20260930083848.png]]

> I [[linguaggio|linguaggi]] riconosciuti da un NFA sono quelli le cui stringhe sono riconosciute da **almeno** un suo cammino di computazione.

> Gli NFA possono avere degli **$\varepsilon$-archi**, cioè archi che portano da uno stato all'altro a prescindere dall'input, cioè sempre e in automatico.

- [[configurazione|Concetto di configurazione]]
- [[equivalenza tra DFA e NFA]]

# Esempio

![[Pasted image 20260930084920.png]]

Esempio di input $w = 10110$

Esecuzione:

![[Pasted image 20260930090019.png|304]]
