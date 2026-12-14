---
updated_at: 2026-12-03T10:27:09.568+01:00
---
È la cosa più interessante dei [[linguaggi funzionali]], mentre per i [[linguaggi imperativi]] è triviale.

- [[lambda calcolo tipato semplice (F1)]]

# [[primo e secondo ordine|Ordine]] dei tipi

> I tipi di **primo ordine** sono i tipi primitivi come `int`, `bool`, `string` e i tipi delle [[funzione|funzioni]] che prendono in input tipi primitivi e restituiscono in **OUTPUT** tipi primitivi o **funzioni**.

> I **tipi di secondo ordine** sono i tipi di funzioni che prendono in **INPUT** funzioni,
> come `(string -> (int -> bool)) -> int`.

> N.B.: $A \to (A \to A)$ è di primo ordine, perché è il tipo di una funzione che prende in input un oggetto di tipo $A$ e restituisce una funzione che a sua volta prende un oggetto di tipo $A$ e restituisce un oggetto di tipo $A$.
> Invece $(A \to A) \to A$ è di secondo ordine, perchè **è il tipo di una funzione che prende in input una funzione** (che prende in input un oggetto di tipo $A$ e restituisce un oggetto di tipo $A$) e restituisce un oggetto di tipo $A$.